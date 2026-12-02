# Containerd Configuration for Kubernetes

## 1. Overview

Containerd was configured as the Kubernetes container runtime in this three-node kubeadm cluster.

Docker Engine is retained for separate Docker command practice. Kubernetes uses containerd through the Container Runtime Interface (CRI).

## 2. Configuration

The following setting was enabled in the containerd configuration:

```toml
[plugins.'io.containerd.cri.v1.runtime'.containerd.runtimes.runc.options]
SystemdCgroup = true
```

**Configuration file:** `/etc/containerd/config.toml`

Note: This is the relevant configuration snippet, not the complete containerd configuration file.

## 3. Verification Commands

Run the following commands on all three nodes:

- k8s-master
- k8s-worker1
- k8s-worker2

### 3.1 Check containerd service status

```bash
sudo systemctl is-active containerd
```

Expected output:

```text
active
```

### 3.2 Verify Kubernetes CRI plugins

```bash
sudo ctr plugins ls | grep 'io.containerd.cri.v1'
```

Expected result: CRI images and runtime plugins report `ok`.

### 3.3 Verify containerd configuration

```bash
sudo containerd config dump | grep -E 'disabled_plugins|SystemdCgroup'
```

Expected output should include:

```text
disabled_plugins = []
SystemdCgroup = true
```

## 4. Kubernetes CRI Socket

Kubernetes used the following containerd socket:

```text
/run/containerd/containerd.sock
```

## 5. Validation Results

The configuration is considered verified when:

- Containerd service is active.
- CRI images and runtime plugins report OK.
- No plugins are disabled.
- SystemdCgroup is set to true.

## 6. Conclusion

Containerd provides the container runtime used by Kubernetes in this three-node kubeadm cluster.

Docker Engine and containerd have different roles in this lab environment.

**Note:** Record actual command outputs and screenshots after executing the verification commands.
