# Production Readiness Checklist

- [ ] Subscription/environment boundaries and least-privilege RBAC established.
- [ ] Entra MFA, Conditional Access, PIM/JIT and emergency access reviewed.
- [ ] Remote state configured; versioning, locking, access restrictions and recovery tested.
- [ ] CI uses OIDC federation; secrets are not committed or placed in tfvars.
- [ ] PR runs fmt, validate, lint, IaC scan and cost estimation.
- [ ] Apply requires protected environment approval and reviewed plan.
- [ ] Private endpoints, DNS, ingress/egress and firewall rules threat-modelled.
- [ ] Defender, diagnostic settings, central logs and alert owners configured.
- [ ] Critical-resource protection, deletion and drift alerts enabled.
- [ ] Backup/restore, RTO/RPO and incident response exercised.
- [ ] Tags, budgets, quotas and ownership metadata enforced.
- [ ] Recovery and rollback procedures documented.

Checklist completion must be backed by evidence and operational tests.
