# Production Configuration Guide

AuditSphereOps uses Microsoft Entra ID for staff identity, local database grants for application authorization, SharePoint Online/Graph for approved document storage, and an independently configured Purview profile for records controls.

This Wiki is the primary source for deployment guidance. Update it when the implementation, approved topology, or operational procedure changes; do not rely on a copied Google Doc as the current runbook.

This guide is a deployment runbook. It must be read with the repository contract in [docs/SPECIFICATION.md](https://github.com/nirzaf/AuditSphere/blob/master/docs/SPECIFICATION.md) and the current execution ledger in [docs/execution/pending-tasks.md](https://github.com/nirzaf/AuditSphere/blob/codex/m365-simple-onboarding/docs/execution/pending-tasks.md).

## Current implementation boundary

The current code implements the local control plane:

- protected, resumable setup drafts and hashed bootstrap proofs;
- Microsoft-only OIDC validation when an `Identity` profile is configured;
- exact tenant/object identity binding and local role/scope grants;
- selected SharePoint binding records and immutable folder-template records;
- accepted-client workspace intent and truthful waiting/blocked states;
- records profiles, requested actions, and append-only observation evidence;
- durable outbox/worker fencing, release-safety validation, and health probes.

The current web composition intentionally refuses startup with `ExternalEffects:Enabled=true` until an approved live provider composition is supplied. The local Development/Test harness is not production acceptance. Live Graph directory discovery, SharePoint effects, Purview protection readback, signing, recovery, and independent review remain separate gates.

## Deployment order

1. Prepare PostgreSQL, the deployment-owned firm/installation identifiers, HTTPS hostname, secret references, and the worker deployment epoch.
2. Register the Microsoft Entra web application and configure exact OIDC settings. See [Production Entra ID Configuration](Production-Entra-ID-Configuration).
3. Keep the web and worker processes separated. Give document/records workers only approved selected-resource permissions. See [Production SharePoint Configuration](Production-SharePoint-Configuration).
4. Start with `ExternalEffects__Enabled=false`; run database migrations and local health checks.
5. Use `/setup/microsoft365` for the one-time owner bootstrap. This route records a local draft; it does not grant Entra, Graph, SharePoint, or Purview permissions.
6. The authorized Microsoft administrator performs consent and selected-resource grants outside the application. Record the exact tenant, app, site/library/root, role, owner, and date in the deployment evidence store.
7. Configure and observe Purview protection separately. See [Production Purview Configuration](Production-Purview-Configuration).
8. Run positive and negative provider tests with the exact runtime identity and resource bindings. Do not convert a successful consent screen or local simulation into a production pass.
9. Run the [Production Readiness Checklist](Production-Readiness-Checklist), obtain independent approvals, and only then activate the approved provider composition.

## One-time tenant administrator onboarding

The protected routes are implemented in [`Microsoft365Setup.razor`](https://github.com/nirzaf/AuditSphere/blob/codex/m365-simple-onboarding/src/AuditSphereOps.Web/Components/Pages/Microsoft365Setup.razor), [`Microsoft365OnboardingService.cs`](https://github.com/nirzaf/AuditSphere/blob/codex/m365-simple-onboarding/src/AuditSphereOps.Application/Microsoft365/Microsoft365OnboardingService.cs), and [`Microsoft365ConfigurationService.cs`](https://github.com/nirzaf/AuditSphere/blob/codex/m365-simple-onboarding/src/AuditSphereOps.Application/Microsoft365/Microsoft365ConfigurationService.cs).

1. The installation owner creates a short-lived out-of-band bootstrap proof and stores only its hash in `Setup:BootstrapProofHash`.
2. The owner gives the proof to the nominated administrator through an approved secure channel. Do not place it in the Wiki, an issue, a URL, or browser storage.
3. The administrator signs in with the configured Microsoft identity and opens `/setup/microsoft365`.
4. The administrator submits the proof. The server binds the one-time session to the deployment and exact configured `(tid, oid)` identity; replay, expiry, and concurrent claims fail closed.
5. The administrator completes the local draft: tenant metadata, selected SharePoint binding metadata, access profile, optional mail/records state, and versioned local folder templates.
6. The wizard saves non-secret state with an optimistic revision. It does not perform Graph calls, create folders, or imply that Purview is protected.
7. A separate authorized administrator applies local role grants through `RoleAdministrationService`; the initial bootstrap does not grant Microsoft tenant administration.

## Microsoft 365 integration

### Entra/OIDC

Use a production-only confidential web registration, exact HTTPS callback, approved tenant authority, and a secret/certificate reference from the deployment secret store. The web process validates the configured tenant, issuer, audience, state/nonce/code flow, and immutable `tid` + `oid` claims. It does not use email or display name as an identity key.

The web registration is for sign-in. Keep app-only document, records, and mail identities separate. A Microsoft administrator or consent callback is not evidence of an AuditSphere business role.

### SharePoint/Graph

Select a reviewed site, document library/drive, and root folder. Persist stable tenant/site/drive/root IDs and purpose, not an arbitrary browser URL. The ordinary worker must use the approved selected-resource binding; do not add tenant-wide Graph permissions to make a missing grant work.

The current setup page records a binding draft only. Provider actions, direct staff ACLs, client workspace creation, uncertain-result reconciliation, and live negative tests require the approved provider composition and external acceptance.

### Purview records

Purview retention labels, policies, record locking, disposition, and protection behavior are tenant-side controls. The application can store an approved profile and append observations, but a local `LOCKED`/archive state, label ID, folder name, or successful request is not proof of Purview enforcement. Follow the [Production Purview Configuration](Production-Purview-Configuration) page.

## Security and authorization model

Authentication and authorization are separate:

- Entra authentication establishes the tenant/object identity.
- `RoleAdministrationService` creates or revokes local application grants; it never creates Entra directory roles.
- Every command/query checks the actor's firm, client, and engagement scope before resolving business data or requesting provider bytes.
- Supported role codes currently include `Administrator`, `Partner`, `Manager`, `Staff`, `RelationshipManager`, `FinanceManager`, `FinanceReviewer`, and `ClientUser`.
- Grants use an explicit `FIRM_WIDE`, `CLIENT`, or `ENGAGEMENT` scope with matching identifiers. An empty scope never means firm-wide.
- Grant changes increment session state, retain evidence, prevent self-elevation, and protect the last firm administrator.
- A client/engagement grant does not grant sibling clients, sibling engagements, shared permanent records, or direct SharePoint rights automatically.

The implementation is in [`RoleAdministrationService.cs`](https://github.com/nirzaf/AuditSphere/blob/codex/m365-simple-onboarding/src/AuditSphereOps.Application/Security/RoleAdministrationService.cs), [`AuthorizationDecision.cs`](https://github.com/nirzaf/AuditSphere/blob/codex/m365-simple-onboarding/src/AuditSphereOps.Application/Security/AuthorizationDecision.cs), and [`TrustedActorResolver.cs`](https://github.com/nirzaf/AuditSphere/blob/codex/m365-simple-onboarding/src/AuditSphereOps.Web/Authentication/TrustedActorResolver.cs).

## External-effects rule

`ExternalEffects:Enabled` is a deployment fence, not a UI switch. In the current web host, setting it to `true` validates a positive deployment epoch and OIDC configuration and then intentionally refuses startup because the approved live provider composition is not registered. Do not remove that guard or enable it to test a simulation.

The worker permits live effects only in the isolated `Acceptance` environment and only for the configured live-mail composition. Local simulation is restricted to explicit Test composition. Production must have `Application:AllowSimulationAdapters=false` in the web host and `AllowSimulationAdapters=false` in the worker, with no demo identity.

## Completion evidence

Keep three kinds of evidence separate:

1. Local build/test/migration/restore evidence.
2. Tenant-admin and provider observations for the exact revision and identity.
3. Professional, records, signing, recovery, and independent-review approvals.

Update the repository execution ledger only with observed facts. A Wiki update documents how to deploy; it does not clear an external gate.
