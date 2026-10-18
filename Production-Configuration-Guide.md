# AuditSphere customer deployment configuration

AuditSphere uses the existing ASP.NET Core API with Angular staff/client interfaces, PostgreSQL, durable workers and separately authorized Microsoft capabilities. The legacy Blazor host has been retired. Deploy one fixed approved firm tenant per installation; another Microsoft tenant is not merely another client record.

## Read in this order

1. [Client tenant CLI setup](Production-Entra-ID-Configuration): inputs, distinct registrations, exact permissions, certificate/secret handling, initial administrator, consent, SharePoint, mail, DNS and recovery.
2. [Configuration inventory](Production-Environment-Settings): every base Compose variable, additional runtime keys, mount ownership, alternative providers and the isolation override.
3. [SharePoint setup and evidence](Production-SharePoint-Configuration): exact resource grants, dedicated client-site standing policy, staff Full Control and archive boundary.
4. [Production readiness](Production-Readiness-Checklist): release, backup/restore, professional and live-provider acceptance.

## Hosting support must be resolved first

The [Hostinger source composition](https://github.com/nirzaf/AuditSphere/blob/master/infra/hostinger-acceptance/compose.yaml) is a fixed-host synthetic Acceptance environment. It requires reviewed customer URL, TLS/proxy, project/network/port, storage and credential adaptation before reuse. Current source mounts six individual API credential directories read-only and excludes the parent and privileged provisioner key. Prepare protected directories before approved API recreation and inspect actual mounts; older running containers can retain the broad parent mount.

Current core workers support Production with external effects off. Live mail/PBC/client-sites workers are composed only in Acceptance. Azure production templates contain core groups; Azure Acceptance lists external groups but lacks their complete live enablement/credential wiring. These are engineering/release prerequisites, not reasons to relax startup guards or run real customer data as Acceptance.

## Operator boundaries

The human customer administrator completes authentication, MFA, consent and approval. CLI commands labeled WRITE are reviewed changes to exact named resources. Routine Graph apps each have one application role and a separate certificate; the isolated client-sites exception is explicitly distinguished. Application roles are local AuditSphere grants, not Microsoft directory administrator roles.

The consent callback/nonce-bound identity leg, capability freshness, exact site grants, saved resource/template revision, activation, mail transport acceptance and delivered-message evidence are independent results. Do not write VERIFIED into database rows or infer delivery from HTTP 202.

Use approved secret stores/private mounts. Never publish credentials, token responses, keys, bootstrap proofs, expanded Compose models or customer document contents in this Wiki or diagnostic artifacts. Preserve uncertain operations and reconcile original identities before retrying.

Microsoft recommends Exchange Application RBAC. The current API verifier's Mail.Send requirement needs a reviewed integration update before a complete RBAC-only setup is supported. Existing approved Application Access Policy deployments need fresh positive/negative sender verification. Adding scoped RBAC does not restrict a separate unscoped Entra Mail.Send grant.

Authoritative source instructions are [AGENTS.md](https://github.com/nirzaf/AuditSphere/blob/master/AGENTS.md), [current architecture](https://github.com/nirzaf/AuditSphere/blob/master/docs/architecture/auditsphere-architecture-current-architecture.md), approved ADRs and [current execution evidence](https://github.com/nirzaf/AuditSphere/blob/master/docs/execution/status.json). This Wiki describes procedures; it supplies no customer permission or production/professional acceptance.
