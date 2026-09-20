# Production SharePoint and Microsoft Graph Configuration

This page is for the SharePoint administrator, records/compliance owner, and deployment owner. The site names below are examples of the approved topology; replace them with the production sites that were actually reviewed. Do not paste access tokens, secrets, or private links into the Wiki.

## 1. Approved repository topology

Use separate security and retention boundaries rather than one broad site for every client and lifecycle state.

| Repository boundary | Production site placeholder | Libraries or roots | Purpose |
| --- | --- | --- | --- |
| Working | `<ProductionWorkingSiteUrl>` | `EngagementDocuments` and approved work folders | Routine engagement documents and synchronization |
| Restricted | `<ProductionRestrictedSiteUrl>` | `ComplianceCases` | KYC and compliance material with tighter membership |
| Records | `<ProductionRecordsSiteUrl>` | `ApprovedSnapshots`, `IssuedPackages`, `CompletedAuditFiles` | Approved snapshots, issued packages, and completed records |

The site is a repository and security container. It is not the same thing as an Entra tenant, an application registration, an application installation, or an engagement. Keep those identifiers distinct.

## 2. Provision the sites and libraries

1. Create or select the production sites using the approved information architecture.
2. Create the required document libraries and configure versioning, sharing, and external-access settings according to the approved policy.
3. Record the stable production identifiers in the AuditSphere `RepositoryBinding` record:

   - Entra tenant ID;
   - SharePoint site ID;
   - drive/library ID;
   - root item ID where a root is used;
   - repository purpose and sensitivity;
   - allowed operations and approved application identity;
   - approval, owner, and configuration version.

4. Resolve provider operations from the stored binding. Never accept an arbitrary Graph URL, site ID, drive ID, or item ID from a browser request.
5. Keep client and engagement access in approved groups at the client/service/engagement boundary, with inheritance where appropriate. Do not put all staff in broad site members, and do not give clients direct SharePoint membership by default when the AuditSphere portal is the intended access path.

## 3. Add controlled metadata

Use controlled columns or provider metadata for the fields required by the approved contract:

`ClientID`, `EngagementID`, `ServiceType`, `Period`, `DocumentID`, `DocumentClass`, `SourceType`, `Confidentiality`, `TemplateVersion`, and `ArchivePackageID`.

The provider adapter must preserve the exact bytes received. Capture a SHA-256 digest at receipt and verify it after storage and retrieval. Record provider version identifiers such as `eTag` or `cTag` as provider metadata, but do not treat them as SHA-256, approval, or business revision identifiers.

## 4. Register the worker and grant selected access

1. Register a production document worker app separately from the web-login app.
2. Add Microsoft Graph **application** permission `Sites.Selected` and obtain administrator consent.
3. For every approved working or records site, use the controlled provisioning/admin path to grant only the required site role to the correct application. Record the app ID, site ID, role (`read` or `write` as tested), approver, and date.
4. Verify the effective permission using a positive and negative test. A successful admin consent screen is not proof that the app can access the intended site.
5. Do not give a routine worker `Sites.Read.All`, `Sites.ReadWrite.All`, or `Sites.FullControl.All` to avoid fixing a missing site grant by widening tenant access.

Read the [Microsoft Graph permissions reference](https://learn.microsoft.com/en-us/graph/permissions-reference) before approving a permission change.

## 5. Records and Purview acceptance

Records handling is a separate capability from routine upload and synchronization.

1. Publish or assign the approved Purview retention policy and label configuration to the exact production site/library boundary.
2. Apply a label through the restricted records-worker or manual records-admin route approved for the environment.
3. Verify the item in SharePoint Compliance details and by reading the Graph retention-label resource for the exact drive item. The readback should include the label name and protection state relevant to the approved policy.
4. Record the item ID, label name, applied time, lock or record state, policy version, operator, and evidence timestamp without exposing tokens.

Microsoft documents that some label operations, especially classifying content as a record, require elevated permissions. Keep that operation on the restricted records-admin path and validate the least-privileged permission set against the current tenant policy. Do not give those permissions to the routine document worker.

References:

- [Set a retention label on a drive item](https://learn.microsoft.com/en-us/graph/api/driveitem-setretentionlabel?view=graph-rest-1.0)
- [Get a retention label from a drive item](https://learn.microsoft.com/en-us/graph/api/driveitem-getretentionlabel?view=graph-rest-1.0)
- [itemRetentionLabel resource](https://learn.microsoft.com/en-us/graph/api/resources/itemretentionlabel?view=graph-rest-1.0)

Policy publication or a successful HTTP response is not proof that a specific item is protected. Require positive external readback.

## 6. Provider capability matrix

Test the exact production identity and bindings before activation:

| Capability | Positive evidence | Negative or boundary evidence |
| --- | --- | --- |
| Metadata | Controlled fields are written and read back | Unapproved field or repository is rejected |
| Upload | Upload session completes and item ID is recorded | Timeout/retry does not create a duplicate |
| Exact content | Downloaded bytes match the recorded SHA-256 | Wrong digest or wrong version fails closed |
| Versions | Approved version can be retrieved by stable version ID | Guessing an item or version ID is rejected |
| Reconciliation | Delta/reconciliation finds the same artifact after uncertainty | Repeated reconciliation does not duplicate work |
| Retention | Label and protection state read back from SharePoint/Purview | Policy submission without item readback is not accepted |
| Throttling | Retry/backoff and uncertain-result handling are observed | Permanent deny and exhausted retry are visible and safe |

Keep the current adapter fail-closed until approved live credentials and evidence exist. A local simulation or a mocked provider result must not be recorded as production success.

## 7. Security isolation tests

Retain results for the real selected grants:

- client A can access A; client A cannot access B;
- engagement A can access its approved working root; unrelated engagement access is denied;
- restricted compliance content is unavailable to the routine working identity;
- records content is available only to the approved records identity and authorized staff;
- wrong tenant, unrelated site, guessed IDs, disabled identity, and stale session all fail closed;
- removing a site grant removes effective access;
- direct SharePoint URLs are used only for a user's authenticated browser and never expose Graph tokens.

## 8. Runtime and recovery controls

Keep production effects disabled until the provider, identity, Purview, and operations gates are approved:

```text
ExternalEffects__Enabled=false
ExternalEffects__DeploymentEpoch=<positive-deployment-epoch>
Application__AllowSimulationAdapters=false
```

Use the deployment epoch/fence and recovery quarantine. A restored database's active flag is not permission to resume external effects; require a fresh deployment fence and reconciliation after restore. Revoke selected grants or disable the worker if an external dependency or binding is uncertain.

## 9. Go-live evidence

- [ ] Approved site topology and library names are recorded.
- [ ] Stable tenant/site/drive/root IDs are stored in repository bindings.
- [ ] Selected application grants list the exact app ID, site ID, role, approver, and date.
- [ ] Versioning, sharing, groups, and external-access settings were reviewed.
- [ ] Controlled metadata and SHA-256 readback were verified.
- [ ] Positive and negative client, engagement, tenant, and revocation tests passed.
- [ ] Purview policy/label assignment and item-level protection readback are attached.
- [ ] Timeout, retry, reconciliation, throttling, and restore-fence evidence is attached.
- [ ] Production activation has a named owner, deployment epoch, release ID, and independent review.

Documentation alone is not evidence. Attach observed Graph/SharePoint/Purview results and timestamps without including secrets or tokens.
