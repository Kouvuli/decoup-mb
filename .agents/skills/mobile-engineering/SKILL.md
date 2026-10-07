---
name: mobile-engineering
description: Handles what is specific to shipping mobile apps on iOS and Android, whatever the framework - app store releases with version and build numbers, runtime permissions and their usage texts, offline and flaky networks, background and lifecycle behaviour, secure storage, deep links, crash reporting and staged rollouts. Use when preparing a mobile release, adding a device capability (camera, location, notifications), handling offline use, or reviewing a mobile app for platform issues.
license: MIT
---

# Mobile engineering

## Purpose
Mobile apps ship through stores, run on unreliable networks and cannot be hot-fixed instantly. Plan for that in every change.

## When to use
- Store releases, permissions (camera, location, notifications), offline/sync, app lifecycle, secure storage, deep links, crash reporting, staged rollout.

## When NOT to use
- React Native component code and performance: `react-native`. Flutter widget code: `flutter`.
- The backend API the app calls: `api`.

## Procedure
1. **Releases**: bump the user-visible version and the build numbers on both platforms (iOS `CFBundleVersion`/Expo `ios.buildNumber`, Android `versionCode`) monotonically; keep store metadata and screenshots in sync; release with a staged rollout and watch crash rates before 100%.
2. **Permissions**: request at the moment of use, with a pre-prompt explaining why; provide the iOS usage description strings (e.g. `NSCameraUsageDescription`, via `infoPlist` or the framework's plugin config) and Android manifest permissions; handle denial and "don't ask again" gracefully.
3. **Network reality**: timeouts, retries with backoff for idempotent requests, offline states in the UI, queued writes when needed; never assume the request succeeded.
4. **Lifecycle**: save state when backgrounded; restore after the OS kills the app; no long work on the main thread.
5. **Security**: tokens in Keychain/Keystore (secure storage), never in plain storage or the bundle; no secrets in the app at all (it can be decompiled); certificate handling per platform rules.
6. **Compatibility**: minimum OS versions, different screen sizes and safe areas, dark mode, accessibility (dynamic type, screen readers).
7. **Observe**: crash reporting and basic analytics per the project's privacy rules; old app versions stay in use, so APIs must stay backward compatible.

## Output
The changes plus a release checklist (versions, permissions, store notes, rollout plan) when shipping.

## Failure modes
- Same build number as a previous upload; missing iOS usage description (rejected or crashes).
- Permission requested at startup with no explanation; crash on denial.
- Secrets or API keys shipped in the app bundle.
- Breaking API changes that crash older installed versions.
