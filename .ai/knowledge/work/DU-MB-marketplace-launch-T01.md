---
id: DU-MB-marketplace-launch-T01
title: DU-MB-marketplace-launch-T01 — Build workspace shell and account-aware navigation
feature: DU-MB-marketplace-launch
feature_revision: 6
epic: DU-EP-hcmc-marketplace-services-launch
stories:
- US-04
- US-05
- US-06
criteria:
- AC-04
- AC-10
- AC-12
- AC-13
blocked_by:
- DU-MB-account-capabilities-T03
- DU-MB-account-capabilities-T04
state: blocked
tracker:
  previous_state: draft
  boardId: ari:cloud:trello::board/workspace/6a9eaa645b24ef116876592e/6aa038f34500933e295dd630
  listId: ari:cloud:trello::list/workspace/6a9eaa645b24ef116876592e/6aa038ff4500933e295de6b9
status: CONFIRMED
adopted_from:
  path: .scratch/trello/DU-MB-marketplace-launch-T01
  sha256: 45421149fb71d6532bad0e6fdc1a0fddb52527e5fc7355fafc2f6fb385c9ab70
  body_sha256: 81e2bad34f8631a83ce2c3d70c2e278ac7b65f4ece71d53531bbe7495fd84259
---

# DU-MB-marketplace-launch-T01 — Build workspace shell and account-aware navigation

**Publication:** Unpublished review draft. **Execution:** Not started.

| Field | Value |
| --- | --- |
| Owner | `decoup-mb` · mobile |
| Epic | `DU-EP-hcmc-marketplace-services-launch` |
| Feature | `DU-MB-marketplace-launch` revision 6 (approved) |
| Stories | `US-04`, `US-05`, `US-06` |
| Acceptance criteria | `AC-04`, `AC-10`, `AC-12`, `AC-13` |
| Canonical source | `../decoup-specs/specs/mobile/DU-MB-marketplace-launch.md` |
| Shareable source URL | Unavailable until approved revision 6 is committed to a collaborator-readable source |
| External key | None verified |
| Intended Trello destination | 🚀 Agile Sprint Board → ⚙️ In Progress; publication requires specific approval |

## Outcome

Provide the approved Buyer/Customer and Seller tab positions, labelled Search/Inbox headers and same-account workspace switching without treating Add as a tab.

## Acceptance checklist

- [ ] `AC-04` (`US-04`): Expo Router provides the approved workspace bars, shared header Search/Inbox, and authorized deep links for Listing, Order, and Chat, including post-login resume.
- [ ] `AC-10` (`US-05`): An activated Seller sees exactly five bottom positions: Home, Explore, Add, Shop, Account; Add opens Listing creation without becoming a selected tab, and Shop manages Listings and Orders.
- [ ] `AC-12` (`US-05`): A User with both activated profiles can switch workspaces; public discovery and shared search remain available in every workspace.
- [ ] `AC-13` (`US-06`): Buyer/Customer sees Home, Explore, Shop, Services, Account; Home and Explore use the same idea source in different layouts, while Search is a shared query action in every workspace.

## Blockers

- Separate approval for Expo Router/runtime change and review of missing expo-ui component guidance.
- `DU-MB-account-capabilities-T04` for authorized post-login destination resume.
- `DU-MB-account-capabilities-T03` for authoritative Seller/Provider capability summaries used by workspace availability and switching.

## Expected evidence

- Android/iOS tab sets, selection/Back, Add return, workspace switching, screen-reader labels.
- Focused contract/interaction checks, `npm run check`, and actual Android/iOS device evidence for affected native behavior.
