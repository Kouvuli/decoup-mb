---
id: DU-MB-marketplace-launch-T11
title: DU-MB-marketplace-launch-T11 — Handle client contract versions and upgrades
feature: DU-MB-marketplace-launch
feature_revision: 6
epic: DU-EP-hcmc-marketplace-services-launch
stories:
- US-04
criteria:
- AC-05
blocked_by: []
state: blocked
tracker:
  previous_state: blocked
  boardId: ari:cloud:trello::board/workspace/6a9eaa645b24ef116876592e/6aa038f34500933e295dd630
  listId: ari:cloud:trello::list/workspace/6a9eaa645b24ef116876592e/6aa038ff4500933e295de6b9
status: CONFIRMED
adopted_from:
  path: .scratch/trello/DU-MB-marketplace-launch-T11
  sha256: 9b0a8638516c07b8efca7e672bdd295aefae1a2418b6876b9f6d17220bc2a551
  body_sha256: 27803cecc66af46570ce2f129f199d693540317cdd9789df360b58cb0b960bd2
---

# DU-MB-marketplace-launch-T11 — Handle client contract versions and upgrades

**Publication:** Unpublished blocked discussion draft. **Execution:** Not started.

| Field | Value |
| --- | --- |
| Owner | `decoup-mb` · mobile |
| Epic | `DU-EP-hcmc-marketplace-services-launch` |
| Feature | `DU-MB-marketplace-launch` revision 6 (approved) |
| Stories | `US-04` |
| Acceptance criteria | `AC-05` |
| Canonical source | `../decoup-specs/specs/mobile/DU-MB-marketplace-launch.md` |
| Shareable source URL | Unavailable until approved revision 6 is committed to a collaborator-readable source |
| External key | None verified |
| Intended Trello destination | 🚀 Agile Sprint Board → ⚙️ In Progress; publication requires specific approval |

## Outcome

Accept additive contract fields for the latest two major app versions and show only approved security/incompatibility upgrade gates.

## Acceptance checklist

- [ ] `AC-05` (`US-04`): Android 10+/iOS 16+ clients support additive contracts for the latest two app major versions and show explicit upgrade handling.

## Blockers

- Backend supported-client/version contract.
- Resolve iOS 16+ wording against Expo SDK 57 minimum iOS 16.4 before platform acceptance.

## Expected evidence

- Old/new additive payloads, unsupported version, upgrade path, Android 10+ and agreed iOS floor.
- Focused contract/interaction checks, `npm run check`, and actual Android/iOS device evidence for affected native behavior.
