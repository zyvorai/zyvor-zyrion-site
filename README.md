<div align="center">

<img src="docs/assets/hero.svg" width="100%" alt="Zyvor Zyrion: Every VM. One control plane.">

# Zyvor Zyrion

### Every VM. One control plane.

**The visual control plane for KubeVirt virtual machines and Kubernetes infrastructure.** A web dashboard, a terminal UI, a CLI and an API, all driven by one engine, so they always agree.

[![Status](https://img.shields.io/badge/status-preview-orange)](#status)
[![License: Zyvor Production v2.0](https://img.shields.io/badge/License-Zyvor%20Production%20v2.0-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Documentation](docs/customer/README.md) &nbsp;·&nbsp; [Releases](https://github.com/zyvorai/zyvor-zyrion-site/releases)

</div>

It is for platform teams that run KubeVirt virtual machines and want one place to operate them. **It is a preview, and the current chart and image are not published yet:** see [Status](#status).

## What it does

- **See every VM.** A visual VM command center for KubeVirt: inventory, power, consoles and a full page per machine, with a terminal UI and CLI for the same operations.
- **Move it.** Live migration and HA/DRS balancing with cooldowns and an audit trail (the live-migration assistant is a preview; see [Limits](#limits)).
- **Secure it.** Authentication on by default; local, LDAP, SAML and OIDC sign-in, SCIM v2 provisioning, WebAuthn security keys, role-based access with tenant scoping.
- **Cost it.** One price model across every cost page, recorded cost history, budgets and waste detection that starts as a dry run. Estimates, not invoices.
- **Four interfaces, one engine.** Web dashboard, terminal UI (48+ views), CLI and API.
- **Honest about previews.** Unknown values are shown as unknown, never as zero, and features that are only partly built carry a preview banner.

## Install options

| Option | How |
|---|---|
| **Helm chart** (Kubernetes) | `oci://ghcr.io/zyvorai/charts/zyrion` 0.5.1, **not published yet**. |
| **Container image** | `ghcr.io/zyvorai/zyrion-web`, pulled by the chart, **not published yet**. |
| **Linux binaries** | On the [0.5.1 release](https://github.com/zyvorai/zyvor-zyrion-site/releases/tag/v0.5.1), built under the earlier name Zeus OS (`zeus-os`, `zeus-os-web`, `zeus-os-cli`). |
| **Mac app** | A client for a running server; macOS 27 on Apple silicon. No download is attached to a release here: ask [sales@zyvor.dev](mailto:sales@zyvor.dev). [Mac app guide](docs/macos.md). |

**Requirements:** a Kubernetes cluster with amd64 nodes and [KubeVirt](https://kubevirt.io) (and CDI for image import), `helm` 3.8+ (3.14+ to upgrade) and `kubectl` ([install them](#install-the-dependencies); [full list, upgrade and uninstall](docs/customer/install.md)). Optional: Velero, Cilium, PacketWolf / Netra, an OIDC, SAML or LDAP provider.

> **This repository distributes binaries, container images, the Helm chart and documentation, and describes the native [Mac app](#mac-app). It contains no source code.**
> <a id="status"></a>**Status: preview.** The Zyrion chart and image arrive with the next release, so the Helm commands on this page do not work until then. There is no signed release: release bundles come with `SHA256SUMS`, with no signatures or SBOM. Watch [Releases](https://github.com/zyvorai/zyvor-zyrion-site/releases).

**Try it:** the public demo is unavailable at present. For a walkthrough or a trial write to [sales@zyvor.dev](mailto:sales@zyvor.dev).
**Read:** the [docs](docs/customer/README.md): install, getting started, admin basics, enterprise SSO and a page-by-page guide.
**Licence:** Zyvor Zyrion is distributed under the Zyvor Zyrion EULA. No open-source licence is granted ([details](#license)). **Price:** INR 2,20,999 per node per year including 18% GST in India; US$2,230 per node per year excl. tax outside India. **Buy / get a quote:** [zyvor.dev/buy](https://zyvor.dev/buy#zyrion) · [sales@zyvor.dev](mailto:sales@zyvor.dev).

## Capabilities

![Operate, Observe, Secure, Govern](docs-assets/capabilities.svg)

## See it

Real captures from a running Zyvor Zyrion lab (a small single-node cluster with two test VMs, so counts are modest). Dark theme shown; a Light theme ships too. Every page is a flowing web page: big numbers, hairline sections and real data, with nothing boxed in or cut off. Unknown values show a dash, never an invented zero.

![Machines: every VM with its real console screenshot](docs-assets/screens/machines.jpg)

**Machines.** Highlights, search and the one primary action on top; each VM shows its real console screenshot (a VM with none says so, instead of drawing a fake one). Click a VM to open its own full page.

![Home](docs-assets/screens/home-dark.jpg)

**Home.** Fleet health, machines, nodes, monthly cost and quick actions. Names and console previews in these captures are blurred.

### More pages

| | |
|---|---|
| ![Costs](docs-assets/screens/costs.jpg)<br>**Costs.** Monthly spend and savings from one price model you configure, with the recorded run-rate over time. Estimates, not invoices. | ![Security posture and compliance](docs-assets/screens/security.jpg)<br>**Security.** Posture score, findings by severity and compliance framework scores. |
| ![AI Center](docs-assets/screens/ai-center.jpg)<br>**AI Center.** Six advisors (AI SRE, Migration, Security, Cost, Capacity, Network) with evidence-first analysis. | ![Kubernetes](docs-assets/screens/kubernetes.jpg)<br>**Kubernetes.** Node readiness, pod counts and every day-2 surface for the container layer, one click away. |
| ![Time machine](docs-assets/screens/time-machine.jpg)<br>**Time machine.** Scrub the cluster back through recorded frames, or rewind a single VM's lifecycle. | |

## How it fits together

![Zyvor Zyrion architecture](docs-assets/architecture.svg)

Zyvor Zyrion uses KubeVirt and CDI custom resources and subresources first, rather than shelling out to `virtctl`. Optional integrations (Velero backups, Cilium networking, PacketWolf and Netra network views, identity providers) are switched on when you configure them.

## Quickstart

### Requirements

- A Kubernetes cluster with **amd64** nodes, [KubeVirt](https://kubevirt.io) (and CDI for image import) and a StorageClass
- `helm` 3.8+ (OCI chart support; 3.14+ to upgrade) and `kubectl`
- Optional: Velero, Cilium, PacketWolf / Netra, an OIDC, SAML or LDAP provider

<a id="install-the-dependencies"></a>

KubeVirt, CDI, optional snapshot support, `kubectl` and `helm`: [Install the dependencies](docs/customer/dependencies.md).

### Install Zyvor Zyrion

> **Not published yet:** the chart and image arrive with the next release, so this command does not work until then.

```bash
# Kubernetes (Helm, OCI). The chart pulls ghcr.io/zyvorai/zyrion-web and wires up cluster access.
ZYRION_ADMIN_PASSWORD="$(openssl rand -hex 16)"
helm install zyrion oci://ghcr.io/zyvorai/charts/zyrion --version 0.5.1 \
  --namespace zyrion --create-namespace \
  --set config.dataVolumeType=pvc \
  --set-string config.localAuth.adminPassword="$ZYRION_ADMIN_PASSWORD"
echo "admin password: $ZYRION_ADMIN_PASSWORD"   # store it in your password manager
kubectl -n zyrion rollout status deployment/zyrion
```

Keep `config.dataVolumeType=pvc`: with the chart's default (`hostPath`) the server does not start on a fresh node. The chart refuses to install without an admin password: set one as above, or point `config.localAuth.adminPasswordSecretRef` at a Secret.

**First sign-in:** open the dashboard as shown below and sign in as `admin` with the password you generated. If you lost it, `helm -n zyrion get values zyrion` shows the value you passed; 0.3.0 sets the `admin` password back to that value every time it starts.

**Upgrade:** use `--reset-then-reuse-values` (Helm 3.14+), not `--reuse-values`: see [Upgrade](docs/customer/install.md#upgrade).

The dashboard serves **HTTPS** out of the box. The chart generates a self-signed certificate (valid ten years, reused on upgrade), so browsers warn until you bring your own:

```bash
kubectl -n zyrion port-forward svc/zyrion 5050   # then open https://localhost:5050 and sign in as admin
--set service.type=NodePort                     # or reach it from outside the cluster
--set tls.secretName=my-cert                    # your own certificate (a Secret with tls.crt / tls.key)
--set 'tls.hosts[0]=zyrion.example.com'           # extra names in the generated certificate
--set ingress.enabled=true                      # TLS terminates at your ingress; the pod stays on HTTP
--set tls.selfSigned=false                      # plain HTTP, only behind something that terminates TLS
```

The `--set` lines above are options to add to the install command. Authentication is on by default.

| Next | Read |
|---|---|
| Prerequisites, upgrade, uninstall | [Install, upgrade and uninstall](docs/customer/install.md) |
| First five workflows | [Getting started](docs/customer/getting-started.md) |
| Daily use | [Using the dashboard](docs/customer/using-the-dashboard.md) |
| Deploy URL, auth, TLS, ports | [Admin basics](docs/customer/admin-basics.md) |
| Single sign-on | [Enterprise SSO](docs/customer/enterprise-sso.md) |
| Air-gapped clusters | [Air-gapped install](docs/AIR_GAPPED_INSTALL.md) |

## Verify what you download

The 0.5.1 Linux bundles come with `SHA256SUMS`. Nothing is signed and there is no SBOM.

## Four interfaces

```bash
zyrion                     # terminal UI, k9s-style, 48+ views
zyrion-web                 # web dashboard and API on :5050
zyrion-cli vm list         # headless CLI (see docs/cli.md); destructive commands need --yes
curl -H "Authorization: Bearer $TOKEN" https://zyrion.example.com/api/v1/vms
```

The container image contains the web server (`zyrion-web`) only. The terminal UI and CLI are in the Linux release bundles; in 0.5.1 they are still named `zeus-os` and `zeus-os-cli`.

See the [CLI reference](docs/cli.md) and the [API notes](docs/api/README.md). An OpenAPI spec, Python and Go SDKs, a Terraform provider and an Ansible collection are not published in this repository; ask sales for them.

## Mac app

A native macOS client for a running Zyvor Zyrion server, built with SwiftUI. It talks to the same REST API as the web dashboard, so it shows what the other interfaces show. **Early preview.** It requires macOS 27 (Apple silicon). No download is attached to a release in this repository at present.

**Licence key (30-day trial).** This applies to builds newer than 1.0.0; the 1.0.0 build has no licence screen. The Mac app checks a signed licence key (it starts with `ZYV1.`) on your Mac against a public key built into the app; nothing is sent to Zyvor. A 30-day trial key is free from [sales@zyvor.dev](mailto:sales@zyvor.dev); the trial applies to the paid production licence and support. Enforcement is soft: nothing is disabled when a trial or licence ends, the app only shows its licence status (no key, trial with days left, licensed, expired) at the bottom of the window and under **Zyrion > Licence…**.

What it does today, and what has only been unit-tested and not run against a live server: [Mac app features](docs/macos-features.md). Most write actions, both consoles, notifications, Shortcuts actions and the certificate trust prompt are in the second group.

## Security and identity

- Authentication is on by default; local, LDAP, SAML and OIDC sign-in, plus [SCIM v2](docs/SCIM.md) provisioning and [WebAuthn](docs/WEBAUTHN.md) security keys.
- Role-based access with tenant scoping, and an audit trail on actions.
- Risky network changes use a preview-then-apply gate.
- Releases are planned to ship signed, with checksums and an SBOM.

Report vulnerabilities privately to **security@zyvor.dev**. See [SECURITY.md](SECURITY.md).

## Documentation

| Goal | Document |
|---|---|
| Customer docs, page by page | [docs/customer](docs/customer/README.md) |
| Install, upgrade, uninstall | [docs/customer/install.md](docs/customer/install.md) |
| Getting started | [docs/customer/getting-started.md](docs/customer/getting-started.md) |
| Admin basics | [docs/customer/admin-basics.md](docs/customer/admin-basics.md) |
| Enterprise SSO | [docs/customer/enterprise-sso.md](docs/customer/enterprise-sso.md) |
| CLI | [docs/cli.md](docs/cli.md) |
| SCIM provisioning | [docs/SCIM.md](docs/SCIM.md) |
| WebAuthn | [docs/WEBAUTHN.md](docs/WEBAUTHN.md) |
| Air-gapped install | [docs/AIR_GAPPED_INSTALL.md](docs/AIR_GAPPED_INSTALL.md) |

## Limits

These parts are only partly built:

| Feature | State | What it does, and what it does not |
|---|---|---|
| Live Migration Assistant | Preview | Plan and start live VM migrations with a guided wizard. Some pre-checks are estimates and the target node is not yet passed to KubeVirt. |
| Migration Factory | Partial | Batch-migrate and convert VMs, including disk conversion, across nodes and storage as a supervised campaign. Cross-cluster migration is not implemented yet. |
| Cost Intelligence Dashboard | Partial | Per-VM and per-namespace cost from a price model you configure, with trends and drill-down. A model, not billing data. |
| Distributed Tracing & APM | Partial | Service list, request rate and error rate from PacketWolf flows. Latency percentiles are shown only when measured, otherwise unknown. |
| Timeline & Gantt View | Partial | Chronological timeline of events and remediation actions, and Gantt-style operation views. |
| Patch Center | Partial | Patch readiness checks and patch planning. Zyvor Zyrion does not execute patches yet. |
| Macros & Batch Actions | Preview | Bulk operations across many resources. Macro recording and replay is not yet available. |
| GitOps Sync (Argo/Flux) | Partial | Read-only view of Flux and Argo CD sync state and drift for objects that already exist in the cluster. |
| Disaster Recovery Orchestration | Partial | DR plans with measured RPO and a real restore test into a scratch namespace. Failover and execute steps are simulated and labelled as such. |
| Multi-Cluster Fleet | Partial | Register remote clusters, connect, probe health and compare counts per cluster. Moving VMs between clusters is not implemented yet. |
| Cluster Upgrade & Lifecycle | Partial | Upgrade pre-checks and version-skew rules for cluster and node upgrades. Zyvor Zyrion does not execute upgrades yet. |

<a id="every-feature"></a>

## Every feature

The full catalogue, feature by feature: [docs/FEATURES.md](docs/FEATURES.md).

## Part of the Zyvor platform

| Product | Role |
|---|---|
| **Zyvor Zyrion** | Cloud and KubeVirt control plane (this repo) |
| [**hypercluster**](https://github.com/zyvorai/hypercluster) | Kubernetes cluster lifecycle for bare metal and private cloud |
| [**machina**](https://github.com/zyvorai/zyvor-machina) | Private cloud on KVM |
| [**netra**](https://github.com/zyvorai/zyvor-netra) | eBPF network observability and emergency control |
| [**hermes / iris**](https://github.com/zyvorai/iris) | Application layer for Kubernetes |
| [**guestkit**](https://github.com/zyvorai/zyvor-guestkit) | VM disk inspection |

More at [zyvor.dev](https://zyvor.dev).

## License

Source-available under the [Zyvor Production Licence v2.0](LICENSE) (SPDX `LicenseRef-Zyvor-Production-2.0`). Copyright © 2026 Zyvor AI Labs Private Limited.

**Free, with no order** ([Zyrion Site Free Use Addendum](FREE-USE-ADDENDUM.md)): evaluate on any number of nodes for 60 days (no production use), or run up to 3 nodes, production included. Other use needs a paid Order.

Prices: INR incl. 18% GST in India; US dollars excl. tax elsewhere (VAT, GST or sales tax added where applicable). Pay online by UPI, card or netbanking; international cards work (charged in rupees). Orders of USD 5,000 or more and quotes are invoiced in USD through Skydo. Custom pricing: contact sales@zyvor.dev.
