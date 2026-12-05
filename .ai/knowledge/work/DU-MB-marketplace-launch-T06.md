---
id: DU-MB-marketplace-launch-T06
title: DU-MB-marketplace-launch-T06 — Place a one-Seller Order
feature: DU-MB-marketplace-launch
feature_revision: 6
epic: DU-EP-hcmc-marketplace-services-launch
stories:
- US-02
criteria:
- AC-02
blocked_by:
- DU-MB-marketplace-launch-T02
- DU-MB-account-capabilities-T04
state: blocked
tracker:
  previous_state: draft
  boardId: ari:cloud:trello::board/workspace/6a9eaa645b24ef116876592e/6aa038f34500933e295dd630
  listId: ari:cloud:trello::list/workspace/6a9eaa645b24ef116876592e/6aa038ff4500933e295de6b9
status: CONFIRMED
adopted_from:
  path: .scratch/trello/DU-MB-marketplace-launch-T06
  sha256: 1369aded43c482687dc1e040c104acd06cb6ea42211ccdcfdb22634ba99a8bc1
  body_sha256: 8ecf104de009675c018cb3fbf7e8baf6f217fe480255008550628fcdd8c4207d
---

# DU-MB-marketplace-launch-T06 — Place a one-Seller Order

**Publication:** Unpublished review draft. **Execution:** Not started.

| Field | Value |
| --- | --- |
| Owner | `decoup-mb` · mobile |
| Epic | `DU-EP-hcmc-marketplace-services-launch` |
| Feature | `DU-MB-marketplace-launch` revision 6 (approved) |
| Stories | `US-02` |
| Acceptance criteria | `AC-02` |
| Canonical source | `../decoup-specs/specs/mobile/DU-MB-marketplace-launch.md` |
| Shareable source URL | Unavailable until approved revision 6 is committed to a collaborator-readable source |
| External key | None verified |
| Intended Trello destination | 🚀 Agile Sprint Board → ⚙️ In Progress; publication requires specific approval |

## Outcome

Use current Seller, inventory, VND total and eligible payment/fulfillment choices; reconcile placement retries without duplicate Orders.

## Acceptance checklist

- [ ] `AC-02` (`US-02`): `Mua ngay` and `Trả giá` appear only when Order and Price Offer actions are independently eligible; authentication, stale, cross-Seller, and unavailable commitments are revalidated without duplicate creation.

## Blockers

- `DU-MB-marketplace-launch-T02` and `DU-MB-account-capabilities-T04`.
- Backend Order placement/atomic inventory and regional payment/COD contracts.

## Expected evidence

- Mixed Seller rejection, inventory loss, price change, unavailable method, retry/timeout, no duplicate Order.
- Focused contract/interaction checks, `npm run check`, and actual Android/iOS device evidence for affected native behavior.
