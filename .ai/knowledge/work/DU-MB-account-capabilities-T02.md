---
id: DU-MB-account-capabilities-T02
title: DU-MB-account-capabilities-T02 — Activate Seller and Service Provider capabilities independently
feature: DU-MB-account-capabilities
feature_revision: 1
epic: DU-EP-hcmc-marketplace-services-launch
stories:
- US-03
criteria:
- AC-06
- AC-07
- AC-10
blocked_by: []
state: blocked
tracker:
  previous_state: blocked
  boardId: ari:cloud:trello::board/workspace/6a9eaa645b24ef116876592e/6aa038f34500933e295dd630
  listId: ari:cloud:trello::list/workspace/6a9eaa645b24ef116876592e/6aa038ff4500933e295de6b9
status: CONFIRMED
adopted_from:
  path: .scratch/trello/DU-MB-account-capabilities-T02
  sha256: dfdff7f625080035c9f6f0b16a34ac2a873f9845827ba372371654548d7cc8e7
  body_sha256: d1cf4492338728e8beda2140a407a013fa8a750b68157b370f048adeca7eb505
---

# DU-MB-account-capabilities-T02 — Activate Seller and Service Provider capabilities independently

**Publication:** Unpublished blocked discussion draft. **Execution:** Not started.

| Field | Value |
| --- | --- |
| Owner | `decoup-mb` · mobile |
| Epic | `DU-EP-hcmc-marketplace-services-launch` |
| Feature | `DU-MB-account-capabilities` revision 1 (approved) |
| Stories | `US-03` |
| Acceptance criteria | `AC-06`, `AC-07`, `AC-10` |
| Canonical source | `../decoup-specs/specs/mobile/DU-MB-account-capabilities.md` |
| Shareable source URL | Unavailable until approved revision 1 is committed to a collaborator-readable source |
| External key | None verified |
| Intended Trello destination | 🚀 Agile Sprint Board → ⚙️ In Progress; publication requires specific approval |

## Outcome

Let one account prepare and submit separate Seller and Service Provider activations with policy-driven evidence, resumable uploads, and no retained raw evidence after successful upload.

## Acceptance checklist

- [ ] `AC-06` (`US-03`): Seller and Service Provider activation show separate policy-driven evidence requirements, drafts, submissions, and outcomes under the same User Account.
- [ ] `AC-07` (`US-03`): Evidence selection/upload supports interruption and retry, preserves only account-scoped form data and completed-upload references, and does not retain raw evidence locally after successful upload.
- [ ] `AC-10` (`US-03`): Activation, upload, and resubmission require authoritative online confirmation; an offline or interrupted attempt never appears successful.

## Blockers

- `DU-MB-account-capabilities-T01` and `DU-MB-account-capabilities-T04`.
- Identity-owned capability, evidence, upload, resubmission, and contract-version rules.
- Regional evidence, privacy, and retention policy; scoped native picker, camera, and storage review.
- A collaborator-readable source for the approved Feature revision before publication.

## Expected evidence

- Neither, one, and both capabilities; verified-contact preconditions; distinct Seller/Provider requirements, drafts, submissions, and outcomes without cross-profile leakage.
- Interrupted upload, retry, missing-file reselection, completed-upload references, raw-evidence cleanup, and offline attempts that never appear successful.
- Focused contract, interaction, privacy, and storage checks; `npm run check`; and actual Android/iOS picker, permission, accessibility, and lifecycle evidence.
