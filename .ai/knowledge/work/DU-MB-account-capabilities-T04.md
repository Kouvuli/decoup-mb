---
id: DU-MB-account-capabilities-T04
title: DU-MB-account-capabilities-T04 — Restore sessions and authorized destinations safely
feature: DU-MB-account-capabilities
feature_revision: 1
epic: DU-EP-hcmc-marketplace-services-launch
stories:
- US-02
criteria:
- AC-04
- AC-05
blocked_by: []
state: blocked
tracker:
  previous_state: blocked
  boardId: ari:cloud:trello::board/workspace/6a9eaa645b24ef116876592e/6aa038f34500933e295dd630
  listId: ari:cloud:trello::list/workspace/6a9eaa645b24ef116876592e/6aa038ff4500933e295de6b9
status: CONFIRMED
adopted_from:
  path: .scratch/trello/DU-MB-account-capabilities-T04
  sha256: 4963b85de0340fb1e6e87bd4449292ffee47f648bfe76931cda979d49b5f6ce3
  body_sha256: 5c57eb944dd47ba07a01cf34d4cddf278663406852d773f059073380077acad0
---

# DU-MB-account-capabilities-T04 — Restore sessions and authorized destinations safely

**Publication:** Unpublished blocked discussion draft. **Execution:** Not started.

| Field | Value |
| --- | --- |
| Owner | `decoup-mb` · mobile |
| Epic | `DU-EP-hcmc-marketplace-services-launch` |
| Feature | `DU-MB-account-capabilities` revision 1 (approved) |
| Stories | `US-02` |
| Acceptance criteria | `AC-04`, `AC-05` |
| Canonical source | `../decoup-specs/specs/mobile/DU-MB-account-capabilities.md` |
| Shareable source URL | Unavailable until approved revision 1 is committed to a collaborator-readable source |
| External key | None verified |
| Intended Trello destination | 🚀 Agile Sprint Board → ⚙️ In Progress; publication requires specific approval |

## Outcome

Restore one protected account session without exposing private state prematurely, clear account-scoped data on logout, and resume at most one validated destination after authorization.

## Acceptance checklist

- [ ] `AC-04` (`US-02`): One account session survives app restart through protected storage until logout, expiry, or revocation; private state is hidden while authority is unresolved and logout clears account-scoped client data.
- [ ] `AC-05` (`US-02`): Authentication preserves at most one validated destination, reauthorizes it after success, and explains a safe fallback when it is invalid, expired, or denied.

## Blockers

- `DU-MB-account-capabilities-T01`.
- Identity-owned session expiry, revocation, destination validation, and destination-authorization contracts.
- Approved Expo SDK-compatible protected-storage and native-integration choice.
- A collaborator-readable source for the approved Feature revision before publication.

## Expected evidence

- Cold start, restart, background/foreground, offline-unresolved, expired, revoked, and online/offline logout states with private data hidden or cleared correctly.
- One pending destination; injected, invalid, expired, and denied destinations; post-auth reauthorization and explained safe fallback.
- Focused session, destination, cleanup, and security checks; `npm run check`; and actual Android/iOS storage, lifecycle, and accessibility evidence.
