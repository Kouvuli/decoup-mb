---
id: DU-MB-marketplace-launch-T05
title: DU-MB-marketplace-launch-T05 — Submit eligible Price Offers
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
  path: .scratch/trello/DU-MB-marketplace-launch-T05
  sha256: fa0b7541dc63db16d3512b1b6be1b50db376d2741dc1ba19723d9ad686728c2b
  body_sha256: 631b664b91026fbfb59993ae24d2058d0e1b6f7b0168f008fbcff5ef3d92d9bb
---

# DU-MB-marketplace-launch-T05 — Submit eligible Price Offers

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

Offer negotiation only when the Listing permits it and show authoritative accepted/rejected/expired/invalid states.

## Acceptance checklist

- [ ] `AC-02` (`US-02`): `Mua ngay` and `Trả giá` appear only when Order and Price Offer actions are independently eligible; authentication, stale, cross-Seller, and unavailable commitments are revalidated without duplicate creation.

## Blockers

- `DU-MB-marketplace-launch-T02` and `DU-MB-account-capabilities-T04`.
- Backend Price Offer eligibility, idempotency and stale-version contracts.

## Expected evidence

- Eligible/ineligible state, duplicate retry, stale price, session expiry, no auction wording.
- Focused contract/interaction checks, `npm run check`, and actual Android/iOS device evidence for affected native behavior.
