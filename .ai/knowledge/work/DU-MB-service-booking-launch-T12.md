---
id: DU-MB-service-booking-launch-T12
title: DU-MB-service-booking-launch-T12 — Select and upload service images safely
feature: DU-MB-service-booking-launch
feature_revision: 6
epic: DU-EP-hcmc-marketplace-services-launch
stories:
- US-01
criteria:
- AC-08
blocked_by: []
state: blocked
tracker:
  previous_state: blocked
  boardId: ari:cloud:trello::board/workspace/6a9eaa645b24ef116876592e/6aa038f34500933e295dd630
  listId: ari:cloud:trello::list/workspace/6a9eaa645b24ef116876592e/6aa038ff4500933e295de6b9
status: CONFIRMED
adopted_from:
  path: .scratch/trello/DU-MB-service-booking-launch-T12
  sha256: 17120d517f5d1d15d197a32a96f9b31b5bc931ac4899c462caff82d4736d5489
  body_sha256: 72f9be419bc9a11dd8bcf94d6b375390db918f183f2c9febd05f833e089b6f56
---

# DU-MB-service-booking-launch-T12 — Select and upload service images safely

**Publication:** Unpublished blocked discussion draft. **Execution:** Not started.

| Field | Value |
| --- | --- |
| Owner | `decoup-mb` · mobile |
| Epic | `DU-EP-hcmc-marketplace-services-launch` |
| Feature | `DU-MB-service-booking-launch` revision 6 (approved) |
| Stories | `US-01` |
| Acceptance criteria | `AC-08` |
| Canonical source | `../decoup-specs/specs/mobile/DU-MB-service-booking-launch.md` |
| Shareable source URL | Unavailable until approved revision 6 is committed to a collaborator-readable source |
| External key | None verified |
| Intended Trello destination | 🚀 Agile Sprint Board → ⚙️ In Progress; publication requires specific approval |

## Outcome

Reuse approved picker/camera flow for Request, Offering and idea photos, stripping location metadata and reconciling interrupted uploads.

## Acceptance checklist

- [ ] `AC-08` (`US-01`): Image selection/capture requests only necessary permissions, strips location metadata, and supports interrupted upload retry.

## Blockers

- DU-SH-service-booking-contract revision 3 remains draft.
- DU-MB-marketplace-launch-T12; backend secured media contract and media-rights policy.

## Expected evidence

- Permission denial, before/after validation, EXIF removal, progress, retry, no video/microphone.
- Focused contract/interaction checks, `npm run check`, and actual Android/iOS device evidence for affected native behavior.
