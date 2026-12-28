# Install the dependencies

What a cluster and your workstation need before installing Zyvor Zyrion. [Back to the README](https://github.com/zyvorai/zyvor-zyrion-site#readme)

Zyvor Zyrion needs a cluster that already runs KubeVirt (it does not install it), plus a few client tools on the machine you install from. Skip whatever you already have. The versions are the ones to use with this guide; permissions and the other prerequisites are listed in [Install, upgrade and uninstall](install.md#prerequisites).

## Cluster dependencies

| Dependency | Needed for | Version |
|---|---|---|
| Kubernetes with **amd64** nodes and a default StorageClass | Everything | Tested on single-node k3s |
| [KubeVirt](https://kubevirt.io) | Virtual machines | v1.10.0 |
| [CDI](https://github.com/kubevirt/containerized-data-importer) | Disk import and upload | v1.67.0 |
| CSI snapshot controller and a VolumeSnapshotClass | Optional: VM snapshots that include disks | external-snapshotter v8.7.1 |

If you have no cluster yet, k3s is the shortest way to a single node: `curl -sfL https://get.k3s.io | sh -` (see [k3s.io](https://k3s.io)).

KubeVirt and CDI (cluster-admin kubeconfig required):

```bash
KUBEVIRT_VERSION=v1.10.0
CDI_VERSION=v1.67.0

kubectl create -f "https://github.com/kubevirt/kubevirt/releases/download/${KUBEVIRT_VERSION}/kubevirt-operator.yaml"
kubectl wait crd/kubevirts.kubevirt.io --for=condition=Established --timeout=2m
kubectl create -f "https://github.com/kubevirt/kubevirt/releases/download/${KUBEVIRT_VERSION}/kubevirt-cr.yaml"

kubectl create -f "https://github.com/kubevirt/containerized-data-importer/releases/download/${CDI_VERSION}/cdi-operator.yaml"
kubectl wait crd/cdis.cdi.kubevirt.io --for=condition=Established --timeout=2m
kubectl create -f "https://github.com/kubevirt/containerized-data-importer/releases/download/${CDI_VERSION}/cdi-cr.yaml"

kubectl -n kubevirt wait kv/kubevirt --for=condition=Available --timeout=15m
kubectl wait cdi/cdi --for=condition=Available --timeout=10m
```

On nodes without hardware virtualization (`/dev/kvm`), for testing only, switch KubeVirt to software emulation:

```bash
kubectl -n kubevirt patch kubevirt kubevirt --type=merge \
  -p '{"spec":{"configuration":{"developerConfiguration":{"useEmulation":true}}}}'
```

Optional VM snapshots. Skip the first two commands if your distribution already ships the snapshot CRDs and controller. The last command **replaces** the KubeVirt feature gate list (empty on a fresh install); on an existing cluster add `Snapshot` to your list instead. You also need a CSI driver that supports snapshots and a `VolumeSnapshotClass` for it (k3s `local-path` does not).

```bash
BASE=https://raw.githubusercontent.com/kubernetes-csi/external-snapshotter/v8.7.1
for f in volumesnapshotclasses volumesnapshotcontents volumesnapshots; do
  kubectl apply -f "$BASE/client/config/crd/snapshot.storage.k8s.io_$f.yaml"
done
kubectl apply -f "$BASE/deploy/kubernetes/snapshot-controller/rbac-snapshot-controller.yaml" \
  -f "$BASE/deploy/kubernetes/snapshot-controller/setup-snapshot-controller.yaml"
kubectl -n kubevirt patch kubevirt kubevirt --type=merge \
  -p '{"spec":{"configuration":{"developerConfiguration":{"featureGates":["Snapshot"]}}}}'
```

Check the cluster:

```bash
kubectl get nodes -L kubernetes.io/arch
kubectl get kubevirt -A
kubectl get crd datavolumes.cdi.kubevirt.io
kubectl get storageclass
```

## Client tools

`kubectl`, `helm` 3.14 or later, and `openssl`.

Linux (Ubuntu, Debian, Fedora, RHEL and compatible):

```bash
# packages: use the line for your distribution
sudo apt-get update && sudo apt-get install -y curl ca-certificates openssl tar   # Ubuntu / Debian
sudo dnf install -y ca-certificates openssl tar                                   # Fedora / RHEL (curl is preinstalled)

ARCH=$(uname -m | sed 's/x86_64/amd64/;s/aarch64/arm64/')

# kubectl (latest stable; keep it within one minor version of your cluster)
K8S=$(curl -fsSL https://dl.k8s.io/release/stable.txt)
curl -fsSLO "https://dl.k8s.io/release/${K8S}/bin/linux/${ARCH}/kubectl"
echo "$(curl -fsSL "https://dl.k8s.io/release/${K8S}/bin/linux/${ARCH}/kubectl.sha256")  kubectl" | sha256sum -c -
sudo install -m 755 kubectl /usr/local/bin/kubectl

# helm
HELM=v3.22.1
curl -fsSLO "https://get.helm.sh/helm-${HELM}-linux-${ARCH}.tar.gz"
curl -fsSLO "https://get.helm.sh/helm-${HELM}-linux-${ARCH}.tar.gz.sha256sum"
sha256sum -c "helm-${HELM}-linux-${ARCH}.tar.gz.sha256sum"
tar -xzf "helm-${HELM}-linux-${ARCH}.tar.gz"
sudo install -m 755 "linux-${ARCH}/helm" /usr/local/bin/helm

# optional: virtctl, matching your KubeVirt version
curl -fsSL -o virtctl "https://github.com/kubevirt/kubevirt/releases/download/v1.10.0/virtctl-v1.10.0-linux-${ARCH}"
sudo install -m 755 virtctl /usr/local/bin/virtctl
```

macOS ([Homebrew](https://brew.sh); `openssl` is preinstalled):

```bash
brew install kubectl helm
brew install virtctl   # optional
```
