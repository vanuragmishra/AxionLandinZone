# Azure Landing Zone — Reference Architecture

> Architecture target and guidance, not a claim every control is already deployed.

~~~mermaid
flowchart TB
  Entra[Entra ID: MFA, CA, PIM] --> Mg[Management Groups: Policy, RBAC, Budgets]
  Mg --> Hub[Connectivity: Hub VNet, Firewall, DNS]
  Mg --> Spoke[Workload subscriptions and spoke VNets]
  Hub <--> Spoke
  Spoke --> PE[Private Endpoints]
  PE --> KV[Key Vault]
  Hub --> Mon[Central Log Analytics, Monitor, Sentinel]
  Spoke --> Mon
  CI[CI using OIDC federation] --> Plan[Validate, scan, plan]
  Plan --> Approval[Protected approval]
  Approval --> Apply[Terraform apply]
  Apply --> Spoke
~~~

## Principles
- Separate platform/connectivity and workload boundaries by subscription and management group.
- Use hub-and-spoke or Virtual WAN based on scale; centralize controlled egress and DNS.
- Prefer private endpoints, private DNS, managed identities and Key Vault; public exposure is opt-in.
- Enforce policy, tags, diagnostic settings, region/SKU constraints and budget alerts.
- Remote state must be encrypted, versioned, access-restricted and locking-enabled.
- Prefer workload identity federation/OIDC over long-lived service-principal secrets.
- Production apply should consume reviewed plan artifacts behind protected approval.

## Lifecycle
fmt → validate → lint/security scan → plan → review → approval → apply → drift detection.

## Repository map
- Modules/AZ_Resource_Group: reusable resource-group provisioning.
- Modules/AZ_Storage_Account: storage account provisioning.
- Preprod and Prod: environment roots; verify completeness before use.

Review [production readiness](production-readiness.md) before any real production deployment.
