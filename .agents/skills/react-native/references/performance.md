# React Native performance and platform patterns, by impact

Written for this Skill OS from the rule catalogue in Vercel's `react-native-skills` (vercel-labs/agent-skills; ideas
only, in our own words - that repository ships no license file). Library choices below are recommendations: use
what the project already has unless the user agrees to switch.

## 1. Lists (critical)
- Virtualise anything that can grow (FlashList if available, else `FlatList` / `SectionList`); give heterogeneous
  lists item types so cells recycle correctly.
- Memoise row components; keep callbacks and objects passed to rows stable (no inline style objects or arrow
  functions created per render); move expensive work out of rows.
- Size and cache images in lists.

## 2. Animation (high)
- Animate only transform and opacity; compute animated values with derived values on the UI thread (Reanimated).
- For gesture-driven presses inside animated views, use the gesture system's tap rather than JS press handlers.

## 3. Navigation and native UI (high)
- Prefer native stack and native tab navigators over JavaScript ones.
- Prefer native menus and native modals when the design allows.
- `Pressable` rather than the older `Touchable*` components.
- In Expo projects, `expo-image` for images (caching, placeholders).

## 4. Layout (high)
- Safe areas also inside `ScrollView`s; use `contentInset` for headers that overlay content.
- Measure with `onLayout`, not imperative `measure()`.
- `StyleSheet.create` or the project's styling system (e.g. NativeWind), never ad-hoc style objects in hot paths.

## 5. State (medium)
- Subscribe components to the smallest slice of state they render.
- Pass a stable dispatcher instead of many callbacks; render a fallback on the first frame instead of blocking.
- With the React Compiler: destructure functions from props and handle Reanimated shared values as the compiler
  documentation says.

## 6. Rendering (medium)
- All text inside `<Text>`; a raw string in a `<View>` crashes.
- Ternaries instead of `&&` when the left side can be `0` or an empty string (renders as text and crashes).

## 7. Monorepos (medium)
- Native dependencies live in the app package; one version of each dependency across packages.

## 8. Configuration (low)
- Custom fonts through config plugins; one import location for the design system; create `Intl` formatters once.
