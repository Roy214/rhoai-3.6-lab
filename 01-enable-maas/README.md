# 01 – Enable MaaS on RHOAI 3.6 EA2

Follow the steps in order. Based on the RHOAI 3.5 docs and checked on a 3.6 EA2 cluster.

| Step | File | What it does |
|---|---|---|
| 1 | [01-prerequisites.md](01-prerequisites.md) | LeaderWorkerSet, RHCL 1.4.x or 1.5, Kuadrant, Authorino TLS |
| 2 | [02-gateway.md](02-gateway.md) | GatewayClass and `maas-default-gateway` |
| 3 | [03-database.md](03-database.md) | PostgreSQL and `maas-db-config` (lab setup) |
| 4 | [04-enable-maas.md](04-enable-maas.md) | DataScienceCluster: AI Gateway, MaaS, OGX |
| 5 | [05-verify.md](05-verify.md) | Health checks |
| 6 | Observability | To be added after re-testing on 3.6 EA2 |
| 7 | [07-dashboard-flags.md](07-dashboard-flags.md) | Dashboard flags (maasAuthPolicies deprecated in 3.6) |
| 8 | [08-components.md](08-components.md) | Running pods and resources (MaaS, external models) |

Also required (per the 3.5 docs): User Workload Monitoring enabled on the cluster. Without it, MaaS may show `Degraded`.
