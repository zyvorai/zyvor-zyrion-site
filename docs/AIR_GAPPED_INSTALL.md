# Air-gapped install

> **You cannot do this yet.** Neither the Zyrion Helm chart (`oci://ghcr.io/zyvorai/charts/zyrion`) nor the container image (`ghcr.io/zyvorai/zyrion-web`) is published: `ghcr.io` refuses both `helm pull` and `docker pull`. The steps below describe the procedure for when they are. See [what you can download today](customer/install.md#what-you-can-download-today), or ask [sales@zyvor.dev](mailto:sales@zyvor.dev).

For environments without outbound internet from the cluster.

Read the prerequisites in [Install, upgrade and uninstall](customer/install.md) first; KubeVirt and CDI must already run in the enclave.

## Carry the chart and image across

On a connected machine:

```bash
helm pull oci://ghcr.io/zyvorai/charts/zyrion --version 0.5.1          # writes zyrion-0.5.1.tgz
docker pull --platform linux/amd64 ghcr.io/zyvorai/zyrion-web:0.5.1
docker save -o zyrion-web-0.5.1.tar ghcr.io/zyvorai/zyrion-web:0.5.1
```

Move both files into the enclave, then load the image and push it to your registry:

```bash
docker load -i zyrion-web-0.5.1.tar
docker tag ghcr.io/zyvorai/zyrion-web:0.5.1 REGISTRY/zyrion-web:0.5.1
docker push REGISTRY/zyrion-web:0.5.1
```

## Configure engines offline

Set explicit URLs — auto-discovery will not reach node IPs outside the enclave. Put what you need in `values-airgap.yaml`:

```yaml
config:
  transivaUrl: "https://engines.internal:5080"
  hyper2kvmUrl: "https://engines.internal:5070"
  guestkitUrl: "https://engines.internal:5092"
  packetwolfHost: "packetwolf.internal"
  packetwolfTls: true
```

## Deploy

```bash
helm install zyrion ./zyrion-0.5.1.tgz --namespace zyrion --create-namespace \
  --set image.repository=REGISTRY/zyrion-web \
  --set config.dataVolumeType=pvc \
  --set-string config.localAuth.adminPassword='YOUR_PASSWORD'
# add -f values-airgap.yaml if you configured engines
```

## Verification

```bash
kubectl -n zyrion rollout status deployment/zyrion
kubectl -n zyrion port-forward svc/zyrion 5050 &
curl -k https://localhost:5050/health
```

PacketWolf and migration engines are optional; the dashboard degrades gracefully when engines are unreachable.
