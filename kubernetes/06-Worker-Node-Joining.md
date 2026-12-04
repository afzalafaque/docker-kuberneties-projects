# Kubernetes Worker Node Joining Using kubeadm

## 1. Overview

This document explains how two Ubuntu worker nodes were joined to the Kubernetes control plane using kubeadm.

The cluster consists of one control-plane node and two worker nodes.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Kubernetes Version | 1.37.3 |
| Container Runtime | containerd 2.4.2 |
| Control Plane | k8s-master |
| Control Plane IP | 192.168.64.10 |
| Worker 1 | k8s-worker1 |
| Worker 1 IP | 192.168.64.11 |
| Worker 2 | k8s-worker2 |
| Worker 2 IP | 192.168.64.12 |
| CRI Socket | /run/containerd/containerd.sock |

## 3. Prerequisites

Before joining the worker nodes, the following preparation was completed:

- Ubuntu installed on all three VMs.
- Unique hostnames and static IP addresses configured.
- Network connectivity verified between nodes.
- SSH connectivity tested.
- Swap disabled.
- Required kernel modules loaded.
- Kubernetes networking parameters configured.
- Containerd configured with SystemdCgroup enabled.
- Kubernetes packages installed.
- Control plane initialized.
- Flannel CNI deployed.

## 4. Generate Worker Join Command

Run on the MASTER node only.

Generate a fresh, short-lived bootstrap token and join command:

```bash
sudo kubeadm token create --ttl 2h --print-join-command
```

This command generates a bootstrap token with a two-hour lifetime and prints the base join command.

The generated command contains:

- Kubernetes API server address.
- Bootstrap token.
- CA certificate hash.

**Security:** Keep the generated output private. Never publish the actual token or join command in a public GitHub repository.

## 5. Join Worker 1

Run on k8s-worker1.

Use the generated join command from the master, adding the containerd CRI socket.

```bash
sudo kubeadm join 192.168.64.10:6443 \
  --token TOKEN_VALUE_FROM_MASTER \
  --discovery-token-ca-cert-hash sha256:HASH_FROM_MASTER \
  --cri-socket=unix:///run/containerd/containerd.sock
```

Replace the sample token and hash values with the actual values generated on the master.

Expected success message:

```text
This node has joined the cluster
```

## 6. Join Worker 2

Run separately on k8s-worker2.

Use the same join procedure and the still-valid generated bootstrap token.

```bash
sudo kubeadm join 192.168.64.10:6443 \
  --token TOKEN_VALUE_FROM_MASTER \
  --discovery-token-ca-cert-hash sha256:HASH_FROM_MASTER \
  --cri-socket=unix:///run/containerd/containerd.sock
```

Expected success message:

```text
This node has joined the cluster
```

The kubelet performs TLS bootstrap and receives its secure connection details from the Kubernetes API server.

## 7. Verify Worker Node Registration

Run on the MASTER node.

```bash
kubectl get nodes -o wide
```

Expected cluster inventory:

| Node | Role | IP Address | Expected Status |
|---|---|---|---|
| k8s-master | Control Plane | 192.168.64.10 | Ready |
| k8s-worker1 | Worker | 192.168.64.11 | Ready |
| k8s-worker2 | Worker | 192.168.64.12 | Ready |

The completed lab showed all three nodes in Ready status.

## 8. Additional Verification Commands

Check node details:

```bash
kubectl describe node k8s-worker1
kubectl describe node k8s-worker2
```

Check all Pods:

```bash
kubectl get pods -A -o wide
```

Check cluster events:

```bash
kubectl get events -A --sort-by=.lastTimestamp
```

Check kubelet service on an affected worker:

```bash
sudo systemctl status kubelet --no-pager
```

Check kubelet logs:

```bash
sudo journalctl -u kubelet -n 100 --no-pager
```

## 9. Bootstrap Token Management

List available bootstrap tokens on the master:

```bash
sudo kubeadm token list
```

Delete a token that should be revoked:

```bash
sudo kubeadm token delete TOKEN_ID_TO_REVOKE
```

If a token appears in a screenshot or shared terminal transcript, treat it as exposed, revoke it and generate a new one.

Deleting a bootstrap token after a worker completes TLS bootstrap does not remove that worker from the cluster.

## 10. Troubleshooting

### Worker Node NotReady

Initial checks:

```bash
kubectl describe node k8s-worker1
kubectl get pods -A -o wide
```

On the affected worker:

```bash
sudo systemctl status kubelet --no-pager
sudo journalctl -u kubelet -n 100 --no-pager
sudo systemctl status containerd --no-pager
```

Also check node IP configuration, routing, firewall rules and Flannel status.

### CRI Runtime Not Detected

Verify containerd:

```bash
sudo systemctl is-active containerd
sudo ctr plugins ls
```

Verify the CRI socket:

```text
/run/containerd/containerd.sock
```

### CoreDNS Pods Pending

Inspect Flannel deployment and Pod networking:

```bash
kubectl get pods -n kube-flannel
kubectl get pods -n kube-system
```

CoreDNS requires functional Pod networking.

## 11. Final Cluster Results

The completed lab recorded:

- One Kubernetes control-plane node.
- Two successfully joined worker nodes.
- All three nodes reporting Ready.
- Kubernetes version 1.37.3.
- Containerd runtime version 2.4.2.
- Flannel networking operational.

## 12. Conclusion

Both Ubuntu worker nodes were successfully joined to the Kubernetes control plane using kubeadm.

The three-node cluster was verified using kubectl, and all nodes reached Ready status.

This demonstrates practical experience in Kubernetes cluster bootstrapping, worker-node registration, container runtime configuration and cluster administration.

## 13. Related Documentation

- [Cluster Architecture](01-Cluster-Architecture.md)
- [Ubuntu Node Preparation](02-Ubuntu-Node-Preparation.md)
- [Containerd Configuration](03-Containerd-Configuration.md)
- [Kubernetes Installation](04-Kubernetes-Installation.md)
- [Flannel Networking](05-Flannel-Networking.md)
- [Cluster Verification](07-Cluster-Verification.md)
