# TalkFlow v1.0 — Production Report

Built 31 Dec 2026. Native Android app (NOT a web wrap), after Gabriel approved
"After mockup full scale native production TalkFlow."
Mockup status: the final dictate-behaviour update **had landed** in the Space
source (`moonshine-glaz-flow`) when production started, and production matches
it exactly (see Dictate below). Mockup publish was parent-side pending.

## The APK

- File: `TalkFlow-v1.apk`
- Size: 41,920,405 bytes (40 MB)
- SHA-256: `e54c14eb3874129d7663cf4097fb8481243474f52863d618443ffb5438b4b99d`
- Package: `com.techypastor.talkflow` (new app, installs beside Glaz Flow)
- Version: versionName `1.0`, versionCode `1`
- Min Android: API 26 (Android 8.0). Target: API 34 (Android 14).
- Universal ABIs (CPU types): `arm64-v8a`, `armeabi-v7a`, `x86_64`
- Launchable activity: `com.techypastor.talkflow.MainActivity`, label `TalkFlow`
- Signing: same workspace key as Glaz Flow (certificate CN=TinyASR Test,
  O=Techypastor, C=NG; SHA-256 `9170530f…41b0b`). Consistent for future
  TalkFlow updates: same package + same key + versionCode up = update in
  place, notes kept. **Back this key up; losing it means no more updates.**
- Verified: `apksigner verify` (v2 + v3 true; v1 true at min-sdk 21),
  `zipalign -c` OK, `aapt2 dump badging` checked.
- Permissions: RECORD_AUDIO, INTERNET, ACCESS_NETWORK_STATE,
  RECEIVE_BOOT_COMPLETED, FOREGROUND_SERVICE, POST_NOTIFICATIONS,
  SYSTEM_ALERT_WINDOW. Accessibility service for the bubble.
- **Not tested on a physical phone in this build environment.** Engine,
  models and native libraries are the exact ones from working TinyASR v3 /
  Glaz Flow v2.0 on Gabriel's Galaxy A52 (Android 14). First real test is
  Gabriel's install (checklist below).
- No paywall, no dictation/word limit, no Upgrade/Manage-plan UI anywhere.
  Gabriel is unlimited. No TalkFlow account, no server.
- Launcher icon drawn programmatically (T-wave, gold/navy/blue), no AI
  metadata. No photos/videos in the APK, so nothing else to strip.

## Dictate — exact final mockup behaviour

- Dictate mic is 40px, directly under the gold + (also 40px), persistent on
  all screens inside TalkFlow.
- **Outside a note:** tap opens a brand-new dated note titled
  `Dictation — date·time` in the current folder and dictates there.
- **Inside an existing note:** dictates into that SAME note at the cursor.
  No new note is created.
- **Moonshine Streaming:** live words as spoken, **Stop & keep text**.
  (Pack pending in v1.0 — see Engines. The live code path is built; until
  the pack is hosted/integrated, choosing Moonshine records first with
  TinyASR and the app says so plainly.)
- **TinyASR / Whisper / Parakeet:** record first — note untouched, Recording
  timer + waveform — then **Finish & transcribe** inserts into the same/new
  note.
- **Cancel keeps nothing:** outside-note cancel removes the empty new note;
  inside-note cancel leaves the note unchanged.
- **External Flow bubble over other apps is keyboard-only:** appears with the
  keyboard, goes away when it closes, never shows over TalkFlow itself.
  Movable, position remembered, optional snap to edge, size 18–72px (mic
  always 42% of diameter, even at the 18px dot), opacity 20–100%, hides in
  password/banking fields, snooze 1 hour, long-press menu, double-tap-to-open
  option in Bubble settings (single tap always dictates).

## What is truly working in this APK

- Home default: top tabs TalkScript / Notebook / Search; swipe carousel
  (words spoken, streak, WPM, Unlimited); bottom tabs Home, Dictionary,
  Style, Snippets, Export/Import (last). Bottom tabs removed inside a note.
- TalkScript: all dictations (in-app + bubble) in sequence, title/app/time,
  copy, save-to-note, clear.
- Notebook: infinite nesting folders/notes; clean header (back + current
  title only, NO breadcrumbs); one toolbar row (folder/note toggle, sort
  Date/Alphabetical/Date created/Date modified + direction arrow, search,
  ⋮ Select / View List/Detailed/Grid / Trash Restore-Delete / Settings /
  quick theme System-Light-Dark / How to Use). Detailed list default with
  icon/name/date-time/size-count.
- Gold + central Create dialog: "Create in Home" (or current folder):
  New note, New folder, Voice note, Import audio, CANCEL. Creates in current
  folder.
- Voice note: new note in current folder, simply records (AAC .m4a); on stop,
  name box prefilled with date-and-time, rename+save or discard; saved audio
  playable with progress/seek, Transcribe button beside it. Imported audio
  same player/transcribe. Audio files live in app storage; transcripts sync.
