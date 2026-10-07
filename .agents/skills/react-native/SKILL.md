---
name: react-native
description: Conventions for React Native and Expo app code - virtualized lists (FlatList/SectionList) for long data, loading, empty and error states, platform differences, navigation, styling with StyleSheet and safe areas, accessibility props, performance on the JS thread, and testing with React Native Testing Library. Use when writing or reviewing React Native or Expo screens and components.
license: MIT
---

# React Native

## Purpose
Screens that stay smooth with real data on real phones, behave correctly on both platforms, and are usable by everyone.

## When to use
- React Native / Expo components, screens, navigation, lists, styling, gestures; RN performance problems.

## When NOT to use
- Store releases, permissions, offline and other platform concerns: `mobile-engineering`.
- Web React (DOM): `react`. General React rules (hooks, state) still apply from `react`.

## Procedure
1. **Orient**: Expo or bare workflow, navigation library, state/data library, styling approach and test setup in `package.json` and existing screens. Follow them.
2. **Lists**: anything that can grow uses `FlatList`/`SectionList` (or the project's FlashList) with a stable `keyExtractor`, memoised `renderItem` for heavy rows, and `getItemLayout` when rows have a fixed height. Never `ScrollView` + `map` for unbounded data.
3. **Async UI**: every screen that loads data shows loading, empty, error (with retry) and pull-to-refresh where useful; cancel or ignore stale requests on unmount; complete effect dependency arrays.
4. **Platform and layout**: `SafeAreaView`/safe-area insets, `KeyboardAvoidingView` for forms, `Platform.select` only where behaviour differs; `StyleSheet.create`, no inline style objects in hot lists.
5. **Accessibility**: `accessibilityRole`, `accessibilityLabel` for icon buttons, touch targets at least 44x44 pt, support dynamic font sizes.
6. **Performance**: keep heavy work off the JS thread, avoid re-renders of list rows (stable callbacks, no inline objects), animate only transform and opacity with the native driver/Reanimated, prefer native navigators and native modals/menus, optimise images. Never render text outside `<Text>` or with `&&` on a value that can be `0` or `""`. By impact: [references/performance.md](references/performance.md).
7. **Test** with React Native Testing Library by role and text; run the project's test command and report the result (or that it could not run).

## Output
Components/screens following these rules, and tests.

## Failure modes
- `ScrollView` + `.map` over hundreds of items; missing `key`/`keyExtractor`.
- No loading or error state; unhandled promise rejections from fetch.
- Content under the notch or keyboard; icon buttons with no accessible label.
