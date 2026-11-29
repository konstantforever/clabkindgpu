# Hybrid AI Lab: Bridging KinD, Cilium BGP, and a Remote GPU Node for KubeAI with Containerlab

Running an AI laboratory often presents an expensive dilemma: managed cloud Kubernetes clusters with dedicated GPU nodes are costly to maintain 24/7, while running everything locally on a workstation is constrained by compute and VRAM.

In this guide, we engineer a **Hybrid AI Laboratory**:
- **Control Plane & Local Workers**: Lightweight Kubernetes running locally via **KinD** and orchestrated by **Containerlab**.
- **Data Plane & Routing**: **Cilium CNI (v2 BGP Control Plane)** peering with an **FRRouting (FRR)** Top-of-Rack router—completely removing Kube-Proxy and overlay encapsulation overhead.
- **Compute Elasticity**: An on-demand remote bare-metal/cloud GPU node attached directly into our local cluster via a Layer 3 SSH point-to-point tunnel.
- **Serving & Ingress**: KubeAI orchestrating open-source LLMs (Qwen 2.5), secured and exposed via **Kubernetes Gateway API** directly on the GPU node.
```text
               +-----------------------------------------------------------+
               |                  LOCAL WORKSTATION                        |
               |                                                           |
               |   +-----------------------+     +---------------------+   |
               |   |   tun-control-plane   |     |   tun-worker (1/2)  |   |
               |   |     (ASN 65001)       |     |   (ASN 65002/3)     |   |
               |   +-----------+-----------+     +----------+----------+   |
               |               |  (192.168.11.0/24)         |              |
               |               +-------------+--------------+              |
               |                             |                             |
               |                 +-----------v-----------+                 |
               |                 |    clab tor-router    |                 |
               |                 |      (ASN 65000)      |                 |
               |                 +-----------+-----------+                 |
               |                             | (192.168.20.0/24)           |
               |                 +-----------v-----------+                 |
               |                 |    clab vpn-gateway   |                 |
               +-----------------+-----------+-----------+-----------------+
                                             |
                     === Encrypted L3 SSH Tunnel (tun0: 192.168.14.0/24) ===
                                             |
               +-----------------------------v-----------------------------+
               |                      REMOTE GPU NODE                      |
               |  Host: "remote" | ASN 65004 | Public IP: ${VPN_IP}        |
               |                                                           |
               |  [ Kubelet ]  <--- (Internal Pod Traffic via tun0)        |
               |                                                           |
               |  [ Cilium Gateway ] (Port 8443 TLS Terminate)             |
               |         |                                                 |
               |         v (HTTPRoute: Header Auth)                        |
               |  [ KubeAI Pod: Qwen 2.5 Engine (vLLM) ]                   |
               +-----------------------------------------------------------+
```

