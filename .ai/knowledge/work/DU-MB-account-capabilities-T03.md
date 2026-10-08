---
id: DU-MB-account-capabilities-T03
title: DU-MB-account-capabilities-T03 — Show distinct public trust and scoped enforcement
feature: DU-MB-account-capabilities
feature_revision: 1
epic: DU-EP-hcmc-marketplace-services-launch
stories:
- US-03
- US-04
criteria:
- AC-08
- AC-09
- AC-10
blocked_by: []
state: blocked
tracker:
  previous_state: blocked
  boardId: ari:cloud:trello::board/workspace/6a9eaa645b24ef116876592e/6aa038f34500933e295dd630
  listId: ari:cloud:trello::list/workspace/6a9eaa645b24ef116876592e/6aa038ff4500933e295de6b9
status: CONFIRMED
adopted_from:
  path: .scratch/trello/DU-MB-account-capabilities-T03
  sha256: 4ec223ab68a75e8dd1e480704e4fc40c006fc86d360a255802fa3ed5245856d9
  body_sha256: 1bc291dbfc69868fde77063874c65b106ac202aef1c298f65e00cf2acf345c96
---

# DU-MB-account-capabilities-T03 — Show distinct public trust and scoped enforcement

**Publication:** Unpublished blocked discussion draft. **Execution:** Not started.

| Field | Value |
| --- | --- |
| Owner | `decoup-mb` · mobile |
| Epic | `DU-EP-hcmc-marketplace-services-launch` |
| Feature | `DU-MB-account-capabilities` revision 1 (approved) |
| Stories | `US-03`, `US-04` |
| Acceptance criteria | `AC-08`, `AC-09`, `AC-10` |
| Canonical source | `../decoup-specs/specs/mobile/DU-MB-account-capabilities.md` |
| Shareable source URL | Unavailable until approved revision 1 is committed to a collaborator-readable source |
| External key | None verified |
| Intended Trello destination | 🚀 Agile Sprint Board → ⚙️ In Progress; publication requires specific approval |

## Outcome

Show each profile's authoritative status and next action, keep public Seller and Provider trust distinct and private-safe, and expose only eligible scoped appeal paths.

## Acceptance checklist

- [ ] `AC-08` (`US-04`): Each Profile independently presents not-started, draft, submitted, more-information-required, activated, rejected, suspended, and applicable appeal states with the backend-authorized next action.
- [ ] `AC-09` (`US-04`): Public Seller and Provider trust remain distinguishable, omit private or internal moderation evidence, and never imply that verification guarantees quality.
- [ ] `AC-10` (`US-03`): Appeal requires authoritative online confirmation; an offline or interrupted attempt never appears successful.

## Blockers

- `DU-MB-account-capabilities-T02`.
- Identity-owned public-summary, status, next-action, enforcement, appeal, and contract-version rules.
- Regional rejection, suspension, appeal, and privacy policy.
- A collaborator-readable source for the approved Feature revision before publication.

## Expected evidence

- Every required profile state; more-information/resubmission; one-profile versus whole-account suspension; allowed and unavailable appeals; offline appeal that never appears successful.
- Distinct Seller/Provider public summaries with private and internal fields absent and no quality-guarantee claim.
- Focused contract, interaction, privacy, and accessibility checks; `npm run check`; and actual Android/iOS lifecycle evidence.
