---
id: DU-MB-marketplace-launch-T09
title: DU-MB-marketplace-launch-T09 — Show eligible marketplace Reviews and Seller response
feature: DU-MB-marketplace-launch
feature_revision: 6
epic: DU-EP-hcmc-marketplace-services-launch
stories:
- US-03
criteria:
- AC-03
blocked_by:
- DU-MB-marketplace-launch-T07
state: blocked
tracker:
  previous_state: blocked
  boardId: ari:cloud:trello::board/workspace/6a9eaa645b24ef116876592e/6aa038f34500933e295dd630
  listId: ari:cloud:trello::list/workspace/6a9eaa645b24ef116876592e/6aa038ff4500933e295de6b9
status: CONFIRMED
adopted_from:
  path: .scratch/trello/DU-MB-marketplace-launch-T09
  sha256: 16fe35fbc7df9fd9d428387dd0536569f932dcd0b1fe3503d09ac9ead9a961a6
  body_sha256: c4e65ed9bb96571553ebad404c0044ad7861ce4067c188db7800c8f223ee8c91
---

# DU-MB-marketplace-launch-T09 — Show eligible marketplace Reviews and Seller response

**Publication:** Unpublished blocked discussion draft. **Execution:** Not started.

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

Expose Review eligibility and Seller response/moderation state while keeping service reputation separate.

## Acceptance checklist

- [ ] `AC-03` (`US-03`): Seller actions require the activated capability and expose authorized fulfillment, dispute evidence, and Review-response states.

## Blockers

- DU-MB-marketplace-launch-T07.
- Mobile AC-03 mentions Seller response but lacks an explicit Buyer Review submission criterion; revise/approve scope before that implementation.

## Expected evidence

- Eligible/ineligible item, response authorization, removal/rating state, separate service reputation.
- Focused contract/interaction checks, `npm run check`, and actual Android/iOS device evidence for affected native behavior.
