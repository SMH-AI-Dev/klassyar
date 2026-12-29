# KlassYar — Verification Report

## Current verification (2026-12-29)
- Repository: https://github.com/SMH-AI-Dev/klassyar
- Default branch: `main`
- Product scope: school-focused app, independent from LinguaPlay.
- Android application ID: `com.klassyar.app`.
- Workflow run: [KlassYar CI #52533079614](https://github.com/SMH-AI-Dev/klassyar/actions/runs/52533079614).
- Commit tested: `d522d2e801df3525c42b325709261a61fce02a28`.
- Overall job conclusion: **success**.
- Web build and Android preparation: passed.
- Debug APK, disposable-CI-signed release APK, and AAB build: passed.
- Disposable release APK signature verification: passed.
- AAB signature verification: passed.
- Artifact uploaded: [klassyar-android-ci-test](https://github.com/SMH-AI-Dev/klassyar/actions/runs/52533079614/artifacts/18149746689) (10,302,407 bytes; expires 2027-01-12).
- Artifact SHA-256: `a4e914162fefd869dff7acb0604ce9d1cc6519e04dcfe77a68e4a3669c160e05`.

## Signing and release status
- The successful CI run used a disposable test signing key generated inside GitHub Actions.
- This certificate is **not** the permanent KlassYar signing identity and must not be used for public distribution.
- The user has confirmed that the permanent local signing keys and corresponding GitHub Actions secrets are not present.
- Permanent signing setup is therefore pending. The repository script `scripts/create-two-android-signing-keys.ps1` creates separate local keys for KlassYar and LinguaPlay; it must be run locally by the user.
- Do not create a public production release until the dedicated KlassYar keystore and all four matching GitHub secrets are configured and verified.
- Historical releases exist, including v2.0.1. Before replacing an existing public app, verify certificate continuity against the previously distributed app; a new key may not be able to update an app signed with a different certificate.

## Required evidence before production completion
- Four dedicated KlassYar secrets configured:
  - `KLASSYAR_ANDROID_KEYSTORE_BASE64`
  - `KLASSYAR_ANDROID_STORE_PASSWORD`
  - `KLASSYAR_ANDROID_KEY_ALIAS`
  - `KLASSYAR_ANDROID_KEY_PASSWORD`
- Production build signed with the permanent key.
- Verified package ID, versionName, versionCode, APK certificate SHA-256, and AAB signature.
- Successful production workflow and GitHub Release URL.
