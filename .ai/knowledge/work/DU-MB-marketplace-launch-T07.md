---
id: DU-MB-marketplace-launch-T07
title: DU-MB-marketplace-launch-T07 — Track payment and fulfillment state
feature: DU-MB-marketplace-launch
feature_revision: 6
epic: DU-EP-hcmc-marketplace-services-launch
stories:
- US-03
criteria:
- AC-03
blocked_by:
- DU-MB-marketplace-launch-T06
- DU-MB-marketplace-launch-T04
state: blocked
tracker:
  previous_state: draft
  boardId: ari:cloud:trello::board/workspace/6a9eaa645b24ef116876592e/6aa038f34500933e295dd630
  listId: ari:cloud:trello::list/workspace/6a9eaa645b24ef116876592e/6aa038ff4500933e295de6b9
status: CONFIRMED
adopted_from:
  path: .scratch/trello/DU-MB-marketplace-launch-T07
  sha256: 7389e7eec730615a3d094aa1e813432b8f989cd37faf96d4750e6c8a8b054311
  body_sha256: 405b80f9eb6cbadbec135aea48b011f4b8ad801a689e17713136591045ae22b8
---

# DU-MB-marketplace-launch-T07 — Track payment and fulfillment state

**Publication:** Unpublished review draft. **Execution:** Not started.

| Field | Value |
| --- | --- |
| Owner | `decoup-mb` · mobile |
| Epic | `DU-EP-hcmc-marketplace-services-launch` |
| Feature | `DU-MB-marketplace-launch` revision 6 (approved) |
| Stories | `US-03` |
| Acceptance criteria | `AC-03` |
| Canonical source | `../decoup-specs/specs/mobile/DU-MB-marketplace-launch.md` |
| Shareable source URL | Unavailable until approved revision 6 is committed to a collaborator-readable source |
| External key | None verified |
| Intended Trello destination | 🚀 Agile Sprint Board → ⚙️ In Progress; publication requires specific approval |

## Outcome

Show authoritative Order payment, shipping/pickup, completion and cancellation eligibility to Buyer and Seller.

## Acceptance checklist

- [ ] `AC-03` (`US-03`): Seller actions require the activated capability and expose authorized fulfillment, dispute evidence, and Review-response states.

## Blockers

- `DU-MB-marketplace-launch-T06` and `DU-MB-marketplace-launch-T04`.
- Backend Order/Payment/Shipment projections and regional policy.

## Expected evidence

- Pending/failed/expired payment, COD, handover boundary, stale state, authorized Seller action.
- Focused contract/interaction checks, `npm run check`, and actual Android/iOS device evidence for affected native behavior.
