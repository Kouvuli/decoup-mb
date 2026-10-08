---
id: DU-MB-service-booking-launch-T13
title: DU-MB-service-booking-launch-T13 — Route service Inbox, push and deep links
feature: DU-MB-service-booking-launch
feature_revision: 6
epic: DU-EP-hcmc-marketplace-services-launch
stories:
- US-04
criteria:
- AC-05
- AC-09
blocked_by: []
state: blocked
tracker:
  previous_state: blocked
  boardId: ari:cloud:trello::board/workspace/6a9eaa645b24ef116876592e/6aa038f34500933e295dd630
  listId: ari:cloud:trello::list/workspace/6a9eaa645b24ef116876592e/6aa038ff4500933e295de6b9
status: CONFIRMED
adopted_from:
  path: .scratch/trello/DU-MB-service-booking-launch-T13
  sha256: d646de369108c1429e6b28ec3942dd7b8107db7f7b9c6104f4c9b20f82396a6a
  body_sha256: b0692d0b5a57b882df6eca2bf8b3bcf609395de18d469dbb21d162431d2a48a3
---

# DU-MB-service-booking-launch-T13 — Route service Inbox, push and deep links

**Publication:** Unpublished blocked discussion draft. **Execution:** Not started.

| Field | Value |
| --- | --- |
| Owner | `decoup-mb` · mobile |
| Epic | `DU-EP-hcmc-marketplace-services-launch` |
| Feature | `DU-MB-service-booking-launch` revision 6 (approved) |
| Stories | `US-04` |
| Acceptance criteria | `AC-05`, `AC-09` |
| Canonical source | `../decoup-specs/specs/mobile/DU-MB-service-booking-launch.md` |
| Shareable source URL | Unavailable until approved revision 6 is committed to a collaborator-readable source |
| External key | None verified |
| Intended Trello destination | 🚀 Agile Sprint Board → ⚙️ In Progress; publication requires specific approval |

## Outcome

Extend shared Inbox and authorized link resume to Offering, Request/Lead, Chat, plan and security events without requiring push.

## Acceptance checklist

- [ ] `AC-05` (`US-04`): Expo Router provides the approved workspace bars, shared header Search/Inbox, and authorized deep links for idea, Offering, Request/Lead, and Chat, including post-login resume.
- [ ] `AC-09` (`US-04`): In-app notifications work without push; push events route to authorized security/chat/lead/plan contexts and marketing defaults off.

## Blockers

- DU-SH-service-booking-contract revision 3 remains draft.
- DU-MB-marketplace-launch-T13 and T14; notification provider/build and link configuration approval.

## Expected evidence

- No-push inbox, denied permission, marketing off, valid/invalid taps and post-login resume.
- Focused contract/interaction checks, `npm run check`, and actual Android/iOS device evidence for affected native behavior.
