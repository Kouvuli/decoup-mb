---
id: DU-MB-marketplace-launch-T14
title: DU-MB-marketplace-launch-T14 — Show in-app Inbox and optional marketplace push
feature: DU-MB-marketplace-launch
feature_revision: 6
epic: DU-EP-hcmc-marketplace-services-launch
stories:
- US-04
criteria:
- AC-04
- AC-08
blocked_by:
- DU-MB-marketplace-launch-T01
- DU-MB-marketplace-launch-T13
state: blocked
tracker:
  previous_state: draft
  boardId: ari:cloud:trello::board/workspace/6a9eaa645b24ef116876592e/6aa038f34500933e295dd630
  listId: ari:cloud:trello::list/workspace/6a9eaa645b24ef116876592e/6aa038ff4500933e295de6b9
status: CONFIRMED
adopted_from:
  path: .scratch/trello/DU-MB-marketplace-launch-T14
  sha256: 8ca7019d8b1d6d40a55721f545f73fe5284764d5f9709bef517d9fbc38b1cf61
  body_sha256: 2371aeb4caaa09908981426656cbbab692a8fe17b67bdf29f12a0b20143de03d
---

# DU-MB-marketplace-launch-T14 — Show in-app Inbox and optional marketplace push

**Publication:** Unpublished review draft. **Execution:** Not started.

| Field | Value |
| --- | --- |
| Owner | `decoup-mb` · mobile |
| Epic | `DU-EP-hcmc-marketplace-services-launch` |
| Feature | `DU-MB-marketplace-launch` revision 6 (approved) |
| Stories | `US-04` |
| Acceptance criteria | `AC-04`, `AC-08` |
| Canonical source | `../decoup-specs/specs/mobile/DU-MB-marketplace-launch.md` |
| Shareable source URL | Unavailable until approved revision 6 is committed to a collaborator-readable source |
| External key | None verified |
| Intended Trello destination | 🚀 Agile Sprint Board → ⚙️ In Progress; publication requires specific approval |

## Outcome

Keep Messages and Updates usable without push, request push after explanation and route permitted security/chat/Order/shipping events.

## Acceptance checklist

- [ ] `AC-04` (`US-04`): Expo Router provides the approved workspace bars, shared header Search/Inbox, and authorized deep links for Listing, Order, and Chat, including post-login resume.
- [ ] `AC-08` (`US-04`): In-app notifications work without push permission; push events route to the correct authorized context and marketing defaults off.

## Blockers

- `DU-MB-marketplace-launch-T01` and `DU-MB-marketplace-launch-T13`.
- Notification provider/build setup and regional privacy text approval.

## Expected evidence

- Denied permission, inbox still works, marketing off, authorized tap, Android/iOS native push.
- Focused contract/interaction checks, `npm run check`, and actual Android/iOS device evidence for affected native behavior.
