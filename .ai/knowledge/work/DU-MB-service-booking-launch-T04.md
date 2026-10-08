---
id: DU-MB-service-booking-launch-T04
title: DU-MB-service-booking-launch-T04 — Preview and accept a redacted Lead
feature: DU-MB-service-booking-launch
feature_revision: 6
epic: DU-EP-hcmc-marketplace-services-launch
stories:
- US-02
criteria:
- AC-02
blocked_by: []
state: blocked
tracker:
  previous_state: blocked
  boardId: ari:cloud:trello::board/workspace/6a9eaa645b24ef116876592e/6aa038f34500933e295dd630
  listId: ari:cloud:trello::list/workspace/6a9eaa645b24ef116876592e/6aa038ff4500933e295de6b9
status: CONFIRMED
adopted_from:
  path: .scratch/trello/DU-MB-service-booking-launch-T04
  sha256: 6c53eb642ef685ce7fdbc7d08abadb53e9a476887b9e67260d17d53e2c38f247
  body_sha256: 4de507dd4e4a10cf8a620632df73d7b8d113f8de0334c49e4d49208ba71a308a
---

# DU-MB-service-booking-launch-T04 — Preview and accept a redacted Lead

**Publication:** Unpublished blocked discussion draft. **Execution:** Not started.

| Field | Value |
| --- | --- |
| Owner | `decoup-mb` · mobile |
| Epic | `DU-EP-hcmc-marketplace-services-launch` |
| Feature | `DU-MB-service-booking-launch` revision 6 (approved) |
| Stories | `US-02` |
| Acceptance criteria | `AC-02` |
| Canonical source | `../decoup-specs/specs/mobile/DU-MB-service-booking-launch.md` |
| Shareable source URL | Unavailable until approved revision 6 is committed to a collaborator-readable source |
| External key | None verified |
| Intended Trello destination | 🚀 Agile Sprint Board → ⚙️ In Progress; publication requires specific approval |

## Outcome

Show redacted Request and allowance impact, then consume allowance once and reveal matched contact only after accepted success.

## Acceptance checklist

- [ ] `AC-02` (`US-02`): Provider preview redacts contact; duplicate-safe acceptance consumes allowance once and reveals contact only after success.

## Blockers

- DU-SH-service-booking-contract revision 3 remains draft.
- DU-MB-service-booking-launch-T01 and T03; backend acceptance/contact/allowance contracts.

## Expected evidence

- Race, duplicate, exhausted, invalid/restored allowance, unauthorized contact, timeout reconciliation.
- Focused contract/interaction checks, `npm run check`, and actual Android/iOS device evidence for affected native behavior.
