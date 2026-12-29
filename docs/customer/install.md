# Install, upgrade and uninstall

> **Not published yet: the Zyrion chart and image arrive with the next release, so these install commands do not work until then.**

This page covers the Helm chart `oci://ghcr.io/zyvorai/charts/zyrion`, version 0.5.1 (not published yet; see [What you can download today](#what-you-can-download-today)).

## Prerequisites

| You need | Notes |
|----------|-------|
| A Kubernetes cluster with **amd64** nodes | The published image `ghcr.io/zyvorai/zyrion-web:0.5.1` is built for `linux/amd64` only. There is no arm64 image. |
| [KubeVirt](https://kubevirt.io), in phase `Deployed` | Zyvor Zyrion operates KubeVirt; it does not install it. Tested on a single-node k3s cluster with KubeVirt v1.10.0. |
| [CDI](https://github.com/kubevirt/containerized-data-importer) | For importing and uploading disk images. Tested with CDI v1.67.0. |
| A StorageClass | For VM disks, and for the Zyvor Zyrion data volume (see below). |
| `helm` 3.8 or later and `kubectl` | 3.8 is the first Helm release with OCI chart support on by default. Upgrades as written below need 3.14 or later. |
| Permission to create cluster-wide roles | The chart installs a ClusterRole and a ClusterRoleBinding. |
| Network access to `ghcr.io` | Or mirror the chart and image first: [Air-gapped install](../AIR_GAPPED_INSTALL.md). |

Commands to install KubeVirt, CDI, the optional snapshot support, `kubectl` and `helm`: [Install the dependencies](dependencies.md).

The pod requests 100m CPU and 128Mi of memory and is limited to 500m and 256Mi.

Optional: a CSI VolumeSnapshotClass (VM snapshots that include disks), Velero (backups), Prometheus (history), Cilium, and an OIDC, SAML or LDAP provider.

Check the cluster before installing:

```bash
kubectl get nodes -L kubernetes.io/arch
kubectl get kubevirt -A
kubectl get crd datavolumes.cdi.kubevirt.io
kubectl get storageclass
```

## What you can download today

| Item | Available |
|------|-----------|
| Helm chart `oci://ghcr.io/zyvorai/charts/zyrion` 0.5.1 | Not published yet |
| Container image `ghcr.io/zyvorai/zyrion-web` 0.5.1 (web dashboard and API) | Not published yet |
| Linux binary bundle | On the [0.5.1 release](https://github.com/zyvorai/zyvor-zyrion-site/releases/tag/v0.5.1), under the earlier name Zeus OS |
| Mac app DMG | Not attached to a release in this repository at present. Ask [sales@zyvor.dev](mailto:sales@zyvor.dev). |
| Terminal UI (`zyrion`) and CLI (`zyrion-cli`) | In the 0.5.1 Linux bundles (amd64 and arm64) on the [releases page](https://github.com/zyvorai/zyvor-zyrion-site/releases), where they are still named `zeus-os` and `zeus-os-cli`. The container image contains only the web server, `zyrion-web`. Everything else on this page works without them. |

There are no signatures or SBOM files for the chart or image yet.

## Install

Generate the admin password (needs `openssl`) and install:

```bash
ZYRION_ADMIN_PASSWORD="$(openssl rand -hex 16)"
helm install zyrion oci://ghcr.io/zyvorai/charts/zyrion --version 0.5.1 \
  --namespace zyrion --create-namespace \
  --set config.dataVolumeType=pvc \
  --set-string config.localAuth.adminPassword="$ZYRION_ADMIN_PASSWORD"
echo "admin password: $ZYRION_ADMIN_PASSWORD"   # store it in your password manager
```

`config.dataVolumeType=pvc` keeps users, sessions, tokens and history on a PersistentVolumeClaim (`zyrion-data`, 5Gi, default StorageClass; set `config.dataVolumeStorageClass` to choose another). Keep it: with the chart's default (`hostPath`) the server cannot write to its data directory on a fresh node, fails with `Permission denied` while creating the user store, and does not start.

Verify and open the dashboard:

```bash
kubectl -n zyrion rollout status deployment/zyrion
kubectl -n zyrion port-forward svc/zyrion 5050
# open https://localhost:5050 and sign in as admin with the password you generated
```

The certificate is self-signed unless you supply one, so the browser warns. For other ways to expose the service and for your own certificate see [Admin basics](admin-basics.md).

## Upgrade

To move to a newer chart version:

1. Back up Zyvor Zyrion state (the data volume above).
2. Note the values you set: `helm -n zyrion get values zyrion`.
3. Upgrade, keeping them and taking the new version's defaults for everything else (needs Helm 3.14 or later):

```bash
helm upgrade zyrion oci://ghcr.io/zyvorai/charts/zyrion --version NEW_VERSION \
  --namespace zyrion --reset-then-reuse-values
kubectl -n zyrion rollout status deployment/zyrion
```

Do not use `--reuse-values`: it also keeps old defaults you never set. Upgrading from 0.3.0 that way would keep the cluster-wide Secret read permission (`rbac.helmReleases`, on by default in 0.3.0, off by default in 0.5.1). Without it the Helm page cannot list releases; set `rbac.helmReleases=true` if you want that page to work.

What has been checked: re-running this upgrade on 0.3.0 kept the generated TLS certificate. An upgrade from 0.3.0 to 0.5.1 has not been tested.

With 0.3.0 (not re-checked on 0.5.1), the server sets the `admin` password back to `config.localAuth.adminPassword` when it starts. If you change that password in the dashboard, update the Helm value too.

## Uninstall

```bash
helm uninstall zyrion --namespace zyrion
```

This removes the server and its cluster roles. Your virtual machines, disks and VM snapshots stay; KubeVirt and CDI are not touched.

Helm deliberately keeps these, so that a reinstall finds its state:

- the PersistentVolumeClaim `zyrion-data`
- the Secret `zyrion-mfa-secrets`

To remove Zyvor Zyrion data for good (this cannot be undone):

```bash
kubectl -n zyrion delete pvc zyrion-data
kubectl -n zyrion delete secret zyrion-mfa-secrets
```

If you installed with the `hostPath` data volume, also delete `/var/lib/zyrion-data` on the node. Some features store their settings as ConfigMaps in a `zyrion-system` namespace; check it with `kubectl -n zyrion-system get configmap`. Delete a namespace only after confirming that it holds no virtual machines or disks you want to keep.
