---
id: DU-MB-account-capabilities
kind: feature
title: Mobile account access and capabilities
scope: mobile
surface: mobile
lifecycle: approved
revision: 1
approved_revision: 1
approval_evidence: User said 'approve all' while explicitly invoking decoup-mb-to-spec after reviewing
  revision 1, its testing seams, parent Epic revision 5, and the proposed ticket breakdown on 2026-09-22.
updated: '2026-09-22'
epic: DU-EP-hcmc-marketplace-services-launch
related:
- DU-SH-account-capabilities
- DU-MB-marketplace-launch
- DU-MB-service-booking-launch
summary: Native public access, phone OTP, email recovery, session handling, and independent Seller and
  Service Provider capability journeys.
owner: decoup-mb
status: CONFIRMED
adopted_from:
  path: ../decoup-specs/specs/mobile/DU-MB-account-capabilities.md
  sha256: 50f7ace61da34ac6cee09cc2dbf09a33ad0ae3db106afb6ca5a686793441b109
  body_sha256: 052256dc852741f39a5536bd0a1e06e67c1b1e0c32b2b67d67008b5c9ff19968
---

# Mobile account access and capabilities

## Problem

The approved shared account contract defines one adult User Account with phone OTP, verified-email recovery, and independently activated Seller and Service Provider Profiles, but it does not define the native entry, recovery, session, interruption, evidence, status, or appeal behavior needed by the mobile client.

## Scope

Define Android and iOS behavior from anonymous public browsing through account entry, recovery, session handling, independent Seller and Service Provider activation, status, and appeal. Ho Chi Minh City is the first operational region, while phone entry and policy-driven evidence remain ready for worldwide expansion. Backend implementation, provider selection, concrete endpoints, and regional policy creation remain outside this Feature.

## User Stories

### US-01 — Enter with one account

As an adult User, I can browse publicly and use one non-enumerating phone OTP flow to create or enter my account.

### US-02 — Recover and resume safely

As a User, I can retain an authorized session, recover through my verified email when I lose phone access, and resume a still-authorized destination.

### US-03 — Activate capabilities independently

As a User, I can submit the distinct evidence required for Seller and Service Provider activation without creating another account or merging their states.

### US-04 — Understand status and appeal

As a participant, I can understand each profile's verification or enforcement state and submit an eligible evidence-backed appeal without seeing private internal moderation data.

## Decisions and Contracts

- Mobile consumes `DU-SH-account-capabilities` revision 2. Identity remains authoritative for accounts, OTP and recovery challenges, sessions, private evidence, capability status, enforcement, and appeals; the client does not infer or author those outcomes.
- Public discovery remains available without an account. One `Continue with phone` flow handles both registration and sign-in without revealing whether an entered number already belongs to an account.
- Phone entry uses an explicit country code, defaults to Vietnam `+84` for the first rollout, and remains internationally structured. The backend owns normalization, supported-region policy, challenge limits, expiry, replay protection, and error authority.
- After a successful OTP challenge, only a new account path requests an explicit 18-or-older confirmation before account creation. Mobile does not collect a birth date unless a later approved regional policy requires it.
- A phone-verified User may use Buyer and Customer behavior without first adding email. Account offers email verification earlier, but verified email becomes mandatory before Seller or Service Provider activation and is the approved recovery factor.
- Successful email recovery requires verification of a new phone number, revokes previous sessions, and then establishes the new authorized session. Exact recovery challenge delivery and credentials remain backend-owned.
- One User Account session may be active in the app at a time. The client preserves it using operating-system-protected storage until logout, backend expiry, recovery revocation, or other authoritative revocation. Passwords, social login, passkeys, biometric unlock, and multiple saved accounts are outside launch scope.
- An authentication gate preserves at most one validated intended destination. After authentication it reauthorizes that destination before navigation; an expired, malformed, or denied destination falls back safely with an explanation.
- Seller and Service Provider activation use separate region- and participant-appropriate checklists and independent submissions. Completing, rejecting, suspending, or appealing one Profile never silently changes the other.
- Evidence collection uses system photo or document selection and requests camera access only after the User chooses capture. The client may preserve form fields and completed-upload references for recovery, but it does not retain raw evidence locally after successful upload.
- Each Profile presents `not started`, `draft`, `submitted`, `more information required`, `activated`, `rejected`, `suspended`, and applicable `appeal pending` or `appeal resolved` behavior. Backend responses determine the allowed next action and whether an evidence-backed appeal is available.
- Public verification and reputation remain distinct between Seller and Service Provider Profiles. Mobile never exposes private contact, exact address, tax, identity-document, licence, or internal moderation evidence and never presents verification as a quality guarantee.
- OTP, recovery, activation submission, evidence upload, resubmission, and appeal are online-only authoritative actions. Offline or interrupted states preserve only approved account-scoped draft data and never display a successful outcome without backend confirmation.

