---
id: DU-MB-brand-visual-language-T01
title: DU-MB-brand-visual-language-T01 — Validate the mobile visual language
feature: DU-SH-brand-visual-language
feature_revision: 2
epic: DU-EP-hcmc-marketplace-services-launch
stories:
- US-01
- US-02
- US-03
criteria:
- AC-01
- AC-02
- AC-03
- AC-04
- AC-05
blocked_by: []
state: blocked
tracker:
  previous_state: draft
  boardId: ari:cloud:trello::board/workspace/6a9eaa645b24ef116876592e/6aa038f34500933e295dd630
  listId: ari:cloud:trello::list/workspace/6a9eaa645b24ef116876592e/6aa038ff4500933e295de6b9
  cardId: ari:cloud:trello::card/workspace/6a9eaa645b24ef116876592e/6aafc61f78b947051a569273
  cardUrl: https://trello.com/c/lf3BI9cy/33-du-mb-brand-visual-language-t01-validate-the-mobile-visual-language
  lastSyncedAt: '2026-09-20T11:41:25Z'
  lastManagedContentHash: 4d8a0b45eea8e0e3d333a1ad291a395a313bbd04a5713cca675a2bc6a7f69631
status: CONFIRMED
adopted_from:
  path: .scratch/trello/DU-MB-brand-visual-language-T01
  sha256: d30057a489e1e9b4bcf8a8f2d78342561f5ccfb5d6faef4c8be8e2a61a1bd44c
  body_sha256: e625a54192f3d44d21645a0a0f7252ce45f9cd2a7b14489e2d6c703783620af3
---

# DU-MB-brand-visual-language-T01 — Validate the mobile visual language

**Publication:** Local revision-2 update staged; the existing Trello card remains on revision 1 and was not read or changed. **Execution:** Implementation complete; native validation remains.

| Field | Value |
| --- | --- |
| Owner | `decoup-mb` · mobile |
| Epic | `DU-EP-hcmc-marketplace-services-launch` |
| Feature | `DU-SH-brand-visual-language` revision 2, approved |
| Stories | `US-01`, `US-02`, `US-03` |
| Acceptance criteria | `AC-01`, `AC-02`, `AC-03`, `AC-04`, `AC-05` |
| Canonical source | `../decoup-specs/specs/shared/DU-SH-brand-visual-language.md` relative to the mobile repository root |
| Shareable source URL | Unavailable until approved revision 2 is committed to a collaborator-readable source |
| Trello card | https://trello.com/c/lf3BI9cy/33-du-mb-brand-visual-language-t01-validate-the-mobile-visual-language |
| External key | None verified |

## Outcome

Implement and validate the approved warm editorial visual language through `src/shared/ui/index.ts`: photo-led surfaces, restrained red actions, warm light and warm-charcoal dark roles, serif display headings, system-sans controls, and coherent native component behavior on Android and iOS.

## Acceptance checklist

- [x] `AC-01` (`US-01`): Identify each warm color role in both appearances; yellow never replaces red actions or conveys meaning alone.
- [ ] `AC-02` (`US-01`): Verify appearance-responsive roles, text contrast of at least `4.5:1`, large text and meaningful controls at least `3:1`, and legible highlighted text.
- [ ] `AC-03` (`US-02`): Verify platform serif headings, system-sans body text, Vietnamese diacritics, and default/enlarged text without clipping on Android and iOS.
- [x] `AC-04` (`US-02`): Confirm shared exports remain behind `src/shared/ui/index.ts` with no copied reference asset, screenshot-derived logo, sibling source import, or competing theme/component tree.
- [ ] `AC-05` (`US-03`): Verify one coherent language for photo controls, sheets, Listing rows/cards, actions, and navigation while retaining native semantics, touch targets, focus, and reduced motion.

## Evidence and blockers

- Existing structural evidence: mobile `npm run check` passed; Expo exported `index.ts` bundles for iOS and Android; calculated contrast pairs met the specified thresholds. These results do not establish native rendering.
- 2026-09-20 Android Expo Go observation: Xiaomi 14, Android 16, HyperOS `3.0.303.0.WNCMIXM.C09`. The participant reported that the scaffold follows system light/dark appearance. Shared screenshots show both appearances at default text size and dark appearance with enlarged system text; the serif heading, Vietnamese diacritics, body copy, and red/yellow labels are visible without clipping or overlap. The exact enlarged-text setting and Expo Go version were not recorded. Screenshots are in the implementation conversation, not stored in this repository.
- Rechecked `npm run check` and iOS/Android Expo exports on 2026-09-20. Calculated contrast passes for all scaffold text pairs (minimum `5.43:1`) and both shown action borders (minimum `5.62:1`). The yellow sample is non-interactive and its meaning appears in text.
- 2026-09-21 revision-2 implementation: replaced the navy dark roles with the approved warm-charcoal palette; centralized photo-overlay, separator, control-boundary, shadow, typography, spacing, and radius roles; updated shared actions/notices plus existing cards, sheet, photo controls, inputs, tabs, and selection states. No package, screen, asset, logo, or font was added.
- 2026-09-21 structural checks passed: `npm run check`, `npm test`, `npx expo install --check`, and iOS/Android Metro exports. The design-system audit found no hardcoded colors, raw font sizes, numeric radii, or legacy shadows outside the shared theme. Static contrast ratios range from `5.62:1` to `17.01:1`; see `docs/verification/brand-visual-language-t01.md`.
- Remaining evidence: iOS device/OS/build identification and light/dark plus default/enlarged-text observations, with any observed defect fixed and rechecked. A standalone Android build is still needed to validate its native appearance configuration.
- Execution blocker: iOS device/toolchain validation remains unavailable. Expo Go screenshots do not validate a standalone Android build; Expo SDK 57 requires `expo-system-ui` for Android `userInterfaceStyle`, and that package is not installed. Keep acceptance open pending iOS evidence and a separately authorized dependency/configuration decision for standalone Android appearance.
- Remote history: the recorded Trello destination and card identifiers are retained in `sync.json`; this local revision-2 update has not been published or read back.
