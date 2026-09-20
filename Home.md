# AuditSphere production configuration

Use this Wiki as the operational entry point for configuring Microsoft Entra ID, SharePoint Online, Microsoft Graph, and Microsoft Purview for a production deployment.

## Pages

- [Production Configuration Guide](Production-Configuration-Guide)
- [Production Entra ID Configuration](Production-Entra-ID-Configuration)
- [Production SharePoint Configuration](Production-SharePoint-Configuration)

## Go-live warning

This documentation is a deployment guide, not evidence that a tenant is production-ready. Activation requires approved credentials, selected-resource grants, provider capability tests, positive protection readback, recovery and operations approval, and independent review.

Never put passwords, client secrets, certificates, private keys, access tokens, or connection-string values in this Wiki, Git, issues, or logs. Keep `ExternalEffects__Enabled=false` until the approved live provider composition and external gates are ready.

The implementation contract remains [AuditSphereOps.md](https://github.com/nirzaf/AuditSphere/blob/master/AuditSphereOps.md) in the repository.
