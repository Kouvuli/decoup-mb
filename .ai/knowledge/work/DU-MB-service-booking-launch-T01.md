---
id: DU-MB-service-booking-launch-T01
title: DU-MB-service-booking-launch-T01 — Gate Provider workspace and Offering creation
feature: DU-MB-service-booking-launch
feature_revision: 6
epic: DU-EP-hcmc-marketplace-services-launch
stories:
- US-05
criteria:
- AC-12
- AC-13
- AC-14
blocked_by: []
state: blocked
tracker:
  previous_state: blocked
  boardId: ari:cloud:trello::board/workspace/6a9eaa645b24ef116876592e/6aa038f34500933e295dd630
  listId: ari:cloud:trello::list/workspace/6a9eaa645b24ef116876592e/6aa038ff4500933e295de6b9
status: CONFIRMED
adopted_from:
  path: .scratch/trello/DU-MB-service-booking-launch-T01
  sha256: 8cf323b1d5c2a82bb1a21f3c41cd48be336af6a682f0c951ad39248d03d69b8e
  body_sha256: 53f3252dbbb19c644b6bc5f391cc50fbd5595a73ecee53e4a8c92979048e6bc3
---

# DU-MB-service-booking-launch-T01 — Gate Provider workspace and Offering creation

**Publication:** Unpublished blocked discussion draft. **Execution:** Not started.

| Field | Value |
| --- | --- |
| Owner | `decoup-mb` · mobile |
| Epic | `DU-EP-hcmc-marketplace-services-launch` |
| Feature | `DU-MB-service-booking-launch` revision 6 (approved) |
| Stories | `US-05` |
| Acceptance criteria | `AC-12`, `AC-13`, `AC-14` |
| Canonical source | `../decoup-specs/specs/mobile/DU-MB-service-booking-launch.md` |
| Shareable source URL | Unavailable until approved revision 6 is committed to a collaborator-readable source |
| External key | None verified |
| Intended Trello destination | 🚀 Agile Sprint Board → ⚙️ In Progress; publication requires specific approval |

## Outcome

Extend the shared shell with Provider Services and Add choices; gate Offering/idea creation by activated capability and preserve the prior tab.

## Acceptance checklist

- [ ] `AC-12` (`US-05`): An activated Service Provider sees exactly five bottom positions: Home, Explore, Add, Services, Account; Add offers idea or Offering creation without becoming a selected tab, and Services manages requests, Offerings, and ideas.
- [ ] `AC-13` (`US-05`): An unverified, pending, rejected, or suspended Service Provider Profile cannot create an Offering; Account exposes the appropriate activation or status path without requiring another User Account.
- [ ] `AC-14` (`US-05`): A User with both activated profiles can switch workspaces; public discovery and shared search remain available in every workspace.

## Blockers

- DU-SH-service-booking-contract revision 3 remains draft.
- DU-MB-marketplace-launch-T01 and DU-MB-account-capabilities-T02; backend Provider/Offering contracts.

## Expected evidence

- Five positions, Add choice/cancel return, all profile states, workspace switching.
- Focused contract/interaction checks, `npm run check`, and actual Android/iOS device evidence for affected native behavior.
