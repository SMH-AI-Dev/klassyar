# KlassYar — Verification Report

## Current verification (2026-12-29)
- Repository: https://github.com/SMH-AI-Dev/klassyar
- Android application ID: `com.klassyar.app`.
- CI run: [#52533079614](https://github.com/SMH-AI-Dev/klassyar/actions/runs/52533079614) — **success**.
- Web build, Android preparation, debug APK, disposable-key release APK, and AAB build: passed.
- Disposable APK and AAB signature verification: passed.
- CI artifact: [klassyar-android-ci-test](https://github.com/SMH-AI-Dev/klassyar/actions/runs/52533079614/artifacts/18149746689).
- Artifact SHA-256: `a4e914162fefd869dff7acb0604ce9d1cc6519e04dcfe77a68e4a3669c160e05`.

## Permanent signing identity — locally validated
- User confirmed the local keystore exists and successfully ran `keytool -list -v` using alias `klassyar`.
- Entry type: `PrivateKeyEntry`; RSA 4096-bit; certificate validity: 2026-12-02 through 2054-04-19.
- Expected certificate SHA-256 (normalized): `08C0094B5C2D02302C17014D170E6474E03C30C89091255E9537D616F8DA67D7`.
- This fingerprint is pinned in the production release workflow to prevent publishing with the wrong signing key.
- GitHub Actions secrets have not yet been confirmed configured.

## Production release workflow
- Added [`.github/workflows/release.yml`](https://github.com/SMH-AI-Dev/klassyar/blob/main/.github/workflows/release.yml).
- Trigger: push a tag matching `klassyar-v*`.
- The workflow restores the dedicated keystore from GitHub Actions Secrets, verifies the alias, builds a release APK and AAB, checks both signatures against the pinned certificate fingerprint, and publishes them to a GitHub Release.
- This workflow has been committed but has **not yet been executed**; production release is not yet verified.

## Remaining gates
1. Configure the four dedicated KlassYar Actions secrets:
   - `KLASSYAR_ANDROID_KEYSTORE_BASE64`
   - `KLASSYAR_ANDROID_STORE_PASSWORD`
   - `KLASSYAR_ANDROID_KEY_ALIAS` = `klassyar`
   - `KLASSYAR_ANDROID_KEY_PASSWORD`
2. Confirm whether this certificate matches any previously distributed public KlassYar build before replacing/updating it.
3. Run the release workflow with a deliberate version tag only after the above checks.
4. Verify resulting GitHub Release assets, package ID, versionName/versionCode, and certificate fingerprint.
