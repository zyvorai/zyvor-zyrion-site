# Provider Portal

## Purpose

For service providers running Zyvor Zyrion for several customers: one view of every tenant's size and health.

## When to use it

- Check which tenants are healthy or degraded at a glance
- Watch capacity (CPU and memory) per tenant
- See how many approvals are waiting across tenants

## How to get there

- Route: `/provider-portal`
- Needs the **MSP** edition; on other editions the route shows an upgrade notice instead of data.
- Related: `/tenancy`, `/change-approval`

## Operate from the console (UX)

1. Open `/provider-portal`. The top row shows the number of tenants, their namespaces, pending approvals and average health.
2. The **Tenant health** table lists each tenant with its namespaces, CPU, memory and a health score.
3. Where PacketWolf is connected, the first tenant's network posture is shown below the table.
4. Tenant-scoped users do not see other tenants; this page is for platform administrators.
