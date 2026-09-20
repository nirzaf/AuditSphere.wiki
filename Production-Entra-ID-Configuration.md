# Production Microsoft Entra ID Configuration

This page is for the Entra administrator and deployment owner. Replace angle-bracket placeholders with approved production values. Do not paste those values into the Wiki.

## Scope and target architecture

Use separate registrations and credentials for production and for each non-production environment. Keep interactive sign-in separate from app-only document and records access.

| Registration or identity | Purpose | Production boundary |
| --- | --- | --- |
| `audit-web-login` | Interactive OIDC sign-in to AuditSphere | Identity scopes only; no document-worker credentials |
| `audit-doc-worker` | Routine working-document upload, read, sync, and reconciliation | `Sites.Selected` plus explicit grants to approved working sites |
| `audit-records-worker` | Approved snapshots, issued packages, and finalization | Separate credential and selected records/source grants |
| Provisioning or records-admin identity | Site grants, exceptional configuration, and records operations | Manual or controlled admin path; never the general web API |

The names above are a recommended naming convention. The important requirement is separation of purpose and least privilege. Do not load every credential into the public web process.

## 1. Register the production web application

1. In the Microsoft Entra admin center, open **App registrations** and create a production registration for the web application.
2. Use **Accounts in this organizational directory only** unless an approved architecture requires another tenant model.
3. Record the production **Directory (tenant) ID** and **Application (client) ID** in the deployment record.
4. Under **Authentication**, add a Web redirect URI that exactly matches the deployed callback:

   `https://<production-host>/signin-oidc`

5. Do not add `http://localhost:5099/signin-oidc`, wildcard production URLs, alternate hostnames, or a trailing-slash variant unless the deployed application actually uses that exact value.
6. Configure front-channel logout only if the deployed application implements and uses it. Do not invent a logout endpoint.
7. Keep the development and staging redirect URIs in their own registrations or explicitly separated environments.

Useful Microsoft references:

- [OpenID Connect protocol on the Microsoft identity platform](https://learn.microsoft.com/en-us/entra/identity-platform/v2-protocols-oidc)
- [Redirect URI restrictions and reply URL guidance](https://learn.microsoft.com/en-us/entra/identity-platform/reply-url)
- [Register an application with the Microsoft identity platform](https://learn.microsoft.com/en-us/graph/auth-register-app-v2)

## 2. Choose and protect production credentials

Prefer a workload identity or federated credential, or a certificate issued and managed through the approved platform. A client secret is an exception that requires an expiry, rotation owner, custody record, and a tested rollover plan. The current AuditSphere configuration path accepts `Identity__ClientSecret` when the client-secret path is used; certificate or workload-identity support must be explicitly implemented and tested before treating it as available.

Store secrets and certificate material in Infisical or the approved production secret store, then inject them at runtime. The Wiki should contain references and ownership, never secret values.

At minimum, record:

- tenant ID and client ID;
- credential type, owner, expiry or rotation date;
- secret-store path or reference;
- last rotation and next rotation evidence;
- the deployment epoch and release that consumed the credential.

## 3. Production configuration names

The following are configuration names, not values:

```text
ASPNETCORE_ENVIRONMENT=Production
Identity__TenantId=<production-tenant-guid>
Identity__ClientId=<production-web-client-guid>
Identity__CallbackPath=/signin-oidc
ConnectionStrings__AuditSphere=<runtime-injected-production-connection-string>
ExternalEffects__Enabled=false
ExternalEffects__DeploymentEpoch=<positive-deployment-epoch>
Application__AllowSimulationAdapters=false
```

For worker processes, use the worker's own secret-store references and deployment fence, including the repository's `Worker__FirmId` and `Worker__DeploymentEpoch` settings where applicable. Do not copy web-login credentials into a worker or worker credentials into the web process.

Production must not start with simulation adapters or a demo actor. `ExternalEffects__Enabled=true` is appropriate only after the approved live adapters, selected grants, Purview controls, recovery posture, and evidence gates are complete.

## 4. Validate OIDC and local identity binding

The deployed application must validate the exact tenant, issuer, audience, nonce, state, and authorization-code/PKCE protections used by the implementation. Use the v2 authority for the approved tenant, for example:

`https://login.microsoftonline.com/<tenant-id>/v2.0`

AuditSphere identity binding must use the stable pair `(tid, oid)`:

- `tid` is the Entra tenant identifier;
- `oid` is the Entra object identifier for the subject;
- UPN and email are display/contact attributes, not identity keys.

The local binding and session checks must fail closed when the subject is from the wrong tenant, is unmapped, disabled, revoked, or has a stale session epoch. Protected operations must resolve the active local actor and firm/client/engagement scope before doing work.

Capture non-secret evidence for one approved test identity: tenant, object ID, issuer, audience, local binding, and authorization result. Never attach a token, cookie, secret, or full claims dump.

## 5. Keep Graph permissions separate

The web-login registration should not receive document access merely because it signs users in. Use app-only permissions on separate worker registrations:

| Worker | Permission design | Do not grant |
| --- | --- | --- |
| Working-document worker | Microsoft Graph application `Sites.Selected`, followed by site-specific grants | `Sites.Read.All`, `Sites.ReadWrite.All`, or tenant-wide access |
| Records worker | Separate app and only the approved source/records site grants | Routine access to every SharePoint site |
| Provisioning/records admin | Controlled admin operation for grants and exceptional records actions | General-purpose web access |

`Sites.Selected` is not complete by itself: an administrator must grant the application a role on each approved site. Record the application ID, site ID, role, approver, and date for every grant. See the [Microsoft Graph permissions reference](https://learn.microsoft.com/en-us/graph/permissions-reference).

## 6. Acceptance and negative tests

Before enabling live effects, run and retain evidence for:

- correct-tenant identity succeeds;
- wrong-tenant identity is rejected;
- unmapped, disabled, or revoked identity is rejected;
- stale session epoch is rejected;
- client A cannot access client B data;
- the web process cannot call app-only document operations;
- revoking a selected site grant removes effective worker access;
- rotating the credential succeeds without widening permissions;
- a restored deployment cannot reactivate external effects using stale local flags.

## 7. Go-live checklist

- [ ] Production tenant, client, callback, and environment are recorded.
- [ ] Redirect URI was tested on the real HTTPS hostname.
- [ ] Credential type, custody, expiry, rotation owner, and runtime secret reference are recorded.
- [ ] `Application__AllowSimulationAdapters=false` is verified.
- [ ] External effects remain disabled until the release gate is approved.
- [ ] Worker registrations are separate and have only selected site grants.
- [ ] OIDC, identity-binding, authorization, revocation, and stale-session evidence is attached.
- [ ] Operations and independent review have approved activation.

Documentation alone is not production proof. Attach observed results, timestamps, release identifiers, and reviewer sign-off without exposing secrets.
