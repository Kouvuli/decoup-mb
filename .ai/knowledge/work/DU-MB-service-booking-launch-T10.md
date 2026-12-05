---
id: DU-MB-service-booking-launch-T10
title: DU-MB-service-booking-launch-T10 — Keep service cache and drafts usable offline
feature: DU-MB-service-booking-launch
feature_revision: 6
epic: DU-EP-hcmc-marketplace-services-launch
stories:
- US-01
criteria:
- AC-07
blocked_by: []
state: blocked
tracker:
  previous_state: blocked
  boardId: ari:cloud:trello::board/workspace/6a9eaa645b24ef116876592e/6aa038f34500933e295dd630
  listId: ari:cloud:trello::list/workspace/6a9eaa645b24ef116876592e/6aa038ff4500933e295de6b9
status: CONFIRMED
adopted_from:
  path: .scratch/trello/DU-MB-service-booking-launch-T10
  sha256: 50c66931948b41e489b47f1f950666ae2cbaf7bb43917e0dc5deacf190dde03b
  body_sha256: 0f334bee0041342fbd82a40100d77754a49cadfa2baae5b7913324adb4dea0fd
---

# DU-MB-service-booking-launch-T10 — Keep service cache and drafts usable offline

**Publication:** Unpublished blocked discussion draft. **Execution:** Not started.

| Field | Value |
| --- | --- |
| Owner | `decoup-mb` · mobile |
| Epic | `DU-EP-hcmc-marketplace-services-launch` |
| Feature | `DU-MB-service-booking-launch` revision 6 (approved) |
| Stories | `US-01` |
| Acceptance criteria | `AC-07` |
| Canonical source | `../decoup-specs/specs/mobile/DU-MB-service-booking-launch.md` |
| Shareable source URL | Unavailable until approved revision 6 is committed to a collaborator-readable source |
| External key | None verified |
| Intended Trello destination | 🚀 Agile Sprint Board → ⚙️ In Progress; publication requires specific approval |

## Outcome

Show stale Offerings/Leads, preserve account-scoped Request/Offering drafts and block every authoritative offline service mutation.

## Acceptance checklist

- [ ] `AC-07` (`US-01`): Cached content and drafts remain usable offline while every authoritative service mutation is blocked clearly.

## Blockers

- DU-SH-service-booking-contract revision 3 remains draft.
- Backend freshness contract and local storage/privacy decision.

## Expected evidence

- Offline read/draft, account isolation, reconnect, Request/Lead/plan/Review/message blocked.
- Focused contract/interaction checks, `npm run check`, and actual Android/iOS device evidence for affected native behavior.
