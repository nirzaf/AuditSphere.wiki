# AuditSphere production deployment

This Wiki is the operational entry point for deploying AuditSphereOps, a .NET 10 / Blazor / EF Core / PostgreSQL modular monolith with Microsoft Entra ID, SharePoint Online, Microsoft Graph, and optional Microsoft Purview integration.

This Wiki is the primary source for deployment-guidance documentation. Update these pages first; Google Docs and other copied guides are non-authoritative convenience copies and may be stale.

## Pages

- [Production Configuration Guide](Production-Configuration-Guide)
- [Production Environment Settings](Production-Environment-Settings)
- [Production Entra ID Configuration](Production-Entra-ID-Configuration)
- [Production SharePoint Configuration](Production-SharePoint-Configuration)
- [Production Purview Configuration](Production-Purview-Configuration)
- [Production Readiness Checklist](Production-Readiness-Checklist)

## Safety boundary

These pages explain configuration. They are not evidence that a tenant is production-ready and do not replace owner, compliance, signing, recovery, or independent-review approval.

Never put passwords, client secrets, certificates, private keys, access tokens, cookies, bootstrap proofs, or connection-string values in this Wiki, Git, issues, or logs. Keep `ExternalEffects__Enabled=false` until the approved live provider composition exists and the applicable external gates have observed evidence.

The authoritative repository contract is [docs/SPECIFICATION.md](https://github.com/nirzaf/AuditSphere/blob/master/docs/SPECIFICATION.md). The implementation references in these pages point to the current onboarding branch where needed.
