---
id: DU-MB-marketplace-launch-T02
title: DU-MB-marketplace-launch-T02 — Browse Listings and Seller trust
feature: DU-MB-marketplace-launch
feature_revision: 6
epic: DU-EP-hcmc-marketplace-services-launch
stories:
- US-01
criteria:
- AC-01
- AC-09
blocked_by: []
state: ready
tracker:
  previous_state: draft
  boardId: ari:cloud:trello::board/workspace/6a9eaa645b24ef116876592e/6aa038f34500933e295dd630
  listId: ari:cloud:trello::list/workspace/6a9eaa645b24ef116876592e/6aa038ff4500933e295de6b9
status: CONFIRMED
adopted_from:
  path: .scratch/trello/DU-MB-marketplace-launch-T02
  sha256: b33a7be89ce58e16dbfd67a883eeaa7b7af419defb9c69d5849a8e610cc7f3ba
  body_sha256: d11af8ad7d28f497cc526767d9a7f9f4bab230db50072a02d6d84bf95d5f3846
---

# DU-MB-marketplace-launch-T02 — Browse Listings and Seller trust

**Publication:** Unpublished review draft. **Execution:** Phase A implemented locally; overall ticket remains incomplete.

| Field | Value |
| --- | --- |
| Owner | `decoup-mb` · mobile |
| Epic | `DU-EP-hcmc-marketplace-services-launch` |
| Feature | `DU-MB-marketplace-launch` revision 6 (approved) |
| Stories | `US-01` |
| Acceptance criteria | `AC-01`, `AC-09` |
| Canonical source | `../decoup-specs/specs/mobile/DU-MB-marketplace-launch.md` |
| Shareable source URL | Unavailable until approved revision 6 is committed to a collaborator-readable source |
| External key | None verified |
| Intended Trello destination | 🚀 Agile Sprint Board → ⚙️ In Progress; publication requires specific approval |

## Outcome

Show Listing image, title, current price/state, Seller trust, condition, stock, fulfillment, and freshness with accessible unavailable states.

## Acceptance checklist

- [ ] `AC-01` (`US-01`): Phase A source and mock checks cover the required presentation and accessibility labels; Android/iOS physical accessibility evidence and authoritative backend projections remain Phase B.
- [ ] `AC-09` (`US-01`): Phase A structural checks cover native-only implementation and dependency direction; final backend mapping remains Phase B.

## Phase A — mobile development slice

- [x] Keep the Marketplace implementation private behind `src/modules/marketplace/index.ts`.
- [x] Add one internal `MarketplaceReadClient.listListings()` seam with development and future HTTP adapters.
- [x] Require `__DEV__` before selecting deterministic mock Listings; production ignores mock mode and fails closed without its full Listings URL.
- [x] Present anonymous single, stocked, stale/unavailable, failed-refresh, explicit-freshness, and illustrative Seller-trust states from the existing fixtures.
- [x] Map only the public presentation allowlist and reject malformed or missing authoritative fields.
- [x] Use React Native views, shared UI roles, scalable wrapping layouts, explicit accessibility labels, and text in addition to color for state.
- [x] Add no package, mutation, persistence, or backend service.

## Phase B — required before ticket completion

- [ ] Review and implement the backend Listing read projection and Identity-owned public Seller summary.
- [ ] Replace the provisional mobile-owned response mapping and configured full URL with the approved transport contract and compatibility rollout evidence.
- [ ] Verify the affected browse, stale/unavailable, failed-refresh, text-scaling, contrast, focus order, VoiceOver, and TalkBack behavior on physical Android and iOS targets.
- [ ] Resolve the approved iOS 16+ target against Expo SDK 57's iOS 16.4+ minimum.

## Blockers

- Backend Listing projection and Identity-owned public Seller summary contract; anonymous browsing has no mobile Account ticket prerequisite.

## Expected evidence

- Anonymous and stale/unavailable Listing, single versus stocked, private fields absent, native accessibility.
- Focused contract/interaction checks, `npm run check`, and actual Android/iOS device evidence for affected native behavior.

## Development mock evidence

The `__DEV__`-gated mock and private read-client seam now cover anonymous browsing; public Shop and Listing routes; single, stocked and stale/unavailable Listings; a failed-refresh presentation state; explicit illustrative Seller trust and per-Listing freshness; screen-consumed accessibility labels; production mock rejection; strict authoritative response validation; and a checked public presentation-field allowlist with no private Account or Seller data. Verification is recorded in `docs/verification/t01-t02-mock.md`. This is Phase A evidence only: backend contracts and physical native-device accessibility evidence remain blocked, so the ticket is not complete.
