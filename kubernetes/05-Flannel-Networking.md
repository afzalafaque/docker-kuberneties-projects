# Kubernetes Flannel CNI Networking

## 1. Overview

Flannel is a Container Network Interface (CNI) plugin used to provide Pod networking across Kubernetes nodes.

In this three-node Kubernetes lab, Flannel was deployed after initializing the control plane using kubeadm.

## 2. Lab Network Configuration

| Component | Configuration |
|---|---|
| CNI Plugin | Flannel |
| Pod Network CIDR | 10.244.0.0/16 |
| Control Plane IP | 192.168.64.10 |
| Worker 1 IP | 192.168.64.11 |
| Worker 2 IP | 192.168.64.12 |
| Container Runtime | containerd 2.4.2 |

**Important:** The Flannel network configuration must match the Pod CIDR specified during kubeadm initialization.

## 3. Configure kubectl

Run as the normal Linux user `k8s` on the master node.

Create the kubeconfig directory:

```bash
mkdir -p $HOME/.kube
```

Copy the Kubernetes administrator configuration:

```bash
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
```

Set file ownership:

```bash
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

The kubeconfig file enables the regular Linux user to administer the Kubernetes cluster using kubectl.

**Security:** Never upload `/etc/kubernetes/admin.conf` or `$HOME/.kube/config` to a public GitHub repository.

## 4. Initial Cluster Inspection

Run on the master:

```bash
kubectl get nodes
kubectl get pods -A
```

Before deploying a CNI plugin, the control-plane node may show `NotReady`, and CoreDNS Pods may remain `Pending`.

This is expected until Pod networking is configured.

## 5. Deploy Flannel CNI

Run on the master:

```bash
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```

This command applies the Flannel Kubernetes resources, including its namespace, service account, RBAC permissions, ConfigMap and DaemonSet.

Flannel runs across the Kubernetes nodes and provides the Pod network.

## 6. Verify Flannel Networking

Check Flannel Pods:

```bash
kubectl get pods -n kube-flannel
```

Check Kubernetes system Pods:

```bash
kubectl get pods -n kube-system
```

Check cluster nodes:

```bash
kubectl get nodes -o wide
```

### Expected Results

- Flannel Pods should reach `Running`.
- CoreDNS Pods should reach `Running`.
- All three Kubernetes nodes should report `Ready`.

## 7. Recorded Lab Results

The completed lab showed:

| Component | Recorded Result |
|---|---|
| Flannel Pods | Running |
| CoreDNS Pods | Running |
| Control Plane | Ready |
| Worker 1 | Ready |
| Worker 2 | Ready |
| Pod CIDR | 10.244.0.0/16 |

## 8. Understanding Flannel

Flannel provides network connectivity between Pods running on different Kubernetes nodes.

It helps Kubernetes workloads communicate across the cluster using the configured Pod network.

## 9. Troubleshooting Commands

Inspect Flannel Pods:

```bash
kubectl get pods -n kube-flannel -o wide
```

Inspect Flannel resources:

```bash
kubectl get all -n kube-flannel
```

Inspect cluster events:

```bash
kubectl get events -A --sort-by=.lastTimestamp
```

Inspect node status:

```bash
kubectl describe nodes
```

## 10. Reproducibility Considerations

The lab used the Flannel `latest` release URL.

For repeatable team or production deployments, select and record a specific Flannel release and retain the exact manifest used.

Always verify that its configured Pod network matches the CIDR specified during kubeadm initialization.

## 11. Conclusion

Flannel CNI was deployed successfully in the three-node Kubernetes cluster.

After Pod networking was configured, the Flannel Pods and CoreDNS Pods reached Running status, and all three nodes reported Ready.

## 12. Related Documentation

- [Cluster Architecture](01-Cluster-Architecture.md)
- [Ubuntu Node Preparation](02-Ubuntu-Node-Preparation.md)
- [Containerd Configuration](03-Containerd-Configuration.md)
- [Kubernetes Installation](04-Kubernetes-Installation.md)
- [Worker Node Joining](06-Worker-Node-Joining.md)
- [Cluster Verification](07-Cluster-Verification.md)