## High-Level Design

The Identity module exposes account/session state and capability summaries through its public entrypoint. The app shell uses that state for authentication gates and workspace availability without importing identity internals. Public routes remain reachable while signed out. Account presents the User Account plus separate Seller and Service Provider cards, each leading to its own activation, status, resubmission, or appeal path. All authoritative actions pass through the shared client boundary and reconcile after interruption before the UI advances.

## Low-Level Design

- The entry flow collects an international phone number, requests an OTP, and handles pending, cooldown, expired, invalid, replayed, rate-limited, offline, and recoverable service outcomes without account enumeration.
- After OTP verification, a new-account response leads to the 18+ confirmation; declining exits account creation while leaving public browsing available. A returning account never needs a birth-date field or a second registration identity.
- Account can add or update a verified recovery email through a backend-authorized challenge. Activation entry explains that both phone and email verification are prerequisites before showing profile-specific evidence steps.
- Recovery verifies the approved email challenge, verifies a replacement phone, revokes old sessions, clears stale private client state, and resumes only a destination still authorized for the recovered account.
- Session bootstrap distinguishes signed out, restoring, active, expired, revoked, offline-uncertain, and recoverable-error states. Private content stays hidden until authority is known; public content does not require a fake authenticated state.
- Logout invalidates the current session where reachable and clears account-scoped private caches, drafts, upload references, and pending destinations from the client even if the network response is unavailable.
- Capability checklists are supplied by authoritative policy rather than hard-coded as universal evidence. Seller and Provider forms keep separate drafts, submissions, status histories, rejection guidance, and appeal eligibility.
- Draft recovery stores form values and completed-upload references under the account and Profile scope. An interrupted or missing local file requires explicit reselection; the app never claims an upload completed from a local preview alone.
- Status copy identifies the affected Profile and the participant's next action. Public summaries expose only approved claims, while rejection, suspension, and appeal screens avoid internal risk signals or unrelated evidence.
- Authentication and capability screens support safe areas, keyboard avoidance, text scaling, screen-reader labels and announcements, logical focus after errors, non-color-only states, sufficient touch targets, and reduced motion on Android and iOS.

## Data Modelling

Mobile owns transient entry state, one pending validated destination, operating-system-protected session material, and account/Profile-scoped activation drafts plus completed-upload references. Identity owns the User Account, login and recovery factors, session authority, private evidence, Seller and Service Provider Profiles, verification decisions, enforcement, and appeals. Persisted client records carry account and Profile scope, submission identity/version where supplied, and draft or upload state; they never become evidence of activation or retain successfully uploaded raw documents.

## Acceptance Criteria

