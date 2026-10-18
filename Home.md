# AuditSphere production deployment

This Wiki is the operational entry point for deploying AuditSphereOps, a .NET 10 / Angular / EF Core / PostgreSQL modular monolith with Microsoft Entra ID and selected-resource SharePoint/Microsoft Graph integration.

This Wiki is the primary source for deployment-guidance documentation. Update these pages first; Google Docs and other copied guides are non-authoritative convenience copies and may be stale.

## Pages

- [Development Tenant and Local Verification](Development-Tenant-and-Local-Verification) — historical non-production Entra/sign-in and synthetic verification evidence
- [Production Configuration Guide](Production-Configuration-Guide)
- [Production Environment Settings](Production-Environment-Settings)
- [Client tenant Microsoft 365 CLI setup](Production-Entra-ID-Configuration) — Entra, Graph, SharePoint, Exchange, SMTP/Resend, DNS and rotation
- [Production SharePoint Configuration](Production-SharePoint-Configuration)
- [Production Readiness Checklist](Production-Readiness-Checklist)

## Safety boundary

These pages explain configuration. They are not evidence that a tenant is production-ready and do not replace owner, compliance, signing, recovery, or independent-review approval.

Never put passwords, client secrets, certificates, private keys, access tokens, cookies, bootstrap proofs, or connection-string values in this Wiki, Git, issues, or logs. Keep `ExternalEffects__Enabled=false` until the approved live provider composition exists and the applicable external gates have observed evidence.

The authoritative repository contract is the [current system specification](https://github.com/nirzaf/AuditSphere/blob/master/docs/requirements/auditsphere-accounting-module-requirements-current.md); current implementation and open gates are recorded in the [execution ledger](https://github.com/nirzaf/AuditSphere/blob/master/docs/execution/status.json). Purview and eSignature provider integrations are outside the approved product scope.

## R2R blueprint scope review

The repository owner approved the seven-module STE-R2R-ARCH-001 scope and accepted the [reviewed T001 current-code inventory](https://github.com/nirzaf/AuditSphere/blob/042611a70afdc97c006bf9b75ba58037cc0654a3/docs/task_breakdown/tracking/auditsphere-r2r-tracker-current-baseline-inventory.md). The [T001 task card](https://github.com/nirzaf/AuditSphere/blob/cc0ac83/docs/task_breakdown/tasks/00_Baseline/auditsphere-r2r-task-t001-baseline-current-state-inventory.md) records the exact reviewed commit and decision. This accepts the scope baseline, not the remaining R2R tasks or production readiness.

The repository owner also approved the [T002 architectural direction at exact reviewed commit `779480c`](https://github.com/nirzaf/AuditSphere/blob/779480c613b49f0e6ee1a818864ef48b5b8bd607/docs/task_breakdown/tracking/auditsphere-r2r-tracker-architecture-transaction-ownership.md). The [T002 task card](https://github.com/nirzaf/AuditSphere/blob/938d5ac/docs/task_breakdown/tasks/00_Baseline/auditsphere-r2r-task-t002-architecture-contracts-transaction-ownership.md) records that decision and the remaining transaction-owner, shared-contract and professional-role handoff work. Use current task-card front matter for completion status; this historical approval does not accept any live tenant or production capability.
