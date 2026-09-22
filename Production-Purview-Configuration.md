# Production Microsoft Purview Configuration

Purview is an external compliance control plane. AuditSphere can record a profile, request a records action, and retain append-only observations, but it cannot infer retention enforcement from a folder name, local status, label ID, or HTTP `202` response.

## What AuditSphere expects

The application expects an owner-approved records profile and explicit evidence for the exact item and configuration revision:

- profile identity, version, scope, owner, and approval;
- approved records repository/binding separate from the ordinary working repository;
- retention label/policy reference where applicable;
- item ID and stable repository identity;
- observed label name, record/protection state, timestamp, operator, and evidence reference;
- action state that distinguishes requested, provider-accepted, observed, failed, and blocked;
- no fabricated `PROTECTION_VERIFIED` state when only a local profile is saved.

The local implementation is in [`RecordsArchiveService.cs`](https://github.com/nirzaf/AuditSphere/blob/codex/m365-simple-onboarding/src/AuditSphereOps.Application/Records/RecordsArchiveService.cs) and [`RecordsArchive.razor`](https://github.com/nirzaf/AuditSphere/blob/codex/m365-simple-onboarding/src/AuditSphereOps.Web/Components/Pages/RecordsArchive.razor). The application audit ledger remains necessary because Purview does not automatically record every custom application decision.

## What the compliance owner must configure externally

1. Confirm licensing, roles, records-management ownership, and the approved production scope.
2. Create or approve the retention label and retention policy for the exact SharePoint site/library boundary.
3. Configure record classification, retention duration, event-based retention, disposition review, locked-record behavior, and legal-hold behavior according to the approved methodology. AuditSphere must not invent these values.
4. Publish or assign the policy to the approved records repository. Do not apply a production policy to the ordinary working root unless the approved design explicitly requires it.
5. Provide the approved profile reference and an administrator-operated path for any action requiring elevated Purview/Graph permissions.
6. Use synthetic, non-client content for validation and record exact tenant, site, drive, item, policy, label, and revision evidence in the restricted evidence store.

## Required observation

For a synthetic records item:

1. Record the original item identity and SHA-256/content evidence through the approved records path.
2. Apply the approved label using the approved records identity or manual administrator route.
3. Read the item back in SharePoint/Purview compliance details and, where the approved API supports it, read the drive-item retention-label resource.
4. Verify the expected label and actual protection/record state, not merely the request response.
5. Test that a prohibited delete, rename, or disposition operation is blocked or routed through the approved review path.
6. Record timestamps, policy/label version, operator, result, and evidence reference without tokens or full claims.

References:

- [Set a retention label on a drive item](https://learn.microsoft.com/en-us/graph/api/driveitem-setretentionlabel?view=graph-rest-1.0)
- [Get a retention label from a drive item](https://learn.microsoft.com/en-us/graph/api/driveitem-getretentionlabel?view=graph-rest-1.0)
- [itemRetentionLabel resource](https://learn.microsoft.com/en-us/graph/api/resources/itemretentionlabel?view=graph-rest-1.0)

## States and gates

| Observed state | Meaning | Production consequence |
| --- | --- | --- |
| `NOT_CONFIGURED` | No approved profile is bound | Records-dependent release remains blocked |
| `BOUND` / configured | Local profile and repository reference saved | Not protection evidence |
| `ACTION_REQUESTED` | AuditSphere recorded the requested operation | No claim that Purview accepted or enforced it |
| `OBSERVED` | Required item behavior was read back | Evidence is limited to the exact item/revision |
| `PROTECTION_VERIFIED` | Only after the approved positive behavior and review evidence | May satisfy the specific downstream gate |
| `BLOCKED` / failed | Permission, policy, or readback problem | Keep external effects and dependent release blocked |

An item-level observation for one tenant/repository/revision cannot be reused for another deployment or policy version. A local simulation never satisfies this gate.

## Go-live checklist

- [ ] Compliance owner and records custodian are named.
- [ ] Approved label/policy/profile and licensing are recorded.
- [ ] Records repository is separate from ordinary working storage where required.
- [ ] Exact synthetic item label/protection readback is attached.
- [ ] Disposition/legal-hold safeguards were tested.
- [ ] Failed/denied behavior remains visible and fail-closed.
- [ ] AuditSphere records profile binding separately from observed Purview protection.
- [ ] Independent review and release/records gates are satisfied.
