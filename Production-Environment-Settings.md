# Production Environment Settings

Configuration is deployment-owned. Inject values through the approved secret/configuration store or process environment; do not commit production values. ASP.NET Core maps double underscores to nested keys, so `ExternalEffects__Enabled` means `ExternalEffects:Enabled`.

## Web host (`AuditSphereOps.Web`)

The source defaults are in [`appsettings.json`](https://github.com/nirzaf/AuditSphere/blob/13f31321d9abc270703a3d6ac74a2ffe30b2efc3/src/AuditSphereOps.Web/appsettings.json). Production must override local defaults explicitly.

| Key | Development | Production requirement |
| --- | --- | --- |
| `ConnectionStrings__AuditSphere` | Loopback PostgreSQL, usually port `5433` | TLS/credential-managed PostgreSQL connection; never a committed password |
| `Application__FirmId` | Optional when `Setup__FirmId` is used | Stable deployment firm GUID |
| `Application__InstallationId` | Optional local installation ID | Stable installation GUID; required by the production Data Protection key namespace |
| `Application__PublicBaseUrl` | Local base URL or unset | Exact public HTTPS origin used for links and mail |
| `Application__TimeZone` | `UTC` | Approved display/business timezone; keep persisted timestamps UTC |
| `Application__AllowSimulationAdapters` | `true` only for supported local development | `false`; production startup validation rejects simulation adapters |
| `Identity__TenantId` | Usually unset when DevelopmentIdentity is used | Approved workforce tenant GUID |
| `Identity__ClientId` | Usually unset when DevelopmentIdentity is used | Production web OIDC client ID |
| `Identity__ClientSecret` | Never use a production value locally | Runtime-injected client secret from an approved secret store; the current web code consumes a secret value |
| `Identity__CallbackPath` | `/signin-oidc` | Exact path registered in Entra; default `/signin-oidc` |
| `DataProtection__KeyDirectory` | Framework-managed local keys | Existing absolute directory for the persistent web key ring; grant only the authorized web instances access |
| `DataProtection__CertificatePath` | Unset | Absolute path to the approved PKCS#12 certificate mount used to encrypt the key ring |
| `DataProtection__CertificatePassword` | Unset | Inject privately from the approved secret store; never commit or log the value |
| `ExternalEffects__Enabled` | `false` | Keep `false` until the approved live provider composition exists; current web code refuses startup with it enabled |
| `ExternalEffects__DeploymentEpoch` | Unset or local | Positive deployment/recovery epoch when an approved live composition supports it |
| `Telemetry__Otlp__Endpoint` | Unset is valid | Approved collector endpoint, if used; telemetry does not authorize provider effects |

Production Web startup rejects missing or invalid Data Protection settings or a certificate without a currently usable private key. Use the same protected key directory and certificate on authorized Web instances of one installation; a different tenant or installation has a separate application namespace. Verify key-ring backup, access, rotation, and restore in the deployment environment before claiming production readiness. The current implementation is in [`ProductionDataProtection.cs`](https://github.com/nirzaf/AuditSphere/blob/c2e8f327b69e158024149882339fc8d4c9abf99e/src/AuditSphereOps.Web/Authentication/ProductionDataProtection.cs).

## Protected one-time setup

The setup page reads these deployment-owned values:

```text
Setup__FirmId=<stable-firm-guid>
Setup__InstallationId=<stable-installation-id>
Setup__BootstrapProofHash=<hash-only-value>
Setup__InitialAdministratorTenantId=<approved-tenant-guid>
Setup__InitialAdministratorObjectId=<approved-object-guid>
```

`Setup__BootstrapProofHash` is not the proof. Deliver the short-lived proof out of band and never log or store the plaintext. After the one-time claim is consumed, recovery uses the controlled owner process; do not enable first-visitor ownership.

## Feature and release gates

```text
FeatureActivation__LiveAccountingRelease=false
FeatureActivation__LiveAuditRelease=false
FeatureActivation__LiveFirmLedgerPosting=false

ReleaseSafety__RequireSignatureLineage=false
ReleaseSafety__RequireProtectionAttestation=false
ReleaseSafety__RequireExternalCheckpointBeforeDelivery=true
```

These are independent gates. `LiveAuditRelease=true` requires external effects and therefore fails validation while the current live provider composition is unavailable. Signed-document lineage and external checkpoints must not be enabled by changing a flag without their approved evidence. Purview and eSignature provider integrations are outside product scope.

## Records settings

There is currently no `Records:*` appsettings section consumed by the web or worker startup code. Records profiles and actions are persisted in PostgreSQL and exposed through [`RecordsArchive.razor`](https://github.com/nirzaf/AuditSphere/blob/13f31321d9abc270703a3d6ac74a2ffe30b2efc3/src/AuditSphereOps.Web/Components/Pages/RecordsArchive.razor), [`RecordsArchiveService.cs`](https://github.com/nirzaf/AuditSphere/blob/13f31321d9abc270703a3d6ac74a2ffe30b2efc3/src/AuditSphereOps.Application/Records/RecordsArchiveService.cs), and the existing provider/evidence boundaries.

Do not invent `Records__ProfileId`, retention duration, label ID, or legal-hold settings and assume they work. Preserve exact uploaded evidence, SHA-256 identities, human decisions, and release/archive manifests. A saved local profile is not external provider acceptance.

## Worker (`AuditSphereOps.Worker`)

The source defaults are in [`src/AuditSphereOps.Worker/appsettings.json`](https://github.com/nirzaf/AuditSphere/blob/13f31321d9abc270703a3d6ac74a2ffe30b2efc3/src/AuditSphereOps.Worker/appsettings.json).

```text
ConnectionStrings__AuditSphere=<runtime-injected-worker-connection>
ExternalEffects__Enabled=false
AllowSimulationAdapters=false
Worker__FirmId=<stable-firm-guid>
Worker__DeploymentEpoch=<positive-epoch>
Worker__Group=general
Mail__Provider=GRAPH|SMTP|RESEND
```

The worker validates a non-empty firm ID, a positive deployment epoch, bounded lease settings, and an approved environment/composition. Current code permits live effects only in an isolated `Acceptance` mail composition; ordinary production worker startup is intentionally refused until an approved live composition is implemented.

### Mail provider settings

Choose exactly one provider for the isolated live-mail worker:

```text
# Graph
GraphMail__TenantId=<tenant-guid>
GraphMail__ClientId=<mail-worker-client-id>
GraphMail__SenderMailbox=<approved-mailbox>
GraphMail__CertificatePath=<approved-runtime-reference>
GraphMail__PrivateKeyPath=<approved-runtime-reference>

# SMTP
SmtpMail__Host=<smtp-host>
SmtpMail__Port=587
SmtpMail__UseSsl=true
SmtpMail__SenderAddress=<approved-sender>
SmtpMail__SenderName=AuditSphere
SmtpMail__Username=<secret-store-reference>
SmtpMail__Password=<secret-store-reference>

# Resend
ResendMail__ApiKey=<secret-store-reference>
ResendMail__SenderAddress=<approved-sender>
```

The values are owner-authorized external credentials. A `202 Accepted` mail response is provider acceptance, not recipient delivery or read evidence.

## Development versus production

Development may use `DevelopmentIdentity__Enabled=true`, a synthetic local subject/tenant, `ExternalEffects__Enabled=false`, and the loopback PostgreSQL database. Development identity is rejected outside Development/Test and cannot coexist with OIDC.

Production must use Microsoft OIDC, exact tenant/object bindings, `Application__AllowSimulationAdapters=false`, no demo actor, approved secret references, and a controlled deployment epoch. Never copy DevelopmentIdentity settings into production.
