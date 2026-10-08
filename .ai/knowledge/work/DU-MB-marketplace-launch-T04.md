---
id: DU-MB-marketplace-launch-T04
title: DU-MB-marketplace-launch-T04 — Gate Seller Shop and Listing creation by capability
feature: DU-MB-marketplace-launch
feature_revision: 6
epic: DU-EP-hcmc-marketplace-services-launch
stories:
- US-03
- US-05
criteria:
- AC-03
- AC-10
- AC-11
- AC-12
blocked_by:
- DU-MB-marketplace-launch-T01
- DU-MB-account-capabilities-T03
state: blocked
tracker:
  previous_state: draft
  boardId: ari:cloud:trello::board/workspace/6a9eaa645b24ef116876592e/6aa038f34500933e295dd630
  listId: ari:cloud:trello::list/workspace/6a9eaa645b24ef116876592e/6aa038ff4500933e295de6b9
status: CONFIRMED
adopted_from:
  path: .scratch/trello/DU-MB-marketplace-launch-T04
  sha256: 869ad31893d009e8f494adec5e3e3944d162ad8268c8ca3a87fdf1eb61dac93e
  body_sha256: 7849057b9aa5ec56a61c38814f20ab0034ef3ea4dc50009ec65f7e3f4e281d9d
---

# DU-MB-marketplace-launch-T04 — Gate Seller Shop and Listing creation by capability

**Publication:** Unpublished review draft. **Execution:** Not started.

| Field | Value |
| --- | --- |
| Owner | `decoup-mb` · mobile |
| Epic | `DU-EP-hcmc-marketplace-services-launch` |
| Feature | `DU-MB-marketplace-launch` revision 6 (approved) |
| Stories | `US-03`, `US-05` |
| Acceptance criteria | `AC-03`, `AC-10`, `AC-11`, `AC-12` |
| Canonical source | `../decoup-specs/specs/mobile/DU-MB-marketplace-launch.md` |
| Shareable source URL | Unavailable until approved revision 6 is committed to a collaborator-readable source |
| External key | None verified |
| Intended Trello destination | 🚀 Agile Sprint Board → ⚙️ In Progress; publication requires specific approval |

## Outcome

Expose Shop management and Add listing only to an activated Seller; show activation/status otherwise and recheck capability before publish.

## Acceptance checklist

- [ ] `AC-03` (`US-03`): Seller actions require the activated capability and expose authorized fulfillment, dispute evidence, and Review-response states.
- [ ] `AC-10` (`US-05`): An activated Seller sees exactly five bottom positions: Home, Explore, Add, Shop, Account; Add opens Listing creation without becoming a selected tab, and Shop manages Listings and Orders.
- [ ] `AC-11` (`US-05`): An unverified, pending, rejected, or suspended Seller Profile cannot create a Listing; Account exposes the appropriate activation or status path without requiring another User Account.
- [ ] `AC-12` (`US-05`): A User with both activated profiles can switch workspaces; public discovery and shared search remain available in every workspace.

## Blockers

- `DU-MB-marketplace-launch-T01` and `DU-MB-account-capabilities-T03`.
- Backend Listing create/manage and Seller status contracts.

## Expected evidence

- Activated/pending/rejected/suspended/revoked cases, Add/cancel return, same-account workspace.
- Focused contract/interaction checks, `npm run check`, and actual Android/iOS device evidence for affected native behavior.