- Writing screen clean: back, title, collapse chevron, ⋮ only; generous
  headroom; folder/Created/Edited/word-count in collapsible details; note
  fills screen top-to-bottom, no bottom tabs. Formatting toolbar max two rows
  at TOP: Bold, Italic, Underline, Strikethrough, bullet/numbered/checklist,
  quote, code, link, divider, H1–H6, case Aa (Sentence/Title/UPPER/lower),
  indent/outdent, undo/redo, clear formatting.
- Created date/time fixed at creation, never changes on edit; Edited separate.
  Sorting alphabetical/date created/date modified. Import/export and merge
  restore preserve Created dates and folder architecture.
- **TinyASR fully bundled and working** (same native libs/models as Glaz Flow
  v2.0): English offline immediately, 37 packs / ~75 languages, other packs
  download once (~30–38 MB) from the TinyASR model host, then offline.
  Record-first dictation + imported-audio transcription + bubble dictation.
- Intelligent punctuation + spelling only (pauses → punctuation, Dictionary
  names fixed, NEVER grammar/word order). Optional filler removal toggle.
  Cleanup levels, backtrack, spoken punctuation/lists kept from Glaz.
  Styles: Official Email, Casual WhatsApp, Social Chunks, Plain Notes,
  Sermon Lines; style per app category for bubble.
- Dictionary (Bible pack + heard=correct + custom vocab + add-from-note),
  Snippets (trigger=expansion, {date}/{time}/{name}), Command Mode /
  Transforms / Notetaker / Ask-this-note offline rules kept from Glaz.
- Settings grouped: Sync & Backup, Speech Engines, Bubble, Style &
  Punctuation, Import & Export, Appearance, About/How to Use, Open Source
  Licences. Hamburger drawer: theme plainly at top, account/stats
  (words/streak/WPM/Unlimited), Settings, How to Use. Themes exactly
  Light/Dark, System default, synced everywhere.
- Autosync free to BOTH Drive + GitHub (Glaz-proven engine, TalkFlow names):
  Drive one-time folder pick via system picker, persisted permission,
  `talkflow-backup.json` + `TalkFlow-tree.zip`; GitHub private
  `talkflow-backup` repo, Markdown tree + snapshot, changed-files-only
  commits. Triggers: ~20s after change, on open if stale (>1h), periodic
  background (~6h job), Sync now; Wi-Fi-only option; newer-Edited-wins merge
  restore, nothing deleted by restore; status pill; disconnect both.
- Import/Export whole archive: ZIP (Markdown tree + JSON), Markdown folder
  tree ZIP, JSON backup; preview counts/conflicts, merge/replace; note export
  MD/TXT/PDF/DOCX/SRT/VTT/JSON/ZIP + copy/share. Export/Import tab + Settings.
- In-app How to Use / About and Open Source Licences (TinyASR Apache-2.0 full
  text from bundled licence file + attribution, Silero VAD MIT, YODAS v3 /
  ESPnet CC BY 3.0 training-data attribution, Moonshine MIT, Whisper MIT,
  Parakeet CC-BY-4.0 NVIDIA attribution; no endorsement implied).
- Update checker: `update.json` on the GitHub repo first, GitHub Releases API
  fallback; notify + download link. Honest message if endpoint not published.
- Permissions minimal with plain reasons in Settings. Voice stays on phone,
  no cloud speech service.

## Architecture / stub pending (honest gaps)

1. **Moonshine / Whisper / Parakeet packs are NOT bundled and NOT
   downloadable in v1.0.** Settings → Speech Engines is real (size /
   languages / licence / best use / Install / Remove / Set active / storage
   total) and active-engine routing is real, but those three model
   files/runtimes are not integrated or hosted yet. Choosing one tells the
   user plainly and falls back to TinyASR record-first. Do not claim these
   packs work until: model hosting chosen (GitHub Release assets or HF),
   runtime integrated (Moonshine streaming / whisper.cpp / Parakeet ONNX
   INT8), chunked Whisper + hallucination controls tested, Parakeet NVIDIA
   attribution shipped with the pack.
2. **GitHub Authorize (OAuth device flow) architecture is built but needs a
   one-time developer registration.** GitHub requires a registered OAuth App
   (or GitHub App) Client ID; credentials were not invented. Until the
   Client ID is put in `SyncEngine.GITHUB_CLIENT_ID`, Connect GitHub explains
   this and offers the Advanced token fallback (hidden, encrypted in Android
   Keystore), which connects the same private `talkflow-backup` repo today.
   One-time developer steps are below.
3. **Update endpoint not yet published.** Checker tries
   `raw.githubusercontent.com/Techypastor/talkflow/main/update.json`, then
   Releases API. Publish `update.json` with the v1.0.0 release (sample in
   docs folder) so future checks are exact.
4. Bubble keyboard detection uses Accessibility windows (input-method window)
   with focused-editable fallback. Some keyboards/apps may behave differently;
   test on the A52 (checklist). Bubble uses Accessibility overlay, so
   SYSTEM_ALERT_WINDOW may not be needed on most phones; permission is
   declared and explained, grant only if Android asks.
