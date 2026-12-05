---
id: DU-MB-marketplace-launch-T10
title: DU-MB-marketplace-launch-T10 — Keep marketplace cache and drafts usable offline
feature: DU-MB-marketplace-launch
feature_revision: 6
epic: DU-EP-hcmc-marketplace-services-launch
stories:
- US-04
criteria:
- AC-06
blocked_by:
- DU-MB-account-capabilities-T04
state: blocked
tracker:
  previous_state: draft
  boardId: ari:cloud:trello::board/workspace/6a9eaa645b24ef116876592e/6aa038f34500933e295dd630
  listId: ari:cloud:trello::list/workspace/6a9eaa645b24ef116876592e/6aa038ff4500933e295de6b9
status: CONFIRMED
adopted_from:
  path: .scratch/trello/DU-MB-marketplace-launch-T10
  sha256: 0173f4f3ca2326337a889bf6e684a7e1d3a95b258870e469465af3eb95fff5b2
  body_sha256: 02b909541c34f9a1eee2eeb2e5fae675cea01c9145d30e3fc2d3b11753514848
---

# DU-MB-marketplace-launch-T10 — Keep marketplace cache and drafts usable offline

**Publication:** Unpublished review draft. **Execution:** Not started.

| Field | Value |
| --- | --- |
| Owner | `decoup-mb` · mobile |
| Epic | `DU-EP-hcmc-marketplace-services-launch` |
| Feature | `DU-MB-marketplace-launch` revision 6 (approved) |
| Stories | `US-04` |
| Acceptance criteria | `AC-06` |
| Canonical source | `../decoup-specs/specs/mobile/DU-MB-marketplace-launch.md` |
| Shareable source URL | Unavailable until approved revision 6 is committed to a collaborator-readable source |
| External key | None verified |
| Intended Trello destination | 🚀 Agile Sprint Board → ⚙️ In Progress; publication requires specific approval |

## Outcome

Show freshness on cached Listings/Orders, preserve account-scoped drafts and block authoritative offline mutations with clear recovery.

## Acceptance checklist

- [ ] `AC-06` (`US-04`): Cached content and drafts remain usable offline while authoritative mutations are blocked with a clear explanation.

## Blockers

- `DU-MB-account-capabilities-T04` for account-scoped cleanup on logout and session loss.
- Backend freshness/revalidation contract; local storage/privacy decision.

## Expected evidence

- Offline read/draft, account switch/logout isolation, reconnect refresh, checkout/offer/message blocked.
- Focused contract/interaction checks, `npm run check`, and actual Android/iOS device evidence for affected native behavior.
