---
id: DU-MB-marketplace-launch-T03
title: DU-MB-marketplace-launch-T03 — Find a Listing through room ideas and shared search
feature: DU-MB-marketplace-launch
feature_revision: 6
epic: DU-EP-hcmc-marketplace-services-launch
stories:
- US-06
criteria:
- AC-13
- AC-14
- AC-15
blocked_by:
- DU-MB-marketplace-launch-T02
- DU-MB-service-booking-launch-T09
state: blocked
tracker:
  previous_state: blocked
  boardId: ari:cloud:trello::board/workspace/6a9eaa645b24ef116876592e/6aa038f34500933e295dd630
  listId: ari:cloud:trello::list/workspace/6a9eaa645b24ef116876592e/6aa038ff4500933e295de6b9
status: CONFIRMED
adopted_from:
  path: .scratch/trello/DU-MB-marketplace-launch-T03
  sha256: 2ff84a76ee6a6ee2f19bf64acfe889c3a3eb6ab6b13402ca681f09c8868467bd
  body_sha256: 6a0d7d68ff62fd3476af78928d9f99abc7632bb61764822e5d9d8d16a79afe86
---

# DU-MB-marketplace-launch-T03 — Find a Listing through room ideas and shared search

**Publication:** Unpublished blocked discussion draft. **Execution:** Not started.

| Field | Value |
| --- | --- |
| Owner | `decoup-mb` · mobile |
| Epic | `DU-EP-hcmc-marketplace-services-launch` |
| Feature | `DU-MB-marketplace-launch` revision 6 (approved) |
| Stories | `US-06` |
| Acceptance criteria | `AC-13`, `AC-14`, `AC-15` |
| Canonical source | `../decoup-specs/specs/mobile/DU-MB-marketplace-launch.md` |
| Shareable source URL | Unavailable until approved revision 6 is committed to a collaborator-readable source |
| External key | None verified |
| Intended Trello destination | 🚀 Agile Sprint Board → ⚙️ In Progress; publication requires specific approval |

## Outcome

Move from a photo-led room idea through an accessible native products sheet to a separately attributed Seller Listing, then restore the exact comparison and sheet state on return.

## Acceptance checklist

- [ ] `AC-13` (`US-06`): Buyer/Customer sees Home, Explore, Shop, Services, Account; Home and Explore use the same idea source in different layouts, while Search is a shared query action in every workspace.
- [ ] `AC-14` (`US-06`): An idea's linked Listing opens with its Seller attribution and current marketplace state, and Back restores the originating workspace, idea index, comparison position, and product-sheet place.
- [ ] `AC-15` (`US-06`): A photo-led idea opens an accessible native products sheet for zero or more separately attributed Seller Listings, typically one to three, without confusing the Provider or Offering with a Seller.

## Blockers

- DU-SH-service-booking-contract revision 3 is draft; backend room-idea/search owner work is not approved.
- DU-MB-service-booking-launch-T09 and DU-MB-marketplace-launch-T02.

## Expected evidence

- Direction-locked comparison, empty and one-to-three Listing sheets, stale/unavailable states, attribution, gesture conflict handling, and exact Back restoration.
- Focused contract/interaction checks, `npm run check`, and actual Android/iOS device evidence for affected native behavior.
