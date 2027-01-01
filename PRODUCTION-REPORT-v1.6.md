# TalkFlow v1.6 — Production Report

Date: 1 Jan 2027 WAT

## What changed
- GitHub OAuth App "TalkFlow" registered (Device Flow enabled, homepage/callback
  https://github.com/Techypastor/talkflow). Its public Client ID
  `Ov23liGU7TggVdHtjYnl` is inserted in `SyncEngine.GITHUB_CLIENT_ID`.
  A Client ID is public, not a secret. No client secret is shipped in the app.
- **Connect GitHub — Authorize now works**: Settings → Sync & Backup →
  Connect GitHub shows a one-time code (auto-copied), Open GitHub →
  paste code → Authorize TalkFlow → return to TalkFlow; it polls GitHub,
  stores the token Keystore-encrypted, creates/uses the private
  `talkflow-backup` repo, and shows the GitHub name/@login in the Account card.
  Advanced token fallback remains available.
- Includes all v1.5 fixes: imported ZIP folders populate as the only Notebook
  content (seeded/sample removed, imported/self-created preserved, ZIP root
  folder stripped), folder icons blue not gold.

## Google — pending account choice
- Google Drive proper sign-in (`openid email profile` + `drive.file`) code is
  built, but Google Cloud OAuth registration is **pending Gabriel's choice of
  which Google account** to register the TalkFlow project under.
- Until then: Connect Google Drive explains plainly in-app; Advanced synced
  folder fallback (Drive app folder) still backs up to his Google account.
- Next step after account choice: register per AUTH-REGISTRATION.md
  (Drive API, consent External, Android client package
  `com.techypastor.talkflow`, signing SHA-1 in that file), insert
  `SyncEngine.GOOGLE_CLIENT_ID` + reversed-client-ID redirect, rebuild v1.7.

## Build evidence
- APK: `TalkFlow-v1.6.apk`, 41,985,941 bytes
- Package `com.techypastor.talkflow`, versionCode 7, versionName 1.6
- SHA-256 `801107ed21a5ad390343f86acf46ee8ed54346b44a6a9a76841f32af5d8ba930`
- Same workspace signing key as v1–v1.5; apksigner v1+v2+v3 verified
  (--min-sdk-version 21), zipalign OK
- Native code arm64-v8a, armeabi-v7a, x86_64; launchable MainActivity
- Client ID confirmed present in classes.dex
- Not yet tested on Gabriel's Galaxy A52; GitHub authorize flow needs his
  one-time approval tap on GitHub.

## Publish prep (parent/browser)
1. Commit to `Techypastor/talkflow` main: `update.json` (v1.6.0),
   `PRODUCTION-REPORT-v1.6.md`, `README.md`.
2. Publish release `v1.6.0` (Latest) with asset `TalkFlow-v1.6.apk`.
3. Verify direct download:
   `github.com/Techypastor/talkflow/releases/download/v1.6.0/TalkFlow-v1.6.apk`
4. Never upload the private Writer import package.
