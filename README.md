# Kubernetes The Hard Way

In this project, I am following Kelsey Hightower's `Kubernetes The Hard Way` guide to install Kubernetes.

I think this project will be very instructive, and the feedback I have heard so far supports that.

This project is not intended to be yet another fork of "Kubernetes The Hard Way." Instead, I plan to share my impressions after completing the cluster: what I learned, what I found easy or difficult-in short, my overall thoughts on the project.

You can find the original repository here: https://github.com/kelseyhightower/kubernetes-the-hard-way

# Prerequisites

I will use the following machines:

| Name    | Description            | CPU | RAM   | Storage |
|---------|------------------------|-----|-------|---------|
| My PC   | Administration host    | 16  | 26GB  |  1TB    |
| server  | Kubernetes server      | 1   | 2GB   | 20GB    |
| node-0  | Kubernetes worker node | 1   | 2GB   | 20GB    |
| node-1  | Kubernetes worker node | 1   | 2GB   | 20GB    |

# Virtual Machines

The `Vagrantfile` defines these three Ubuntu 22.04 virtual machines using the
Libvirt-compatible `generic/ubuntu2204` box, with one CPU, 2GB of memory, a
20GB virtual disk, and fixed private IP addresses. Install the `vagrant-libvirt`
plugin, then start them with `vagrant up --provider=libvirt`. Connect to a
machine with `vagrant ssh server`, `vagrant ssh node-0`, or `vagrant ssh node-1`.

# Downloaded Binaries

I am building this lab with Kubernetes 1.35, so I selected binaries compatible
with that version.

| Binary | Version |
|---|---|
| `kubectl` | v1.35.11 |
| `kube-apiserver` | v1.35.11 |
| `kube-controller-manager` | v1.35.11 |
| `kube-scheduler` | v1.35.11 |
| `kube-proxy` | v1.35.11 |
| `kubelet` | v1.35.11 |
| `crictl` | v1.35.0 |
| `runc` | v1.6.0 |
| CNI plugins | v1.10.0 |
| `containerd` | v2.4.3 |
| `etcd`, `etcdctl` | v3.6.6 |

Extract the component binaries from the release archives and organize them
under the `downloads` directory:

```
{
  ARCH=$(dpkg --print-architecture)
  mkdir -p downloads/{client,cni-plugins,controller,worker}
  tar -xvf downloads/crictl-v1.35.0-linux-${ARCH}.tar.gz \
    -C downloads/worker/
  tar -xvf downloads/containerd-2.4.3-linux-${ARCH}.tar.gz \
    --strip-components 1 \
    -C downloads/worker/
  tar -xvf downloads/cni-plugins-linux-${ARCH}-v1.10.0.tgz \
    -C downloads/cni-plugins/
  tar -xvf downloads/etcd-v3.6.6-linux-${ARCH}.tar.gz \
    -C downloads/ \
    --strip-components 1 \
    etcd-v3.6.6-linux-${ARCH}/etcdctl \
    etcd-v3.6.6-linux-${ARCH}/etcd
  mv downloads/{etcdctl,kubectl} downloads/client/
  mv downloads/{etcd,kube-apiserver,kube-controller-manager,kube-scheduler} \
    downloads/controller/
  mv downloads/{kubelet,kube-proxy} downloads/worker/
  mv downloads/runc.${ARCH} downloads/worker/runc
}
```

The rest of the lab follows Kelsey's tutorial.

# Provisioning Compute Resources

I had already provisioned my infrastructure with Vagrant, so I skipped this section and kept only the `machines.txt` file:

```
192.168.56.10 server.kubernetes.local server
192.168.56.11 node-0.kubernetes.local node-0 10.200.0.0/24
192.168.56.12 node-1.kubernetes.local node-1 10.200.1.0/24
```

# Provisioning a CA and Generating TLS Certificates

Since I provisioned the machines with Vagrant, I used a different method to copy the certificates to each worker node:

```
set -e

for host in node-0 node-1; do
  vagrant ssh-config "$host" > ".vagrant/${host}-ssh-config"

  scp -F ".vagrant/${host}-ssh-config" \
    ca.crt "${host}.crt" "${host}.key" \
    "${host}:/tmp/"

  vagrant ssh "$host" -c \
    "sudo install -d -m 0755 /var/lib/kubelet &&
     sudo install -m 0644 /tmp/ca.crt /var/lib/kubelet/ca.crt &&
     sudo install -m 0644 /tmp/${host}.crt /var/lib/kubelet/kubelet.crt &&
     sudo install -m 0600 /tmp/${host}.key /var/lib/kubelet/kubelet.key &&
     rm -f /tmp/ca.crt /tmp/${host}.crt /tmp/${host}.key"
done
```

Instead of connecting directly as `root`, these commands use Vagrant's SSH access as the `vagrant` user and `sudo` to install the files.

# Generating Kubernetes Configuration Files for Authentication

