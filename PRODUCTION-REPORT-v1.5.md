# TalkFlow v1.5 — production report

Built 1 Jan 2027. Production app only; the Space remains the mockup/reference.
Publish after v1.4 (auth registration) — see parent/browser steps below.

## What Gabriel asked
- "Please ensure the zip folders I added populates as the only content in the notebook"
- "Folder colour blue not gold"

## Changes
- **No seeded/sample Notebook content.** Fresh installs start with an empty
  Notebook. The old seed (Sermons › 2026 Series › LikeGod › Unseen Realm,
  Prayers, Ideas, "Welcome to TalkFlow" note, "Unseen Realm — opening
  thought" sample) is no longer created.
- **Existing installs are cleaned on open** (`Store.removeSeededSample`,
  run inside `repairVisibility`, so it also applies after a sync/import
  merge — an old backup cannot bring the seed back):
  - Seed notes removed only on exact title+body+tags match; an edited
    Welcome/sample note is Gabriel's content now and stays.
  - Seed folder chain removed only when it matches the seed structure
    exactly, is empty once the seed notes are gone, and is not an
    imported (deterministic-id) folder.
  - Seed Prayers/Ideas removed only when top-level, empty, unpinned and
    not imported.
  - Imported Writer content is preserved, including his own same-named
    Prayers/Ideas/Sermons folders (verified: Writer contains nested
    Prayers and Ideas folders). Anything he created or put inside a
    seed folder is kept.
  - Result: the Notebook contains only his imported ZIP folders/notes
    (plus anything he creates himself). No re-import needed.
- **Folder colour blue, not gold.** Folder icons in list/detailed rows and
  grid tiles now use the blue accent on a blue tint in both themes
  (light `#1D5CFF` on `#E3ECFF`, dark `#4D82FF` on `#16294D`), replacing
  gold `#C98A00`/`#F2B705` on cream/brown. How-to-Use copy now says
  "Blue +" to match the blue-outer plus button.

## Build evidence
- `TalkFlow-v1.5.apk` — versionCode 6 / versionName 1.5,
  41,985,941 bytes,
  SHA-256 `dcd1e23915a8c09a8eda7984357ea91e0c6954ed969859a06e028ff28faa043a`
- Package `com.techypastor.talkflow`, minSdk 26 / targetSdk 34, label
  TalkFlow, launchable MainActivity, native code arm64-v8a +
  armeabi-v7a + x86_64.
- Same signing key as v1–v1.4; apksigner v1+v2+v3 verified, zipalign OK.
  Installs over v1.4, notes/settings kept.
- Migration rules simulated against seed + Writer-style data (including
  same-named imported Prayers/Ideas/Sermons): seed removed, imported
  folders/notes preserved.
- Not yet tested on Gabriel's Galaxy A52.

## Honest gaps (unchanged from v1.4)
- Google/GitHub proper sign-in still needs the one-time OAuth Client ID
  registration in `AUTH-REGISTRATION.md`; fallbacks work until then.
- Moonshine/Whisper Small/Parakeet packs not bundled/downloadable yet;
  TinyASR works offline, fallback is stated in-app.

## Publish steps (parent/browser, after v1.4)
1. Publish release `v1.5.0` in `Techypastor/talkflow` with
   `TalkFlow-v1.5.apk`; commit `update.json`,
   `PRODUCTION-REPORT-v1.5.md` and README; verify
   `github.com/Techypastor/talkflow/releases/download/v1.5.0/TalkFlow-v1.5.apk`.
   Never upload the private Writer import package.
2. Gabriel: install v1.5 over v1.4 → Notebook shows only his Writer
   folders/notes (no Welcome/sample, no seed folders), folder icons blue.
   No re-import needed.