- AC-01 (US-01): Public discovery remains available while signed out, and a new account is created only after successful phone OTP and explicit 18+ confirmation without collecting a birth date.
- AC-02 (US-01): One non-enumerating phone entry flow uses an explicit country code defaulting to `+84` and presents backend-authorized OTP cooldown, expiry, replay, rate-limit, offline, and failure states.
- AC-03 (US-02): A phone-verified Buyer/Customer may defer email, but Seller or Service Provider activation requires verified phone and email; recovery verifies email and a replacement phone, revokes previous sessions, and establishes the recovered session.
- AC-04 (US-02): One account session survives app restart through protected storage until logout, expiry, or revocation; private state is hidden while authority is unresolved and logout clears account-scoped client data.
- AC-05 (US-02): Authentication preserves at most one validated destination, reauthorizes it after success, and explains a safe fallback when it is invalid, expired, or denied.
- AC-06 (US-03): Seller and Service Provider activation show separate policy-driven evidence requirements, drafts, submissions, and outcomes under the same User Account.
- AC-07 (US-03): Evidence selection/upload supports interruption and retry, preserves only account-scoped form data and completed-upload references, and does not retain raw evidence locally after successful upload.
- AC-08 (US-04): Each Profile independently presents not-started, draft, submitted, more-information-required, activated, rejected, suspended, and applicable appeal states with the backend-authorized next action.
- AC-09 (US-04): Public Seller and Provider trust remain distinguishable, omit private or internal moderation evidence, and never imply that verification guarantees quality.
- AC-10 (US-03): OTP, recovery, activation, upload, resubmission, and appeal require authoritative online confirmation; an offline or interrupted attempt never appears successful.

## Verification
- Contract tests cover new and returning phone numbers without enumeration, country-code normalization outcomes, OTP cooldown/expiry/replay/rate limits, 18+ acceptance/decline, deferred and verified email, recovery to a replacement phone, session revocation, and malformed or unauthorized destinations.
- Session tests cover cold start, app background/foreground, offline-uncertain authority, expiry, recovery revocation, logout with and without connectivity, account-scoped cleanup, and safe destination fallback.
- Capability tests cover neither, either, or both Profiles; distinct checklists and drafts; every status; more-information resubmission; one-Profile suspension; eligible/ineligible appeals; upload retry; missing local files; and no cross-Profile state leakage.
- Security tests cover account enumeration, OTP abuse/replay, unauthorized destination injection, private evidence absence from public summaries/logs, session material protection, raw-file cleanup, and unrelated-account draft access.
- Native checks cover keyboard and autofill behavior, safe areas, interrupted picker/camera return, lifecycle restoration, default and enlarged text, light/dark appearance, touch targets, focus/error announcements, VoiceOver, and TalkBack on supported Android and iOS devices.
- Type/import checks and Metro exports provide structural evidence only; completion requires actual Android and iOS evidence for the affected native behavior.

## Dependencies

- Parent Epic: `DU-EP-hcmc-marketplace-services-launch`.
- Shared account contract: approved `DU-SH-account-capabilities` revision 2.
- Related mobile workspace consumers: `DU-MB-marketplace-launch` and `DU-MB-service-booking-launch`.
- Identity-owned backend contracts must define OTP/recovery challenge behavior, session expiry/revocation, capability evidence requirements, upload references, status/version outcomes, and appeal authority before implementation can be completed.
- Production activation requires approved regional age, identity/business/licence evidence, privacy, retention, rejection, suspension, and appeal policy.
- Existing mobile architecture and boundaries: `../decoup-mb/docs/ARCHITECTURE.md` relative to this repository.

## Out of Scope

- Authentication or verification vendor selection, endpoint/schema design, backend implementation, staff moderation tools, and regional policy creation.
- Passwords, social login, passkeys, biometric unlock, multiple saved accounts, guardian accounts, organization members, and employee roles.
- Marketplace, Order, service-lead, payment, shipping, chat, notification, or media business behavior beyond the account and capability gates defined here.

## Open Questions

- None.

## Revision History

- Revision 1 approval: User approved the exact revision and its testing seams on 2026-09-22; status promoted without changing requirements.
- Revision 1: Initial native account, recovery, session, independent capability, status, and appeal specification; not approved.
