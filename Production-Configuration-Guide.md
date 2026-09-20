# Production Configuration Guide

AuditSphereOps uses Microsoft Entra ID for identity, Microsoft Graph and SharePoint Online for documents, and Microsoft Purview for records controls.

These pages are deployment guidance, not evidence that a tenant is configured. Production activation requires approved credentials, selected-resource grants, provider capability tests, Purview protection readback, recovery and operations approval, and independent review.

## Pages

- [Production Entra ID Configuration](Production-Entra-ID-Configuration)
- [Production SharePoint Configuration](Production-SharePoint-Configuration)

## Non-negotiable rules

- Use separate production registrations and credentials from development and staging.
- Key identities by Entra tenant ID (tid) plus object ID (oid); never by UPN or email alone.
- Use Microsoft Graph Sites.Selected plus explicit site grants; never widen a routine worker to tenant-wide Graph scopes.
- Keep app-only document and records credentials out of the web process.
- Store secret references, not secret values, in deployment configuration; rotate and audit them.
- Keep ExternalEffects__Enabled=false until the approved live adapters and external gates are ready.
- Do not call a policy submission, local simulation, or successful HTTP call production proof without observed external readback.

## Repository source of truth

The implementation contract and acceptance requirements are maintained in the repository specification: [AuditSphereOps.md](https://github.com/nirzaf/AuditSphere/blob/master/AuditSphereOps.md). Update these Wiki pages when the approved production topology or provider boundary changes.