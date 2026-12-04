# Kubernetes Installation Using kubeadm

## 1. Overview

This document explains the installation of Kubernetes on a three-node Ubuntu cluster using kubeadm.

The installation includes Kubernetes APT repository configuration, package installation, version pinning, image pulling and control-plane initialization.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Operating System | Ubuntu 26.04.1 LTS |
| Kubernetes Version | 1.37.3 |
| Installation Tool | kubeadm |
| Node Agent | kubelet |
| CLI Tool | kubectl |
| Container Runtime | containerd 2.4.2 |
| Control Plane | k8s-master |
| Workers | k8s-worker1, k8s-worker2 |

## 3. Disable Swap

Run on ALL THREE NODES.

```bash
sudo swapoff -a
sudo cp /etc/fstab /etc/fstab.bak
sudo sed -i -E '/^[^#].*[[:space:]]swap[[:space:]]/ s/^/#/' /etc/fstab
```

Verify:

```bash
swapon --show
free -h
sudo grep -nE 'swap|swap.img' /etc/fstab
```

The lab verified that no active swap entries remained.

## 4. Load Required Kernel Modules

Run on ALL THREE NODES.

Create the persistent configuration:

```bash
sudo tee /etc/modules-load.d/k8s.conf <<EOF
overlay
br_netfilter
EOF
```

Load the modules:

```bash
sudo modprobe overlay
sudo modprobe br_netfilter
```

Verify:

```bash
lsmod | grep -E '^(overlay|br_netfilter)\b'
sudo cat /etc/modules-load.d/k8s.conf
```

## 5. Configure Kubernetes Networking Parameters

Run on ALL THREE NODES.

Create the configuration:

```bash
sudo tee /etc/sysctl.d/k8s.conf <<EOF
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
EOF
```

Apply settings:

```bash
sudo sysctl --system
```

Verify:

```bash
sysctl net.bridge.bridge-nf-call-iptables
sysctl net.bridge.bridge-nf-call-ip6tables
sysctl net.ipv4.ip_forward
```

Each parameter should report a value of 1.

## 6. Add Kubernetes APT Repository

Run on ALL THREE NODES.

Update packages and install required utilities:

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl gpg
sudo install -d -m 0755 /etc/apt/keyrings
```

Download and configure the Kubernetes signing key:

```bash
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.37/deb/Release.key | sudo gpg --dearmor --yes -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```

Set permissions:

```bash
sudo chmod 644 /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```

Add the Kubernetes repository:

```bash
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.37/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
```

Update package metadata:

```bash
sudo chmod 644 /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
```

Check available package versions:

```bash
apt-cache policy kubeadm kubelet kubectl
```

## 7. Install Kubernetes Components

### On the Master Node

Run on k8s-master:

```bash
sudo apt-get install -y kubeadm=1.37.3-1.1 kubelet=1.37.3-1.1 kubectl=1.37.3-1.1
```

Prevent automatic package upgrades:

```bash
sudo apt-mark hold kubelet kubeadm kubectl
```

Verify:

```bash
kubeadm version
kubelet --version
kubectl version --client
apt-mark showhold
```

### On Worker Nodes

Run separately on k8s-worker1 and k8s-worker2:

```bash
sudo apt-get install -y kubeadm=1.37.3-1.1 kubelet=1.37.3-1.1
```

Hold package versions:

```bash
sudo apt-mark hold kubeadm kubelet
```

Verify:

```bash
kubeadm version
kubelet --version
apt-mark showhold
```

kubectl was installed on the master for cluster administration. It was not required on the workers in this lab.

## 8. Pull Kubernetes Control Plane Images

Run on MASTER only.

List required images:

```bash
sudo kubeadm config images list --kubernetes-version v1.37.3
```

Pull images using containerd:

```bash
sudo kubeadm config images pull \
  --cri-socket unix:///run/containerd/containerd.sock \
  --kubernetes-version v1.37.3
```

Verify downloaded images:

```bash
sudo ctr -n k8s.io images ls -q
```

The lab recorded successful image pulls for the Kubernetes control-plane and system components.

## 9. Initialize the Kubernetes Control Plane

Run ONCE on k8s-master:

```bash
sudo kubeadm init \
  --apiserver-advertise-address=192.168.64.10 \
  --pod-network-cidr=10.244.0.0/16 \
  --cri-socket=unix:///run/containerd/containerd.sock \
  --kubernetes-version=v1.37.3
```

The command initializes the control plane, generates the required certificates and kubeconfigs, and starts the Kubernetes control-plane components.

**Important:** Run kubeadm init only once on the control-plane node. Worker nodes must join this cluster using kubeadm join, not kubeadm init.

## 10. Installation Summary

| Component | Recorded Version |
|---|---|
| kubeadm | 1.37.3 |
| kubelet | 1.37.3 |
| kubectl | 1.37.3 |
| containerd | 2.4.2 |
| CNI | Flannel |

## 11. Troubleshooting

### APT CD-ROM Repository Error

An APT update error involving `file:/cdrom` was encountered during the lab.

Diagnose it using:

```bash
grep -RniE 'cdrom|file:/cdrom' /etc/apt/sources.list /etc/apt/sources.list.d/ 2>/dev/null
```

Inspect the relevant APT source file and disable only the stale CD-ROM entry. Retain valid Ubuntu and Kubernetes repositories.

### Swap Preflight Error

Check:

```bash
swapon --show
```

Review active swap entries in `/etc/fstab`.

### Kubernetes Package Version Verification

Check:

```bash
kubeadm version
kubelet --version
kubectl version --client
```

## 12. Conclusion

Kubernetes packages were installed on the three Ubuntu nodes, and the control plane was initialized on the master using kubeadm.

The next phase involved configuring kubectl, deploying Flannel CNI and joining both worker nodes.

## 13. Related Documentation

- [Cluster Architecture](01-Cluster-Architecture.md)
- [Ubuntu Node Preparation](02-Ubuntu-Node-Preparation.md)
- [Containerd Configuration](03-Containerd-Configuration.md)
- [Cluster Verification](07-Cluster-Verification.md)
