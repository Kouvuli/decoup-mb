---
id: DU-MB-marketplace-launch-T13
title: DU-MB-marketplace-launch-T13 — Open contextual marketplace Chat and resume links
feature: DU-MB-marketplace-launch
feature_revision: 6
epic: DU-EP-hcmc-marketplace-services-launch
stories:
- US-04
criteria:
- AC-04
blocked_by:
- DU-MB-marketplace-launch-T01
- DU-MB-marketplace-launch-T02
- DU-MB-marketplace-launch-T06
- DU-MB-account-capabilities-T04
state: blocked
tracker:
  previous_state: draft
  boardId: ari:cloud:trello::board/workspace/6a9eaa645b24ef116876592e/6aa038f34500933e295dd630
  listId: ari:cloud:trello::list/workspace/6a9eaa645b24ef116876592e/6aa038ff4500933e295de6b9
status: CONFIRMED
adopted_from:
  path: .scratch/trello/DU-MB-marketplace-launch-T13
  sha256: 12754e4afbd6591a6034d98aa0388cc68276d3f7066aed5dc9befa1578a1e920
  body_sha256: 872ea8ca765e8b696d97e37737bc0f654eecbf8e2f73897f8572c4ad77ad13aa
---

# DU-MB-marketplace-launch-T13 — Open contextual marketplace Chat and resume links

**Publication:** Unpublished review draft. **Execution:** Not started.

| Field | Value |
| --- | --- |
| Owner | `decoup-mb` · mobile |
| Epic | `DU-EP-hcmc-marketplace-services-launch` |
| Feature | `DU-MB-marketplace-launch` revision 6 (approved) |
| Stories | `US-04` |
| Acceptance criteria | `AC-04` |
| Canonical source | `../decoup-specs/specs/mobile/DU-MB-marketplace-launch.md` |
| Shareable source URL | Unavailable until approved revision 6 is committed to a collaborator-readable source |
| External key | None verified |
| Intended Trello destination | 🚀 Agile Sprint Board → ⚙️ In Progress; publication requires specific approval |

## Outcome

Route Listing/Order Chat and authorized links through sign-in then resume only when context remains valid.

## Acceptance checklist

- [ ] `AC-04` (`US-04`): Expo Router provides the approved workspace bars, shared header Search/Inbox, and authorized deep links for Listing, Order, and Chat, including post-login resume.

## Blockers

- `DU-MB-marketplace-launch-T01`, `DU-MB-marketplace-launch-T02`, `DU-MB-marketplace-launch-T06`, and `DU-MB-account-capabilities-T04`.
- Backend Chat authorization; app/universal-link configuration approval.

## Expected evidence

- Authorized/invalid/stale links, post-login resume, wrong-context isolation, send failure.
- Focused contract/interaction checks, `npm run check`, and actual Android/iOS device evidence for affected native behavior.
