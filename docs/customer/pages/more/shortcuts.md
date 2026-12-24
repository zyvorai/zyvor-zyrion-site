# Shortcuts

## Purpose

Build and run small automations from a fixed list of safe actions, without writing scripts.

## When to use it

- Repeat the same operation across VMs or nodes (snapshot, restart, drain a node for maintenance)
- Notify on-call through a configured channel as the last step of a sequence
- Give teammates a one-click version of a runbook step

## How to get there

- Route: `/shortcuts` (listed as **Automation** in the Delivery group)
- Related: `/auto-remediation`, `/alerting` (notification channels)

## Operate from the console (UX)

1. Open `/shortcuts` and pick a template or choose **New shortcut**.
2. Add steps from the supported actions: snapshot, restart, start, live-migrate, cordon, evacuate and notify. Each step names its target, for example `vm:<namespace>/<name>`.
3. Run it. Zyrion does a preflight first, then runs the steps in order and **stops at the first failure**; the results panel shows each step.
4. Stop and evacuate need a platform administrator and an explicit confirmation. Unknown action types fail loudly rather than being skipped.
5. A **notify** step uses a channel from Alerting → Channels.
