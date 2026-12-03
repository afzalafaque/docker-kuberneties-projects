# Kubernetes Three-Node Cluster Architecture

## 1. Project Overview

This project demonstrates a self-managed Kubernetes cluster deployed using Ubuntu Linux virtual machines on VMware Workstation.

The cluster consists of:
- One Control Plane node
- Two Worker nodes
- Containerd as the Kubernetes container runtime
- Flannel as the Container Network Interface (CNI)

## 2. Infrastructure Environment

| Component | Configuration |
|---|---|
| Hypervisor | VMware Workstation |
| Operating System | Ubuntu 26.04.1 LTS |
| Network Mode | VMnet8 NAT |
| Network Subnet | 192.168.64.0/24 |
| Gateway / DNS | 192.168.64.2 |
| Kubernetes Version | 1.37.3 |
| Containerd Version | 2.4.2 |
| CNI | Flannel |
| Pod CIDR | 10.244.0.0/16 |

## 3. Cluster Node Configuration

| Node | Role | Static IP |
|---|---|---|
| k8s-master | Control Plane | 192.168.64.10 |
| k8s-worker1 | Worker | 192.168.64.11 |
| k8s-worker2 | Worker | 192.168.64.12 |

## 4. Architecture Diagram

```mermaid
flowchart TB
    A["VMware Workstation<br/>VMnet8 NAT<br/>192.168.64.0/24"]

    A --> M["k8s-master<br/>Control Plane<br/>192.168.64.10"]

    A --> W1["k8s-worker1<br/>Worker Node<br/>192.168.64.11"]

    A --> W2["k8s-worker2<br/>Worker Node<br/>192.168.64.12"]

    M --> F["Flannel CNI<br/>Pod Network<br/>10.244.0.0/16"]
    W1 --> F
    W2 --> F
```

## 5. Kubernetes Components

### Control Plane

The control plane manages the Kubernetes cluster.

Main components:

- kube-apiserver: Provides the Kubernetes API.
- kube-scheduler: Assigns Pods to suitable nodes.
- kube-controller-manager: Runs controllers to maintain the desired cluster state.
- etcd: Stores cluster state and configuration.

### Worker Nodes

The worker nodes execute application workloads.

Main components:

- kubelet: Communicates with the control plane and manages Pods on the node.
- containerd: Runs containers through the Kubernetes Container Runtime Interface.
- Flannel: Provides Pod networking.

## 6. Container Runtime

Docker Engine is installed for separate containerization practice.

Kubernetes uses containerd through the CRI interface.

CRI socket:

```text
/run/containerd/containerd.sock
```

## 7. Network Architecture

| Network | Purpose |
|---|---|
| 192.168.64.0/24 | VMware VM network |
| 10.244.0.0/16 | Kubernetes Pod network |
| 172.17.0.0/16 | Docker bridge network |

Flannel provides communication between Pods across the Kubernetes nodes.

## 8. Project Scope and Limitations

This is a learning and practical demonstration environment.

- One control-plane node.
- Two worker nodes.
- VMware NAT networking.
- Flannel overlay networking.
- Manual cluster configuration.

This is not a production high-availability Kubernetes architecture.

## 9. Project Evidence

Cluster verification, running Pods, containerd configuration and network connectivity evidence are documented in:

[07 - Cluster Verification](07-Cluster-Verification.md)

## 10. Author

**Afzal Afaque**

GitHub: https://github.com/afzalafaque

Cloud, Linux, Infrastructure and DevOps Projects