5. Audio recordings themselves do not sync (transcripts/notes do), same as
   Glaz. Export ZIP carries notes/transcripts, not audio files.
6. Not tested on a physical phone (see APK section).

## One-time setup for Gabriel (Sir)

1. **Install:** tap `TalkFlow-v1.apk`, allow "install from this source" if
   asked. Android/Play Protect may warn because TalkFlow is not on Play Store
   (Gabriel's choice: GitHub Releases distribution). That sideload warning is
   normal for direct installs. Only install from Gabriel's official GitHub
   release or Drive link. TalkFlow installs beside Glaz Flow; Glaz notes are
   untouched.
2. **Microphone:** allow when first dictating.
3. **Accessibility (bubble):** Settings → Bubble → Enable in Accessibility
   settings → TalkFlow → On. Reason: bubble sees keyboard/text box, types at
   cursor, hides in password/banking fields.
4. **Display over other apps:** only if Android asks (Settings → Permissions
   button opens the right screen).
5. **Drive:** Settings → Sync & Backup → Connect Drive folder → choose Google
   Drive → pick/create a "TalkFlow" folder. Done once; autosync after that.
6. **GitHub:** Settings → Connect GitHub — Authorize. Until the developer
   Client ID is registered (below), use Advanced token once:
   github.com/settings/tokens → classic token, `repo` scope (or fine-grained
   Contents read/write) → paste in Advanced. It is stored encrypted on the
   phone. Never share a token in chat. Private `talkflow-backup` repo is
   created automatically if missing.
7. First open extracts the built-in English model (a few seconds).

## One-time developer registration (GitHub Authorize)

1. GitHub → Settings → Developer settings → OAuth Apps → New OAuth App.
   Name: TalkFlow. Homepage: the repo URL. Authorization callback URL:
   `https://github.com/Techypastor/talkflow` (device flow does not use it,
   but GitHub requires a value).
2. Enable **Device Flow** on the app. Copy the **Client ID** (public, not a
   secret; never put a client secret in the app).
3. Put it in `SyncEngine.GITHUB_CLIENT_ID`, rebuild with versionCode 2,
   release as v1.0.1. Connect GitHub then works with Authorize only, no
   token pasting for normal users.

## Test checklist — Galaxy A52

- [ ] Install beside Glaz Flow; Glaz notes untouched; TalkFlow opens on Home.
- [ ] Nigerian English dictation outside a note → new `Dictation — date·time`
      note in current folder; Recording timer; note untouched while recording;
      Finish & transcribe inserts; Cancel removes the empty new note.
- [ ] Dictate inside an existing sermon note at cursor → same note, no new
      note; Cancel leaves note unchanged.
- [ ] Sermon vocabulary: LikeGod, Aroboinonsen, Melchizedek, John 3:16
      (scripture formatting), long dictation (5+ minutes), noisy room.
- [ ] Voice note record → rename/save → play with progress → Transcribe.
      Import an mp3/m4a → play → Transcribe.
- [ ] Bubble: WhatsApp keyboard open → bubble appears; keyboard closed →
      bubble gone; single tap dictates at cursor; double-tap opens TalkFlow
      (and off setting); drag + snap + position remembered; 18px dot mic
      proportional; opacity; long-press menu/snooze; password/banking hide.
- [ ] Notebook deep nesting, sort modes + direction, view modes, select →
      Trash → Restore/Delete, search, Created never changes after edit.
- [ ] Formatting toolbar two rows; Aa case; undo/redo; details chevron.
- [ ] Dictionary/Snippets/Styles (Official Email greeting+sign-off, Social
      Chunks, Sermon Lines); punctuation-only keeps grammar/word order.
- [ ] Drive folder pick + Sync now + restore merge; GitHub Advanced token +
      private talkflow-backup repo + restore merge; Wi-Fi-only queue.
- [ ] Export ZIP/JSON, import preview merge; note MD/TXT/PDF/DOCX/SRT/VTT.
- [ ] Theme System/Light/Dark from drawer, ⋮, Settings — all in sync.
- [ ] Engines screen honesty: Moonshine/Whisper/Parakeet say pack pending,
      TinyASR fallback works. Update checker message before/after release.

## Publish steps for parent (browser)

1. GitHub repo `Techypastor/talkflow`: update docs from
   `talkflow-developer-docs/` (README, DEVELOPER-BREAKDOWN, SCHEMATICS,
   UPDATES-DISTRIBUTION-PAYWALL, PRODUCTION-REPORT-v1.md, update.json).
2. Create release `v1.0.0`, asset `TalkFlow-v1.apk`, release notes with
   SHA-256 above, install + Play Protect sideload honesty, setup steps.
3. Upload APK + docs to Drive as Gabriel directs; verify direct download.
4. Later (Gabriel's timing): APKPure/Uptodown submission; paywall for other
   users later, Gabriel unlimited. No Play Store.
