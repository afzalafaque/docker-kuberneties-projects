# Ubuntu Three-Node Preparation for Kubernetes

## 1. Project Overview

This document describes the preparation of three Ubuntu Linux virtual machines before Kubernetes cluster installation.

The environment was created using VMware Workstation with VMnet8 NAT networking.

The objective was to prepare three independent Ubuntu nodes with unique hostnames, static IP addresses, network connectivity and SSH access.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Virtualization | VMware Workstation |
| Operating System | Ubuntu 26.04.1 LTS |
| Network Mode | VMnet8 NAT |
| Network Subnet | 192.168.64.0/24 |
| Gateway | 192.168.64.2 |
| DNS | 192.168.64.2 |
| Network Interface | ens33 |
| Linux User | k8s |

## 3. Three-Node Infrastructure

| Node | Role | Static IP |
|---|---|---|
| k8s-master | Control Plane | 192.168.64.10 |
| k8s-worker1 | Worker 1 | 192.168.64.11 |
| k8s-worker2 | Worker 2 | 192.168.64.12 |

All three VMs were configured with unique hostnames and network identities.

## 4. Linux User and System Verification

The regular Linux user `k8s` was used for routine administration.

Commands used:

```bash
whoami
id
groups
sudo -l
hostname
hostnamectl
cat /etc/os-release
```

Administrative operations were performed using sudo rather than remaining in a root shell.

## 5. Configure Unique Hostnames

The following commands were used on the respective VMs.

### Control Plane

```bash
sudo hostnamectl set-hostname k8s-master
```

### Worker 1

```bash
sudo hostnamectl set-hostname k8s-worker1
```

### Worker 2

```bash
sudo hostnamectl set-hostname k8s-worker2
```

Verify:

```bash
hostname
hostnamectl
```

## 6. VMware Network Configuration

VMware Workstation used VMnet8 in NAT mode.

| Setting | Value |
|---|---|
| Network | VMnet8 |
| Mode | NAT |
| Subnet | 192.168.64.0/24 |
| Gateway | 192.168.64.2 |
| DHCP Range | 192.168.64.128–192.168.64.254 |

The three static IP addresses were outside the observed DHCP pool.

Network inspection commands:

```bash
ip -br addr
ip link show ens33
ip route
nmcli connection show --active
resolvectl status ens33
```

## 7. Static IP Configuration Using Netplan

The three nodes were configured with static IPv4 addresses.

| Node | Static Address | Gateway |
|---|---|---|
| k8s-master | 192.168.64.10/24 | 192.168.64.2 |
| k8s-worker1 | 192.168.64.11/24 | 192.168.64.2 |
| k8s-worker2 | 192.168.64.12/24 | 192.168.64.2 |

Before editing the Netplan configuration, a backup was created.

```bash
sudo cp /etc/netplan/00-installer-config.yaml \
/etc/netplan/00-installer-config.yaml.backup
```

The Netplan YAML configuration used the following settings:

- Interface: ens33
- DHCP IPv4: Disabled
- Static IPv4 address assigned per node
- Default gateway: 192.168.64.2
- DNS server: 192.168.64.2

### Validate Netplan configuration

```bash
sudo chmod 600 /etc/netplan/00-installer-config.yaml
sudo netplan generate
echo $?
```

### Safely test the configuration

```bash
sudo netplan try --timeout 120
```

The configuration was tested and accepted after verifying connectivity.

**Important:** Netplan settings should be applied carefully. Use the VMware console when changing the network configuration of a VM, and maintain a backup.

## 8. Verify Network Connectivity

The following commands were used to verify the network configuration.

```bash
ip -4 addr show ens33
ip route

ping -c 4 192.168.64.2
ping -c 4 8.8.8.8
ping -c 4 google.com
```

These checks verified the static IP address, default gateway, internet connectivity and DNS resolution.

## 9. Configure Hostname Resolution

The three nodes were mapped in `/etc/hosts` on all three VMs.

Required mappings:

```text
192.168.64.10 k8s-master
192.168.64.11 k8s-worker1
192.168.64.12 k8s-worker2
```

Verify hostname resolution:

```bash
getent hosts k8s-master
getent hosts k8s-worker1
getent hosts k8s-worker2
```

## 10. Configure SSH Access

SSH service status was checked on all three nodes.

```bash
sudo systemctl status ssh --no-pager
sudo systemctl is-active ssh
sudo systemctl is-enabled ssh
```

If the SSH server was missing, it could be installed using:

```bash
sudo apt update
sudo apt install openssh-server -y
sudo systemctl enable --now ssh
```

### Test SSH from the Master

```bash
ssh k8s@k8s-worker1
hostname
exit

ssh k8s@k8s-worker2
hostname
exit
```

SSH connectivity was verified between the master and both workers.

## 11. VM Identity Preparation

During initial clone preparation, unique Linux machine IDs and SSH host keys were generated for the cloned VMs.

Relevant commands:

```bash
sudo truncate -s 0 /etc/machine-id
sudo systemd-machine-id-setup

sudo rm -f /etc/ssh/ssh_host_*
sudo ssh-keygen -A

sudo reboot
```

**Important:** This is a one-time cloning preparation procedure. Do not repeat these identity-changing commands on your established Kubernetes nodes.

## 12. Final Verification

| Verification | Recorded Result |
|---|---|
| Ubuntu installation | Completed |
| Unique hostnames | Configured |
| Static IP addresses | Verified |
| Gateway connectivity | Successful |
| DNS resolution | Verified |
| Hostname resolution | Verified |
| SSH service | Active and enabled |
| Master-to-worker SSH | Tested |
| Docker | Installed and tested |

## 13. Conclusion

Three Ubuntu virtual machines were successfully prepared for the self-managed Kubernetes cluster.

The VMs had unique hostnames, static IP configurations, network connectivity and SSH access.

This Linux infrastructure preparation provided the foundation for the subsequent containerd configuration and Kubernetes kubeadm installation.

## 14. Next Phase

The next phase involved:

- Disabling swap.
- Loading Linux kernel modules.
- Configuring sysctl networking.
- Preparing containerd for Kubernetes.
- Installing kubeadm, kubelet and kubectl.

- ## 15. Screenshot Evidence

### Master Node Network Configuration

![Master Network Configuration](../screenshots/kubernetes-network-connectivity.png)

### Three-Node Cluster Registration

![Kubernetes Nodes](../screenshots/kubernetes-nodes-ready.png)

