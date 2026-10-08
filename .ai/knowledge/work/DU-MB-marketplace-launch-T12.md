---
id: DU-MB-marketplace-launch-T12
title: DU-MB-marketplace-launch-T12 — Select and upload marketplace images safely
feature: DU-MB-marketplace-launch
feature_revision: 6
epic: DU-EP-hcmc-marketplace-services-launch
stories:
- US-03
criteria:
- AC-07
blocked_by: []
state: blocked
tracker:
  previous_state: draft
  boardId: ari:cloud:trello::board/workspace/6a9eaa645b24ef116876592e/6aa038f34500933e295dd630
  listId: ari:cloud:trello::list/workspace/6a9eaa645b24ef116876592e/6aa038ff4500933e295de6b9
status: CONFIRMED
adopted_from:
  path: .scratch/trello/DU-MB-marketplace-launch-T12
  sha256: 7259c2c711419ca9be45b0d70d8610bdd05e3651758e18ef9988d67e3ab0a9d5
  body_sha256: f2f0eefa0fb848b4877227b20335dcf86307f5066ddd138f1055ab81fde1658c
---

# DU-MB-marketplace-launch-T12 — Select and upload marketplace images safely

**Publication:** Unpublished review draft. **Execution:** Not started.

| Field | Value |
| --- | --- |
| Owner | `decoup-mb` · mobile |
| Epic | `DU-EP-hcmc-marketplace-services-launch` |
| Feature | `DU-MB-marketplace-launch` revision 6 (approved) |
| Stories | `US-03` |
| Acceptance criteria | `AC-07` |
| Canonical source | `../decoup-specs/specs/mobile/DU-MB-marketplace-launch.md` |
| Shareable source URL | Unavailable until approved revision 6 is committed to a collaborator-readable source |
| External key | None verified |
| Intended Trello destination | 🚀 Agile Sprint Board → ⚙️ In Progress; publication requires specific approval |

## Outcome

Use system selection/camera on demand, remove location metadata and reconcile interrupted Listing/evidence uploads.

## Acceptance checklist

- [ ] `AC-07` (`US-03`): Image selection/capture requests only necessary permissions, strips location metadata, and supports interrupted upload retry.

## Blockers

- Approved media-rights/privacy text; backend secured media/upload contract.
- Scoped review of native picker/camera dependency and permissions.

## Expected evidence

- Picker/camera denial, EXIF removal, progress, retry after interruption, no microphone permission.
- Focused contract/interaction checks, `npm run check`, and actual Android/iOS device evidence for affected native behavior.
