---
id: DU-MB-service-booking-launch-T11
title: DU-MB-service-booking-launch-T11 — Handle service contract versions and upgrades
feature: DU-MB-service-booking-launch
feature_revision: 6
epic: DU-EP-hcmc-marketplace-services-launch
stories:
- US-04
criteria:
- AC-06
blocked_by: []
state: blocked
tracker:
  previous_state: blocked
  boardId: ari:cloud:trello::board/workspace/6a9eaa645b24ef116876592e/6aa038f34500933e295dd630
  listId: ari:cloud:trello::list/workspace/6a9eaa645b24ef116876592e/6aa038ff4500933e295de6b9
status: CONFIRMED
adopted_from:
  path: .scratch/trello/DU-MB-service-booking-launch-T11
  sha256: df5def4774ffa1828d3b751b374fee4d36fc3fafdb88450a77d6aa2025f83832
  body_sha256: 29c7083dec157b3af63fae8d22ad7128ffe0e39156416bf89f4e7e057459dec8
---

# DU-MB-service-booking-launch-T11 — Handle service contract versions and upgrades

**Publication:** Unpublished blocked discussion draft. **Execution:** Not started.

| Field | Value |
| --- | --- |
| Owner | `decoup-mb` · mobile |
| Epic | `DU-EP-hcmc-marketplace-services-launch` |
| Feature | `DU-MB-service-booking-launch` revision 6 (approved) |
| Stories | `US-04` |
| Acceptance criteria | `AC-06` |
| Canonical source | `../decoup-specs/specs/mobile/DU-MB-service-booking-launch.md` |
| Shareable source URL | Unavailable until approved revision 6 is committed to a collaborator-readable source |
| External key | None verified |
| Intended Trello destination | 🚀 Agile Sprint Board → ⚙️ In Progress; publication requires specific approval |

## Outcome

Apply the shared supported-client window and additive service contracts, with explicit approved upgrade handling.

## Acceptance checklist

- [ ] `AC-06` (`US-04`): Android 10+/iOS 16+ clients support additive contracts for the latest two app major versions and show explicit upgrade handling.

## Blockers

- DU-SH-service-booking-contract revision 3 remains draft.
- DU-MB-marketplace-launch-T11; resolve iOS 16+ versus Expo SDK 57 minimum iOS 16.4.

## Expected evidence

- Old/new payload, incompatible version, upgrade gate, Android 10+ and agreed iOS floor.
- Focused contract/interaction checks, `npm run check`, and actual Android/iOS device evidence for affected native behavior.
