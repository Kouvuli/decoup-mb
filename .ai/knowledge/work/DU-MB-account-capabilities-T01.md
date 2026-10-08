---
id: DU-MB-account-capabilities-T01
title: DU-MB-account-capabilities-T01 — Enter and recover one account
feature: DU-MB-account-capabilities
feature_revision: 1
epic: DU-EP-hcmc-marketplace-services-launch
stories:
- US-01
- US-02
- US-03
criteria:
- AC-01
- AC-02
- AC-03
- AC-10
blocked_by: []
state: blocked
tracker:
  previous_state: blocked
  boardId: ari:cloud:trello::board/workspace/6a9eaa645b24ef116876592e/6aa038f34500933e295dd630
  listId: ari:cloud:trello::list/workspace/6a9eaa645b24ef116876592e/6aa038ff4500933e295de6b9
status: CONFIRMED
adopted_from:
  path: .scratch/trello/DU-MB-account-capabilities-T01
  sha256: 777f601f9144f25c09e448e9042fe15c0d62f967b112542df1f048e7d429e79e
  body_sha256: 62dbb9213dd5f59a2af62c01f174aada1c37c93e9662df92a69efc3950265d10
---

# DU-MB-account-capabilities-T01 — Enter and recover one account

**Publication:** Unpublished blocked discussion draft. **Execution:** Phase A complete — mobile Identity client, UI integration and development adapter verified. Phase B production integration and verification remain blocked.

| Field | Value |
| --- | --- |
| Owner | `decoup-mb` · mobile |
| Epic | `DU-EP-hcmc-marketplace-services-launch` |
| Feature | `DU-MB-account-capabilities` revision 1 (approved) |
| Stories | `US-01`, `US-02`, `US-03` |
| Acceptance criteria | `AC-01`, `AC-02`, `AC-03`, `AC-10` |
| Canonical source | `../decoup-specs/specs/mobile/DU-MB-account-capabilities.md` |
| Shareable source URL | Unavailable until approved revision 1 is committed to a collaborator-readable source |
| External key | None verified |
| Intended Trello destination | 🚀 Agile Sprint Board → ⚙️ In Progress; publication requires specific approval |

## Outcome

Keep discovery public and provide one non-enumerating phone OTP path for new and returning accounts, including adult confirmation, deferred email, and verified-email recovery to a replacement phone.

## Delivery phases

### Phase A — Mobile development slice

- [x] Implement the T01 UI, access-state model and provisional Identity client contract inside the mobile-owned Identity module.
- [x] Keep successful account and recovery state behind an injected client response; offline, interrupted or malformed responses never authenticate the User.
- [x] Add an explicitly development-only Identity adapter for new account, returning account, optional email and replacement-phone recovery scenarios through the same client interface.
- [x] Verify the development adapter is never selected by a production build and that missing production configuration fails closed.
- [x] Record focused contract/state checks, `npm run check`, Android/iOS Metro exports and the remaining native-device gaps.

Phase A may be recorded as complete without a production challenge provider or deployed backend. It is development evidence only and does not close the Feature acceptance checklist below.

### Phase B — Integration and ticket completion

- [ ] Integrate a collaborator-readable, deployed and durable Identity contract plus real SMS/email challenge delivery.
- [ ] Replace development-only public discovery fixtures with authoritative public marketplace data.
- [ ] Apply approved regional age, privacy and recovery policy.
- [ ] Verify the affected keyboard, autofill, accessibility, lifecycle and interruption behavior on supported Android and iOS devices.
- [ ] Record the approved Feature revision at a collaborator-readable source and reconcile the unpublished ticket before any Trello publication.

Only Phase B evidence may close the acceptance checklist or mark T01 done. Protected session persistence, restoration, expiry and logout remain T04 scope.

## Acceptance checklist

- [ ] `AC-01` (`US-01`): Public discovery remains available while signed out, and a new account is created only after successful phone OTP and explicit 18+ confirmation without collecting a birth date.
- [ ] `AC-02` (`US-01`): One non-enumerating phone entry flow uses an explicit country code defaulting to `+84` and presents backend-authorized OTP cooldown, expiry, replay, rate-limit, offline, and failure states.
- [ ] `AC-03` (`US-02`): A phone-verified Buyer/Customer may defer email, but Seller or Service Provider activation requires verified phone and email; recovery verifies email and a replacement phone, revokes previous sessions, and establishes the recovered session.
- [ ] `AC-10` (`US-03`): OTP and recovery require authoritative online confirmation; an offline or interrupted attempt never appears successful.

## Current implementation

- Account access calls the local Identity HTTP contract through `EXPO_PUBLIC_API_URL` by default. Development may explicitly select the same client seam with `EXPO_PUBLIC_IDENTITY_MODE=mock` and choose `new-account` or `returning-account` through `EXPO_PUBLIC_IDENTITY_SCENARIO`.
- New/returning phone entry, adult-confirmed creation, optional verified email, and replacement-phone recovery have focused contract checks.
- The development adapter is gated by `__DEV__`; production ignores the mock mode and fails closed when `EXPO_PUBLIC_API_URL` is absent. No second account-access flow or production fallback is introduced.
- The authorized session is memory-only. Protected persistence, restoration, expiry and sign-out remain T04 scope.

## Blockers

- Production challenge delivery and a collaborator-readable, deployed Identity contract; the current sibling backend implementation is local and process-local.
- Authoritative public marketplace data so signed-out discovery can be enabled outside development builds.
- Regional age, privacy, and recovery policy.
- Android and iOS device evidence, including keyboard, autofill, accessibility, lifecycle and interrupted-request behavior.
- A collaborator-readable source for the approved Feature revision before publication.

## Expected evidence

- Guest, new-account, and returning-account paths; `+84` and another country code; non-enumerating responses; OTP pending, cooldown, expiry, invalid, replay, rate-limit, offline, and interrupted states.
- Adult confirmation accept/decline, deferred and verified email, replacement-phone recovery, and prior-session revocation.
- Focused contract, interaction, and security checks; `npm run check`; and actual Android/iOS keyboard, autofill, accessibility, and lifecycle evidence.
