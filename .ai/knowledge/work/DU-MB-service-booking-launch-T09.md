---
id: DU-MB-service-booking-launch-T09
title: DU-MB-service-booking-launch-T09 — Explore ideas and follow attributed Offering or Listing links
feature: DU-MB-service-booking-launch
feature_revision: 6
epic: DU-EP-hcmc-marketplace-services-launch
stories:
- US-06
criteria:
- AC-15
- AC-17
- AC-18
blocked_by: []
state: blocked
tracker:
  previous_state: blocked
  boardId: ari:cloud:trello::board/workspace/6a9eaa645b24ef116876592e/6aa038f34500933e295dd630
  listId: ari:cloud:trello::list/workspace/6a9eaa645b24ef116876592e/6aa038ff4500933e295de6b9
status: CONFIRMED
adopted_from:
  path: .scratch/trello/DU-MB-service-booking-launch-T09
  sha256: 2d03130aac430af71c9b19da321108c4dea170e0d6d164c6c6fadff10ad5a855
  body_sha256: 1f451bc196fc1a9d4971365148d8a5ceedbc7266e1cd98ccba75fcb7312c3d8c
---

# DU-MB-service-booking-launch-T09 — Explore ideas and follow attributed Offering or Listing links

**Publication:** Unpublished blocked discussion draft. **Execution:** Not started.

| Field | Value |
| --- | --- |
| Owner | `decoup-mb` · mobile |
| Epic | `DU-EP-hcmc-marketplace-services-launch` |
| Feature | `DU-MB-service-booking-launch` revision 6 (approved) |
| Stories | `US-06` |
| Acceptance criteria | `AC-15`, `AC-17`, `AC-18` |
| Canonical source | `../decoup-specs/specs/mobile/DU-MB-service-booking-launch.md` |
| Shareable source URL | Unavailable until approved revision 6 is committed to a collaborator-readable source |
| External key | None verified |
| Intended Trello destination | 🚀 Agile Sprint Board → ⚙️ In Progress; publication requires specific approval |

## Outcome

Use one photo-led idea source for Home/Explore/Search; keep Provider/Offering distinct from Seller Listings, handle the products sheet states, and restore the exact comparison and sheet state on return.

## Acceptance checklist

- [ ] `AC-15` (`US-06`): Buyer/Customer sees Home, Explore, Shop, Services, Account; Home and Explore use the same idea source in different layouts, while Search is a shared query action in every workspace.
- [ ] `AC-17` (`US-06`): An idea shows the Provider and linked Offering separately from zero or more Seller Listings; opening an Offering or Listing and returning restores the workspace, idea index, comparison position, and product-sheet place.
- [ ] `AC-18` (`US-06`): The photo-led idea provides direction-locked before/after interaction, explicit accessible comparison controls, and a native products sheet for empty, typical one-to-three, unavailable, and stale Listing states.

## Blockers

- DU-SH-service-booking-contract revision 3 remains draft; backend idea/search owner work needs approval.
- DU-MB-service-booking-launch-T02 and DU-MB-marketplace-launch-T02.

## Expected evidence

- Idea attribution, direction-locked comparison, empty and one-to-three Listing sheets, stale/unavailable states, Offering versus Listing actions, search, and exact Back restoration.
- Focused contract/interaction checks, `npm run check`, and actual Android/iOS device evidence for affected native behavior.
