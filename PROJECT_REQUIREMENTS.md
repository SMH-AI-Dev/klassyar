# KlassYar — Project Requirements

## Product boundary
- Product name: KlassYar (کلاس‌یار).
- Scope: Persian school learning and classroom activities only. Language-learning activities belong to the independent LinguaPlay repository and must not be reintroduced here.
- Android application ID: `com.klassyar.app`.
- Web stack: React 18, Vite 5, Capacitor 7. Keep the app local-first; do not reintroduce Firebase or mandatory cloud accounts.
- Preserve existing activity types and user data. Add capabilities without deleting or silently replacing established game mechanics.

## Content and behavior
- Preserve the school-focused activity catalog and its activity-specific Create/Play/Edit behavior.
- Keep progress and user-created data stored locally unless an explicitly approved feature requires otherwise.
- Maintain Persian-first UI and correct RTL behavior.
- Do not introduce language-course content or LinguaPlay branding into the KlassYar product UI.

## Android identity and release
- Use application ID `com.klassyar.app`; keep it stable after public release.
- Use a dedicated, long-lived KlassYar signing keystore. Never use the LinguaPlay key or a disposable CI key for public releases.
- Required GitHub Actions secrets: `KLASSYAR_ANDROID_KEYSTORE_BASE64`, `KLASSYAR_ANDROID_STORE_PASSWORD`, `KLASSYAR_ANDROID_KEY_ALIAS`, `KLASSYAR_ANDROID_KEY_PASSWORD`.
- Build APK and AAB; verify APK with `apksigner` and AAB with `jarsigner` before publishing.
- Publish Android APK/AAB to the matching versioned GitHub Release. Never publish CI-test-key artifacts as production releases.
- Preserve versionCode monotonicity and the signing certificate across all public updates.

## Required verification gates
1. `npm ci --no-audit --no-fund` succeeds.
2. `npm run build` succeeds.
3. Android web assets build and Capacitor sync succeed.
4. Debug APK, release APK, and AAB build successfully.
5. APK and AAB signature verification succeeds.
6. Verify application ID, versionName, versionCode, and signing certificate.
7. Upload CI artifacts for inspection; clearly label disposable CI signatures as test-only.
8. Update `TEST_REPORT.md` with exact workflow run, commit, test results, artifact names, and remaining blockers.

## Safety and change discipline
- Do not commit keystores, Base64 keystore data, passwords, or signing credentials.
- Do not replace an existing release key or change application ID without explicit migration planning.
- Keep changes scoped to KlassYar; shared implementation ideas may be mirrored deliberately, but never couple runtime builds to the other app's repository.
