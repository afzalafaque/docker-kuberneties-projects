# Kubernetes Three-Node Cluster Verification

## 1. Project Overview

This document demonstrates the verification of a self-managed three-node Kubernetes cluster built using Ubuntu Linux and VMware Workstation.

The cluster consists of one control-plane node and two worker nodes.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Operating System | Ubuntu 26.04.1 LTS |
| Virtualization | VMware Workstation |
| Kubernetes | v1.37.3 |
| Container Runtime | containerd 2.4.2 |
| Networking | Flannel CNI |
| Pod Network CIDR | 10.244.0.0/16 |
| Linux User | k8s |

## 3. Kubernetes Node Verification

Command executed on the master node:

```bash
kubectl get nodes -o wide
```

### Recorded Cluster Results

| Node | Role | IP Address | Status |
|---|---|---|---|
| k8s-master | Control Plane | 192.168.64.10 | Ready |
| k8s-worker1 | Worker | 192.168.64.11 | Ready |
| k8s-worker2 | Worker | 192.168.64.12 | Ready |

All three nodes reported Ready in the captured terminal output.

### Screenshot Evidence

![Kubernetes Nodes Ready](../screenshots/kubernetes-nodes-ready.png)

## 4. Kubernetes Pod Verification

Commands executed:

```bash
kubectl get pods -A
kubectl get pods -n kube-flannel
kubectl get pods -n kube-system
```

The captured output shows the Kubernetes system components, Flannel networking Pods, CoreDNS Pods and an application Pod.

### Screenshot Evidence

![Kubernetes Pods Running](../screenshots/kubernetes-pods-running.png)

## 5. Container Runtime Verification

Kubernetes uses containerd through the Container Runtime Interface (CRI).

Commands executed:

```bash
sudo systemctl is-active containerd

sudo ctr plugins ls | grep 'io.containerd.cri.v1'

sudo containerd config dump | grep -E 'disabled_plugins|SystemdCgroup'
```

Recorded verification:
- Containerd service: Active
- CRI images plugin: OK
- CRI runtime plugin: OK
- Disabled plugins: None
- SystemdCgroup: true

### Screenshot Evidence

![Containerd CRI Verification](../screenshots/containerd-cri-verification.png)

## 6. Network Connectivity Verification

The master node was tested against both worker nodes.

Commands executed:

```bash
ip -4 -br addr show ens33
ip route

ping -c 4 192.168.64.11
ping -c 4 192.168.64.12
```

Recorded results:
- Worker 1 connectivity: Successful
- Worker 2 connectivity: Successful
- Packet loss: 0% for both tests

### Screenshot Evidence

![Kubernetes Network Connectivity](../screenshots/kubernetes-network-connectivity.png)

## 7. Conclusion

The captured verification results demonstrate that:

- The three-node Kubernetes cluster is operational.
- All three nodes report Ready.
- Kubernetes system and Flannel Pods are running.
- Containerd CRI plugins are functioning.
- Master-to-worker network connectivity has been verified.

This project demonstrates practical experience in Linux administration, container runtimes, Kubernetes cluster administration and infrastructure troubleshooting.

## 8. Project Repository

GitHub: https://github.com/afzalafaque/docker-kubernetes-projects