I completed this section fairly quickly. The goal was to create kubeconfig files for `kubelet` and `kube-proxy` and copy them to the worker nodes. I also created kubeconfig files for `kube-scheduler` and `kube-controller-manager` and copied them to the control-plane machine (`server`). These files allow the components to authenticate as clients with the Kubernetes API server.

# Generating the Data Encryption Config and Key

Kubernetes stores cluster state, application configuration, and secrets. It supports encrypting this data at rest.


# Bootstrapping the etcd Cluster

Kubernetes components are stateless and store cluster state in etcd.
I copied the `etcd` binary and created the `etcd` service.

# Bootstrapping the Kubernetes Control Plane

## RBAC for Kubelet Authorization

This section configures RBAC permissions that allow the Kubernetes API server to access the Kubelet API on each worker node. This access is required to retrieve metrics and logs, and to execute commands in pods.

# Copying Files to the Worker Nodes

```
set -e

for HOST in node-0 node-1; do
  SUBNET=$(awk -v host="$HOST" '$3 == host { print $4 }' machines.txt)
  [ -n "$SUBNET" ] || { echo "No pod subnet found for $HOST"; exit 1; }

  mkdir -p ".vagrant/generated/$HOST"
  sed "s|SUBNET|$SUBNET|g" configs/10-bridge.conf \
    > ".vagrant/generated/$HOST/10-bridge.conf"
  sed "s|SUBNET|$SUBNET|g" configs/kubelet-config.yaml \
    > ".vagrant/generated/$HOST/kubelet-config.yaml"

  vagrant ssh-config "$HOST" > ".vagrant/${HOST}-ssh-config"

  scp -F ".vagrant/${HOST}-ssh-config" \
    ".vagrant/generated/$HOST/10-bridge.conf" \
    ".vagrant/generated/$HOST/kubelet-config.yaml" \
    "${HOST}:~/"
done
```

```
for HOST in node-0 node-1; do
  scp -F ".vagrant/${HOST}-ssh-config" \
    downloads/worker/* \
    downloads/client/kubectl \
    configs/99-loopback.conf \
    configs/containerd-config.toml \
    configs/kube-proxy-config.yaml \
    units/containerd.service \
    units/kubelet.service \
    units/kube-proxy.service \
    "${HOST}:~/"
done
```

```
for HOST in node-0 node-1; do
  vagrant ssh "$HOST" -c 'mkdir -p ~/cni-plugins'

  scp -F ".vagrant/${HOST}-ssh-config" \
    downloads/cni-plugins/* \
    "${HOST}:~/cni-plugins/"
done
```

# Verifying the Worker Nodes

This is where things got interesting. I expected the following output from:

```bash
kubectl --kubeconfig admin.kubeconfig get nodes -o wide
```

```text
NAME     STATUS   ROLES    AGE    VERSION
node-0   Ready    <none>   1m     v1.35.11
node-1   Ready    <none>   10s    v1.35.11
```

Instead, I got:

```text
No resources found
```

To investigate, I checked the kubelet logs on the worker nodes. They showed errors like these:

```text
Dec 08 21:07:38 node-0 kubelet[15636]: I1208 21:07:38.411502   15636 csi_plugin.go:990] Failed to contact API server when waiting for CSINode publishing: Get "https://server.kubernetes.local:6443/apis/storage.k8s.io/v1/csinodes/node-0?resourceVersion=0": dial tcp: lookup server.kubernetes.local on 127.0.0.53:53: server misbehaving

Dec 08 21:07:39 node-0 kubelet[15636]: I1208 21:07:39.410269   15636 csi_plugin.go:990] Failed to contact API server when waiting for CSINode publishing: Get "https://server.kubernetes.local:6443/apis/storage.k8s.io/v1/csinodes/node-0?resourceVersion=0": dial tcp: lookup server.kubernetes.local on 127.0.0.53:53: server misbehaving
```

The workers could not resolve `server.kubernetes.local`, so they could not reach the API server or register with the cluster.

The tutorial covers host resolution in the [Host Lookup Table step](https://github.com/kelseyhightower/kubernetes-the-hard-way/blob/master/docs/03-compute-resources.md), where it adds entries to `/etc/hosts` on the cluster machines.

I had skipped that step because I was using Vagrant and assumed it would configure name resolution for me. That was a mistake: Vagrant configured the VMs' hostnames, but it did not add these custom names to their `/etc/hosts` files.

To fix the issue, I connected to the VMs with Vagrant and added the following host entries to `/etc/hosts` on each machine:

```text
192.168.56.10 server.kubernetes.local server
192.168.56.11 node-0.kubernetes.local node-0
192.168.56.12 node-1.kubernetes.local node-1
```


The tutorial does not install `kubelet` on the control-plane machine. It runs etcd and the control-plane components on `server`, while `kubelet` runs on the worker nodes.

The project has been interesting and instructive. I was apprehensive because I thought it would be difficult, but it has been manageable. I had already practiced bootstrapping Kubernetes with `kubeadm`, so I was familiar with many of the concepts used in this lab.