> 📦 GitHub Repository: All code, Containerlab topologies, and manifests used in this guide are available at [konstantforever/clabkindgpu](https://github.com/konstantforever/clabkindgpu).

## Step 1: Host System & Kernel Tuning

Before deploying virtual node, networking containers, and eBPF programs, the host operating system needs proper tuning.

Running a multi-node Kubernetes cluster inside Docker (KinD) alongside Containerlab can quickly exhaust default system limits—specifically file watchers and networking buffers.

**Why this matters:**
- `fs.inotify.*`: KinD nodes, the kubelet, and Cilium agents continuously monitor cgroups, container logs, and config files. Bumping inotify limits prevents `too many open files` and random pod scheduling failures.
- **TCP Buffers & BBR (`net.ipv4.tcp_*, net.core.*`)**: Because our cluster communicates with the remote GPU node **over an encrypted remote tunnel**, enabling BBR and expanding socket buffers ensures rock-solid control-plane stability and responsive `kubectl logs/exec` sessions.

Run the following command to apply the parameters immediately on the host machine:
```bash
sudo sysctl -w \
  fs.inotify.max_user_watches=1048576 \
  fs.inotify.max_user_instances=8192 \
  fs.inotify.max_queued_events=65536 \
  net.core.default_qdisc=fq \
  net.ipv4.tcp_congestion_control=bbr \
  net.ipv4.tcp_slow_start_after_idle=0 \
  net.core.rmem_max=16777216 \
  net.core.wmem_max=16777216 \
  net.ipv4.tcp_rmem="4096 87380 16777216" \
  net.ipv4.tcp_wmem="4096 65536 16777216"
```
## Step 2: Deploying Infrastructure & Networking with Containerlab

With the host tuned, we can build the actual testbed. Make sure you have [Containerlab installed](https://containerlab.dev/install/) before proceeding.

To keep our iteration loop fast, we split our Containerlab topology into two separate manifests:

1. `clab-kind.yaml`: Deploys the heavy Kubernetes control plane and worker nodes via KinD.
2. `clab-net.yaml`: Deploys the routing tier (`tor-router` with FRR BGP) and the `vpn-gateway` used to bridge our local lab with the remote GPU node.

Separating them allows us to instantly re-configure or tear down the complex L3 network and VPN tunnels without having to recreate the entire Kubernetes cluster from scratch.

**1. Pre-create the KinD Docker Network (MTU 9000)**

Before deploying the nodes, we manually create the dedicated Docker bridge network. This ensures our KinD cluster uses our desired subnet (`172.23.0.0/16`) and sets an MTU of 9000 for the virtual lab environment:

```bash
docker network create kind \
  --driver bridge \
  --subnet 172.23.0.0/16 \
  -o com.docker.network.driver.mtu=9000
```

**2. Deploy the KinD Cluster Base & Extract Kubeconfig**

Navigate to the working directory and deploy the base Kubernetes nodes:
```
cd infrastructure/kind
clab deploy -t clab-kind.yaml
```

Once the containers are up, pull the administrative kubeconfig directly from the control-plane container to your local machine so kubectl can interact with the cluster:
```bash
mkdir -p ~/.kube
docker exec -i tun-control-plane cat /etc/kubernetes/admin.conf > ~/.kube/config

# Verify cluster connectivity
kubectl get nodes
```

> Note: Nodes will be in the NotReady state at this stage. This is completely expected because we haven't installed our CNI (Cilium) yet.

👉 View manifest: [infrastructure/kind/clab-kind.yaml](https://github.com/konstantforever/clabkindgpu/blob/main/infrastructure/kind/clab-kind.yaml)

**3. Configure Remote GPU Connection Variables**

To allow our remote GPU node to join the local KinD cluster and communicate with the Control Plane, we bridge them via an encrypted Layer 3 SSH point-to-point tunnel. (*Note: Actual model inference traffic won't be funneled blindly through this tunnel; we will handle ingress routing cleanly via Gateway API later in the guide*).

Create or update the `.env` file in `infrastructure/kind/` with your remote GPU host credentials:

```bash
cat <<EOF > .env
export VPN_USER="root"
export VPN_IP="YOUR_REMOTE_GPU_IP"
export VPN_PORT="22"
EOF
```

Ensure your private SSH key configured for passwordless access to the remote GPU node is placed in `./nowg/sshtun/`.

**4. Load Environment Variables and Deploy the Network**

Source the environment variables and deploy the networking layer:
```bash
. .env
clab deploy -t clab-net.yaml
```

**What happens in `clab-net.yaml`:**
- `tor-router`: Acts as our Top-of-Rack (ToR) BGP router powered by FRRouting (FRR). It peers directly with the KinD nodes (`tun-control-plane`, `tun-worker`, `tun-worker2`) over dedicated veth interfaces, establishing the dynamic L3 fabric.
- `vpn-gateway`: Mounts your local SSH keys, spawns an `autossh` daemon, and sets up a point-to-point tunnel interface (`tun0`) extending directly to your remote GPU host (`VPN_IP`).  It applies TCP MSS clamping to prevent packet drops caused by tunnel MTU overhead, joining the remote GPU node directly into our cluster's internal network.

👉 View manifest: [infrastructure/kind/clab-net.yaml](https://github.com/konstantforever/clabkindgpu/blob/main/infrastructure/kind/clab-net.yaml)

## Step 3: Installing Gateway API & Deploying Cilium CNI

With our L3 routing topology in place, our KinD nodes are still in `NotReady` status. Before rolling out Cilium, we must install the official Kubernetes Gateway API CRDs.

Cilium has native Gateway API support (fully replacing legacy Ingress controllers and Kube-Proxy). However, its internal controller requires standard Gateway API resources (`GatewayClass`, `HTTPRoute`, `GRPCRoute`, etc.) to be registered in the API server upfront.

**1. Install Kubernetes Gateway API Standard CRDs**

We use `--server-side` apply to bypass `kubectl` annotation size limitations for large CRD manifests:
```bash
GW_API="https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v1.6.1/config/crd/standard"

kubectl apply --server-side \
  -f ${GW_API}/gateway.networking.k8s.io_gatewayclasses.yaml \
  -f ${GW_API}/gateway.networking.k8s.io_gateways.yaml \
  -f ${GW_API}/gateway.networking.k8s.io_httproutes.yaml \
  -f ${GW_API}/gateway.networking.k8s.io_referencegrants.yaml \
  -f ${GW_API}/gateway.networking.k8s.io_grpcroutes.yaml \
  -f ${GW_API}/gateway.networking.k8s.io_backendtlspolicies.yaml \
  -f ${GW_API}/gateway.networking.k8s.io_tlsroutes.yaml
```

**2. Deploy Cilium via Helm**

Now we deploy Cilium configured with eBPF host routing, full Kube-Proxy replacement, dynamic BGP Control Plane, and Gateway API enabled via our custom values.yaml.

Add and update the official Cilium Helm repository:
```bash
helm repo add cilium https://helm.cilium.io/
helm repo update
```

Install Cilium into the kube-system namespace:
```bash
helm upgrade --install cilium cilium/cilium \
  --namespace kube-system \
  --create-namespace \
  --version 1.20.2 \
  -f infrastructure/cilium/helm/values.yaml
```

**3. Verify Cluster Health & CNI Rollout**

Wait a few moments for the Cilium agents and operator to initialize:
```bash
# Check Cilium deployment rollout
kubectl -n kube-system rollout status daemonset/cilium

# Verify node status
kubectl get nodes -o wide
```

All KinD nodes (`tun-control-plane`, `tun-worker`, `tun-worker2`) should now transition into the `Ready` state, running pure eBPF networking without `kube-proxy`.

👉 View Helm configuration: [infrastructure/cilium/helm/values.yaml](https://github.com/konstantforever/clabkindgpu/blob/main/infrastructure/cilium/helm/values.yaml)

## Step 4: Dynamic Routing with Cilium BGP Control Plane (v2 API)

Now that Cilium CNI is active, we need to announce each node’s `PodCIDR` to our virtual network infrastructure so traffic can be routed natively at Layer 3 without the encapsulation overhead of VXLAN or Geneve.

Instead of legacy peering policies, we leverage Cilium's modern v2 BGP Control Plane API (`CiliumBGPClusterConfig`, `CiliumBGPPeerConfig`, and `CiliumBGPAdvertisement`).

**Network Architecture Overview**

Our BGP topology uses an eBGP-to-the-host design:

- ToR Router (clab-bgp-frr-tor-router) & VPN Gateway: Upstream autonomous system ASN 65000.
- Control Plane (tun-control-plane): Autonomous system ASN 65001, peering over 192.168.11.1.
- Worker 1 (tun-worker): Autonomous system ASN 65002, peering over 192.168.12.1.
- Worker 2 (tun-worker2): Autonomous system ASN 65003, peering over 192.168.13.1.
- Remote GPU Node (remote): Autonomous system ASN 65004, peering with the VPN gateway over 192.168.14.1.

**1. Apply BGP Routing Policies**

Apply the unified BGP policy manifest:
```bash
kubectl apply -f infrastructure/cilium/manifests/bgpsep.yaml
```
👉 View manifest: [infrastructure/cilium/manifests/bgpsep.yaml](https://github.com/konstantforever/clabkindgpu/blob/main/infrastructure/cilium/manifests/bgpsep.yaml)

**2. Verify BGP Peering State**

With Cilium's v2 API, the controller automatically evaluates the cluster configurations and instantiates CiliumBGPNodeConfig resources per matching node:
```bash
kubectl get ciliumbgpnodeconfigs.cilium.io
```

You can also check the BGP peer states directly from any running Cilium agent:
```bash
kubectl -n kube-system get po -l k8s-app=cilium -o name | xargs -I {} kubectl -n kube-system exec {} -c cilium-agent -- cilium-dbg bgp peers
```

Next, inspect the Top-of-Rack router (clab-bgp-frr-tor-router) running FRRouting to confirm that all eBGP and iBGP sessions are established:
```bash
docker exec -it clab-bgp-frr-tor-router vtysh -c "show ip bgp summary"
```
```text
IPv4 Unicast Summary:
BGP router identifier 10.255.255.1, local AS number 65000 VRF default vrf-id 0
BGP table version 11
RIB entries 11, using 1760 bytes of memory
Peers 4, using 92 KiB of memory

Neighbor        V         AS   MsgRcvd   MsgSent   TblVer  InQ OutQ  Up/Down State/PfxRcd   PfxSnt Desc
192.168.11.2    4      65001      3868      3875       11    0    0 03:13:17            1       11 tun-control-plane
192.168.12.2    4      65002      3868      3875       11    0    0 03:13:16            1       11 tun-worker
192.168.13.2    4      65003      3868      3875       11    0    0 03:13:16            1       11 tun-worker2
192.168.20.2    4      65000      3871      3873       11    0    0 03:13:17            3        8 to-vpn-gateway-ibgp

Total number of neighbors 4

```
Now verify the IP routing table inside the ToR router:
```bash
docker exec -it clab-bgp-frr-tor-router vtysh -c "show ip route bgp"
```
```text
Codes: K - kernel route, C - connected, L - local, S - static,
       R - RIP, O - OSPF, I - IS-IS, B - BGP, E - EIGRP, N - NHRP,
       T - Table, v - VNC, V - VNC-Direct, A - Babel, F - PBR,
       f - OpenFabric, t - Table-Direct,
       > - selected route, * - FIB route, q - queued, r - rejected, b - backup
       t - trapped, o - offload failure

IPv4 unicast VRF default:
B>* 0.0.0.0/0 [200/0] via 192.168.20.2, eth4, weight 1, 03:14:29
B>* 10.0.0.0/24 [20/0] via 192.168.12.2, eth2, weight 1, 03:14:28
B>* 10.0.1.0/24 [20/0] via 192.168.11.2, eth1, weight 1, 03:14:29
B>* 10.0.2.0/24 [20/0] via 192.168.13.2, eth3, weight 1, 03:14:28
B>* 10.0.3.0/24 [200/0] via 192.168.20.2, eth4, weight 1, 03:10:10
B>* 192.168.14.0/24 [200/0] via 192.168.20.2, eth4, weight 1, 03:14:13
```

What this routing table proves:

- Each KinD node advertises its allocated /24 PodCIDR directly to the ToR router via eBGP over dedicated point-to-point links.
- The vpn-gateway (192.168.20.2) announces the remote GPU node's PodCIDR (10.0.3.0/24) and tunnel interface network (192.168.14.0/24) via iBGP (AS 65000).
- Any pod running on the local KinD cluster can now communicate directly with pods scheduled on the remote GPU node with zero NAT and zero encapsulation overhead.


## Step 5: Onboarding the Remote GPU Node via Ansible

To bridge our external GPU instance into the private Kubernetes fabric, we need to configure its kernel, create the Layer 3 point-to-point interface, and inject the underlay routes back to our KinD cluster.

Instead of installing Ansible and extra dependencies on your host machine, our vpn-gateway container already has Ansible pre-installed alongside the required SSH credentials.

**1. The Remote Node Configuration Playbook**

👉 View playbook: [infrastructure/ansible/setup_ssh.yml](https://github.com/konstantforever/clabkindgpu/blob/main/infrastructure/kind/ansible/setup_ssh.yml)

**Why These Parameters Matter:**

- PermitTunnel yes: Allows OpenSSH to establish raw Layer 3 point-to-point network tunnels (-w 0:0).
- MTU 1380: Compensates for outer IP and SSH/TCP encapsulation overhead across the public internet.
- rp_filter = 2 (Loose Mode): By default, Linux drops packets if the return route does not match the incoming interface (Strict Mode). Because BGP and Cilium eBPF perform asymmetric routing across virtual interfaces, setting loose mode on tun0 is mandatory to prevent dropped packets.
- TCP MSS Clamping: Forces TCP handshakes to adjust their Maximum Segment Size to match the path MTU, preventing silent packet drops over the tunnel.

**2. Execute the Remote Setup via the VPN Gateway**

Load your environment variables and trigger the playbook inside the clab-bgp-frr-vpn-gateway container:
```bash
# Ensure env vars are loaded in your current shell
cd infrastructure/kind
. .env

# Run Ansible directly inside the gateway container
docker exec -it clab-bgp-frr-vpn-gateway sh -c \
  'ansible-playbook -i "${VPN_IP}," \
   -u "${VPN_USER}" \
   --private-key /root/.ssh/soctl \
   -e "ansible_port=${VPN_PORT}" \
   --ssh-common-args="-o StrictHostKeyChecking=no" \
   /ansible/setup_ssh.yml'
```

**3. Reconfigure Network Tier to Establish the Tunnel**

When we first deployed clab-net.yaml in Step 2, the remote host hadn't yet permitted SSH tunneling. Now that Ansible has configured sshd and prepared the remote interfaces, reconfigure the network tier to trigger the tunnel initialization:
```bash
clab deploy -t clab-net.yaml --reconfigure
```

Why --reconfigure is required:
Containerlab restarts the vpn-gateway container, which establishes the persistent autossh L3 tunnel (tun0) to the remote GPU node and immediately initiates BGP peering with the Top-of-Rack router.

**4. Verify L3 Tunnel Reachability**

Verify that the gateway can now reach the remote GPU node through the encrypted point-to-point interface:
```bash
docker exec -it clab-bgp-frr-vpn-gateway ping -c 3 192.168.14.2
```

Once you receive ICMP replies, both endpoints are connected. You can also re-verify BGP on the ToR router to confirm that the remote node's subnet (192.168.14.0/24) is actively learned:
```bash
docker exec -it clab-bgp-frr-tor-router vtysh -c "show ip bgp summary"
```

## Step 6: Bootstrapping and Joining the Remote GPU Node

With L3 reachability established over our tunnel, we can now configure the remote GPU host as a native Kubernetes worker node.

The secret sauce here is binding the remote kubelet explicitly to the tunnel IP (192.168.14.2). This ensures that intra-cluster pod networking, kubelet health checks, and Cilium eBPF routing all traverse the secure underlay.

**1. Verify API Server Reachability from the Remote Machine**

SSH into your remote GPU machine and verify that you can communicate directly with the local KinD control plane over the tunnel:
```bash
curl -k https://192.168.11.2:6443/version
```
```json
{
  "major": "1",
  "minor": "37",
  "emulationMajor": "1",
  "emulationMinor": "37",
  "minCompatibilityMajor": "1",
  "minCompatibilityMinor": "36",
  "gitVersion": "v1.37.0",
  "gitCommit": "f54c212e3a2f75d674b717a9b29052b20b60aefc",
  "gitTreeState": "clean",
  "buildDate": "2026-08-26T10:44:25Z",
  "goVersion": "go1.26.6",
  "compiler": "gc",
  "platform": "linux/amd64"
}
```

**2. Prepare the Container Runtime & Kubernetes Components**

Execute the following setup sequence on the remote GPU host:
```bash
# 1. Enable kernel modules for container networking
modprobe overlay
modprobe br_netfilter

sysctl -w net.bridge.bridge-nf-call-iptables=1
sysctl -w net.ipv4.ip_forward=1

# 2. Install and configure containerd with systemd cgroups
apt update && apt install -y containerd
mkdir -p /etc/containerd
containerd config default | tee /etc/containerd/config.toml
sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
systemctl restart containerd

# 3. Add official Kubernetes v1.37 apt repository
mkdir -p -m 755 /etc/apt/keyrings
apt install -y apt-transport-https ca-certificates curl gpg

curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.37/deb/Release.key | \
  gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.37/deb/ /' | \
  tee /etc/apt/sources.list.d/kubernetes.list

# 4. Install kubelet and kubeadm
apt update && apt install -y kubelet kubeadm

# 5. Bind kubelet to the tunnel IP and root cgroup
echo 'KUBELET_EXTRA_ARGS="--node-ip=192.168.14.2 --cgroup-root=/"' | tee /etc/default/kubelet
systemctl daemon-reload && systemctl restart kubelet

# 6. Map the KinD control-plane hostname
echo "192.168.11.2 tun-control-plane" | tee -a /etc/hosts
```

> Why `--node-ip=192.168.14.2` is vital: If left unconfigured, the kubelet will detect the server's default public IP. Explicitly pointing it to 192.168.14.2 guarantees that all inter-pod and BGP overlay communication stays locked inside our private tunnel.

**3. Generate the Join Command on the Control Plane**
Back on your local machine (in your KinD cluster environment), generate a fresh join token:
```bash
docker exec -it tun-control-plane kubeadm token create --print-join-command
```

This returns the join syntax:
```bash
kubeadm join tun-control-plane:6443 --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash>
```

**4. Join the Remote GPU Node to the Cluster**

Run the join command directly on the remote GPU machine. Notice that we override the endpoint to use the control plane IP 192.168.11.2 and specify --node-name remote:
```bash
kubeadm join 192.168.11.2:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash> \
  --node-name remote \
  --ignore-preflight-errors=SystemVerification,Swap \
  --v=5
```

When successful, you will see:
```text
This node has joined the cluster:
* Certificate signing request was sent to apiserver and a response was received.
* The Kubelet was informed of the new secure connection details.

Run 'kubectl get nodes' on the control-plane to see this node join the cluster.
```

**5. Label Node and Verify Hybrid Cluster State**

Back in your local development environment, label the newly added node so our AI inference workloads (e.g., KubeAI) can target it specifically:
```bash
kubectl label node remote gpu=true --overwrite
```

Now inspect the entire cluster:
```bash
kubectl get nodes -o wide
```
```text
NAME                STATUS   ROLES           AGE     VERSION   INTERNAL-IP    EXTERNAL-IP   OS-IMAGE                       KERNEL-VERSION             CONTAINER-RUNTIME
remote              Ready    <none>          7m33s   v1.37.2   192.168.14.2   <none>        Ubuntu 26.04.1 LTS             7.0.0-43-generic (amd64)   containerd://2.2.2
tun-control-plane   Ready    control-plane   51m     v1.37.0   172.23.0.3     <none>        Debian GNU/Linux 13 (trixie)   7.0.0-43-generic (amd64)   containerd://2.3.4
tun-worker          Ready    <none>          51m     v1.37.0   172.23.0.4     <none>        Debian GNU/Linux 13 (trixie)   7.0.0-43-generic (amd64)   containerd://2.3.4
tun-worker2         Ready    <none>          51m     v1.37.0   172.23.0.5     <none>        Debian GNU/Linux 13 (trixie)   7.0.0-43-generic (amd64)   containerd://2.3.4
```

**The Architecture in Action:**

Because our node was joined with `--node-name remote`:

1. Cilium automatically scheduled an agent pod on it.
2. The CiliumBGPClusterConfig/cilium-bgp-gpu manifest we applied in Step 4 instantly matched the node label kubernetes.io/hostname: remote.
3. The remote node peered over eBGP (AS 65004) to 192.168.14.1 (vpn-gateway), announcing its dedicated PodCIDR (10.0.3.0/24).

Our hybrid AI Kubernetes cluster is now fully unified and ready to run GPU workloads!

## Step 7: Patching CoreDNS for Hybrid Name Resolution

Before launching AI workloads, we must address a common pitfall in hybrid KinD environments: upstream DNS resolution.

By default, CoreDNS inside KinD forwards external DNS queries to /etc/resolv.conf, inheriting Docker’s internal resolver (127.0.0.11). When pods running on our remote GPU node need to download model weights from Hugging Face or pull engine containers from public registries, resolution through Docker's loopback fails or causes resolution loops.

To fix this, we point CoreDNS directly to public DNS upstreams (8.8.8.8 and 1.1.1.1).
1. Update the CoreDNS ConfigMap

Edit the ConfigMap directly:
```bash
kubectl edit cm coredns -n kube-system
```

Replace the default `forward . /etc/resolv.conf` block with explicit public resolvers:
```text
forward . 8.8.8.8 1.1.1.1 {
       max_concurrent 1000
    }
```

Your final Corefile should look like this:
```bash
kubectl get cm coredns -n kube-system -o jsonpath='{.data.Corefile}'
```
```text
.:53 {
    errors
    health {
       lameduck 5s
    }
    ready
    kubernetes cluster.local in-addr.arpa ip6.arpa {
       pods insecure
       fallthrough in-addr.arpa ip6.arpa
       ttl 30
    }
    prometheus :9153
    forward . 8.8.8.8 1.1.1.1 {
       max_concurrent 1000
    }
    cache 30 {
       disable success cluster.local
       disable denial cluster.local
    }
    loop
    reload
    loadbalance
}
```

**2. Restart CoreDNS Deployment**
Trigger a rolling restart of CoreDNS so the pods pick up the new configuration immediately:
```bash
kubectl rollout restart deployment coredns -n kube-system
kubectl rollout status deployment coredns -n kube-system
```

Now, every pod in the cluster—whether running on local KinD worker containers or across the tunnel on the remote bare-metal GPU node—will have bulletproof internet name resolution.

## Step 8: Deploying KubeAI, Securing with Gateway API, and Running Inference

Now we reach the final milestone: deploying KubeAI to manage our LLM, and exposing it to the outside world using Cilium Gateway API.

**1. Install KubeAI via Helm**

Add the official repository and install KubeAI:
```bash
helm repo add kubeai https://www.kubeai.org
helm repo update 

helm upgrade --install kubeai kubeai/kubeai \
  --namespace kubeai-operator \
  --create-namespace \
  --version 0.25.1 \
  -f infrastructure/kubeai/helm/values.yaml
```

**2. Deploy the Model (Qwen)**

Apply the Model manifest to trigger KubeAI:
```bash
kubectl apply -f infrastructure/kubeai/manifests/model.yaml
```

Because our remote GPU node was tagged with gpu=true, KubeAI schedules the inference engine (vLLM) directly on that machine, downloads the model weights, and registers the backend service.

*****

**3. Expose Inference via Cilium Gateway API**

Instead of routing heavy inference traffic back and forth through our management tunnel, we bind our Gateway directly to the physical interface of the remote GPU server (bypassing tun0 entirely):

- Direct Public IP (Bare-metal): Bind the Gateway directly to your server’s public IP (${VPN_IP}).

- Behind NAT / Private LAN: If your GPU server sits behind a router, firewall, or cloud NAT (where the OS only sees a private IP like 192.168.1.x or 10.x.x.x), bind the Gateway to that local interface IP, and forward port 8443 on your external router to it.

This guarantees that inference requests enter the GPU node directly through its physical uplink with zero encapsulation and zero management tunnel overhead.

Create a dedicated IP pool referencing our remote node's public IP:
```yaml
# infrastructure/cilium/manifests/lb.yaml
apiVersion: cilium.io/v2
kind: CiliumLoadBalancerIPPool
metadata:
  name: remote-node-lb-pool
spec:
  blocks:
    # Must be the IP assigned to the node's physical interface (e.g., eth0), NEVER the tun0 IP:
    # - Direct Bare-Metal: use your public IP (${VPN_IP}/32)
    # - Behind NAT / Private LAN: use your host's local interface IP (e.g., 192.168.1.x/32 or 10.x.x.x/32)
    - cidr: 4.3.2.1/32
```

> 💡 Important Note:
The IP in this pool must belong to the remote GPU host's primary physical network interface (e.g., eth0). Do not use the tunnel IP (192.168.14.2), as that is dedicated exclusively to intra-cluster Kubernetes control-plane traffic. If your machine is behind a NAT or router, specify its local LAN IP here so the Gateway can bind locally.

Apply the pool:
```bash
kubectl apply -f infrastructure/cilium/manifests/lb.yaml
```

**Step B: Issue Self-Signed TLS Certificate**
Generate an SSL certificate matching the remote node's public IP:
```bash

openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt \
  -subj "/CN=${VPN_IP}" \
  -addext "subjectAltName = IP:${VPN_IP}"

kubectl create secret tls my-gateway-tls --cert=tls.crt --key=tls.key
```

**Step C: Deploy the Gateway**

Define the Gateway listener on port 8443 with TLS termination:
```yaml
# infrastructure/cilium/manifests/gw.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: my-gateway
  namespace: default
  annotations:
    io.cilium/lb-ipam-pool: remote-node-lb-pool
    io.cilium/service-external-traffic-policy: Local
spec:
  gatewayClassName: cilium
  listeners:
  - name: https-my
    protocol: HTTPS
    port: 8443
    tls:
      mode: Terminate
      certificateRefs:
      - name: my-gateway-tls
    allowedRoutes:
      namespaces:
        from: All
```

> Why external-traffic-policy: Local matters: It ensures the Gateway pod running directly on the GPU node processes incoming external traffic locally, preserving client source IP and avoiding unnecessary inter-node routing back to KinD.
```bash
kubectl apply -f infrastructure/cilium/manifests/gw.yaml
```

**Step D: Secure L7 Routing with HTTPRoute**

We configure an HTTPRoute that does something powerful: it enforces API authentication at the network edge. Cilium Envoy drops any request lacking the pre-shared Bearer token before it ever reaches the KubeAI model pod:
```yaml
# infrastructure/kubeai/manifests/route.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: qwen-via-kubeai-route
  namespace: kubeai-operator
spec:
  parentRefs:
  - name: my-gateway
    namespace: default
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /openai/v1
      headers:
      - name: Authorization
        value: "Bearer ooV3ucesh2au7gaeNg3faoqu7ehoomaadu9Apheec6ahsiar2veiw7weik7coh9sooz5otiCou"
    backendRefs:
    - group: ""
      kind: Service
      name: kubeai
      namespace: kubeai-operator
      port: 80
```

Apply the route:
```bash
kubectl apply -f infrastructure/kubeai/manifests/route.yaml
```

Step E: Verify Service Allocation

Check all services across namespaces:
```bash
kubectl get svc -A
```
```text
NAMESPACE         NAME                        TYPE           CLUSTER-IP      EXTERNAL-IP       PORT(S)                  AGE
default           cilium-gateway-my-gateway   LoadBalancer   10.96.243.175   4.3.2.1   8443:30525/TCP           4h3m
default           kubernetes                  ClusterIP      10.96.0.1       <none>            443/TCP                  6h19m
kube-system       cilium-envoy                ClusterIP      None            <none>            9964/TCP                 5h16m
kube-system       kube-dns                    ClusterIP      10.96.0.10      <none>            53/UDP,53/TCP,9153/TCP   6h19m
kubeai-operator   kubeai                      ClusterIP      10.96.145.66    <none>            80/TCP                   4h31m
kubeai-operator   kubeai-open-webui           ClusterIP      10.96.234.197   <none>            80/TCP                   4h31m
```

The cilium-gateway-my-gateway service automatically acquired our public IP (4.3.2.1)!
*****

**4. Running the End-to-End Inference Test**

Send an OpenAI-compatible request from your local machine to the remote public Gateway endpoint:
```bash
. infrastructure/kind/.env

curl -s -k -X POST https://${VPN_IP}:8443/openai/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ooV3ucesh2au7gaeNg3faoqu7ehoomaadu9Apheec6ahsiar2veiw7weik7coh9sooz5otiCou" \
  -d '{
    "model": "qwen25",
    "messages": [
      {"role": "user", "content": "Hello! Who are you?"}
    ]
  }' | jq .
```

The Response:
```json
{
  "choices": [
    {
      "finish_reason": "stop",
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "Hello! I am Qwen, a large language model created by Alibaba Cloud. I am here to assist you with various tasks and answer your questions to the best of my abilities. How can I assist you today?"
      }
    }
  ],
  "created": 1795351936,
  "model": "qwen25",
  "system_fingerprint": "b10680-d7bd3bfca",
  "object": "chat.completion",
  "usage": {
    "completion_tokens": 44,
    "prompt_tokens": 35,
    "total_tokens": 79,
    "prompt_tokens_details": {
      "cached_tokens": 34
    }
  },
  "id": "chatcmpl-eyiR3L7cGeUrle7tknT2wBxIsxcgaAZW",
  "timings": {
    "cache_n": 34,
    "prompt_n": 1,
    "prompt_ms": 202.185,
    "prompt_per_token_ms": 202.185,
    "prompt_per_second": 4.945965328783045,
    "predicted_n": 44,
    "predicted_ms": 9170.435,
    "predicted_per_token_ms": 213.26593023255813,
    "predicted_per_second": 4.688981493244323
  }
}

```

*****
A Note on GPUs: The Traditional "Homework Assignment" 🎮

Of course, to run actual hardware-accelerated LLMs on the remote node, Kubernetes needs to see the GPU devices.

Once your remote host has the NVIDIA drivers and the NVIDIA Container Toolkit configured with CDI, you simply roll out the official NVIDIA Device Plugin targeted at our GPU node:
```bash
helm repo add nvdp https://nvidia.github.io/k8s-device-plugin
helm repo update 

helm upgrade -i nvdp nvdp/nvidia-device-plugin \
  --namespace nvidia-device-plugin \
  --create-namespace \
  --version 0.20.2 \
  --set runtimeClassName=nvidia \
  --set image.pullPolicy=IfNotPresent \
  --set deviceListStrategy=cdi-annotations \
  --set nvidiaDriverRoot=/ \
  --set compatWithCPUManager=true \
  --set affinity=null \
  --set-string nodeSelector.gpu="true"
```
As is tradition in the AI infrastructure world, debugging CUDA driver mismatches, kernel headers, and containerd runtime configurations is left as an exciting exercise for the reader! 😉
*****

**Conclusion**

We have successfully engineered an advanced Hybrid AI Infrastructure:

1. Zero Cloud Management Overhead: A local KinD cluster orchestrated by Containerlab runs our Control Plane for free.

2. Encapsulation-Free L3 Routing: Cilium's modern v2 BGP Control Plane peers directly with our FRR Top-of-Rack router, delivering pure L3 pod routing across local and remote nodes.

3. Optimized Inference Traffic: Instead of hairpinning heavy model inference through the VPN tunnel, Cilium Gateway API terminates client traffic directly on the public IP of the GPU node with TLS and header-based token validation.

4. Declarative AI Orchestration: With KubeAI, self-hosting state-of-the-art LLMs is as straightforward as applying a native Kubernetes manifest.

📦 Check out the full repository on GitHub: https://github.com/konstantforever/clabkindgpu
