# TalkFlow — Developer Breakdown

Simple communication, industry terms explained. Written 31 Dec 2026.
Status: **v1.0 production built 31 Dec 2026** (`com.techypastor.talkflow`, versionCode 1). See PRODUCTION-REPORT-v1.md.
Sister production app: Glaz Flow v2.0 (`com.techypastor.glaz`).

---

## 1. What kind of app

- **Native Android app.** Not a web wrap, not a website in a shell.
- Reason: bubble over other apps, Accessibility typing, offline speech
  engines, and file sync all need real Android access.
- The Space mockup is a web preview only, for approval before production.
  (Standing rule: mockup first, production after Gabriel approves.)

## 2. Language and tools (production plan)

| Layer | Choice | Simple meaning |
|---|---|---|
| App language | **Java** (same as Glaz Flow) or Kotlin | Code Android understands directly. Glaz Flow is Java; reuse keeps cost low. |
| UI | Android Views (native screens) | Buttons, lists, dialogs built with Android parts. |
| Speech engines | Native libraries (C/C++/Rust) inside the app | Fast voice-to-text on the phone chip. |
| TinyASR | Rust library + `.tzf` language packs | Default engine, English built in. |
| Moonshine | Native Android library, streaming | Words appear while speaking. |
| Whisper Small | whisper.cpp (C++) | Optional big pack. |
| Parakeet | ONNX / LiteRT INT8 model | Optional accuracy pack. INT8 = shrunk numbers, smaller/faster. |
| Build tools | JDK + Android SDK, `aapt2`, `zipalign`, `apksigner` | Compile, pack, align, and sign the APK. |
| Min Android | API 26 (Android 8.0) | Same floor as Glaz Flow. |
| Target Android | API 34+ (Android 14), raise yearly | Google expects recent target even outside Play Store for new phones. |
| CPU types (ABIs) | arm64-v8a, armeabi-v7a, x86_64 | One universal APK works on almost every phone. |
| Data storage | JSON file + Markdown files on phone | Simple, portable, no locked database. |
| Secrets storage | Android Keystore (AES-GCM) | Tokens encrypted by the phone itself. |

No paid APIs. No cloud speech. No TalkFlow server to pay for.

## 3. App identity

- App name: **TalkFlow**
- Package name (permanent ID): **`com.techypastor.talkflow`** (locked in v1.0).
  **Warning:** package name can never change after users install.
  New package = new app, old notes do not update across.
- versionName: what users see, e.g. `1.0`, `1.1`, `2.0`.
- versionCode: hidden number, must increase every release (1, 2, 3…).
  Android refuses an "update" with same or lower versionCode.
- Signing key: one private key file (`.jks`/`.keystore`) + passwords.
  **Back it up in two safe places. Lose it = can never update the app again.**
  Same key + same package = update in place, notes kept (proven Glaz v1.0→v1.1→v2.0).

## 4. Permissions (everything TalkFlow asks, and why)

| Permission | Why | When asked |
|---|---|---|
| `RECORD_AUDIO` (microphone) | Hear dictation and voice notes | First dictation |
| Accessibility service (`BIND_ACCESSIBILITY_SERVICE`) | See focused text box, type at cursor, detect keyboard | One-time setup in Settings |
| Display over other apps (`SYSTEM_ALERT_WINDOW`) | Float the bubble above other apps | One-time setup, if Android asks |
| `INTERNET` | Download engine packs, Drive/GitHub sync, update check | At install (normal permission) |
| `ACCESS_NETWORK_STATE` | Know Wi-Fi vs mobile data (Wi-Fi-only sync option) | At install |
| `FOREGROUND_SERVICE` + notification | Keep bubble/recording alive on Android 14 | When bubble/recording runs |
| `POST_NOTIFICATIONS` | "Sync done / update ready" notices | Optional, user can refuse |
| `RECEIVE_BOOT_COMPLETED` | Restart autosync after phone restart | At install |
| File picker (Storage Access Framework) | Import/export ZIP/MD/JSON, pick Drive folder | Only when user taps import/export/connect |

Rules:
- Ask each permission **at the moment of need**, with one plain sentence why.
- Never ask contacts, location, SMS, call log. TalkFlow does not need them.
- Accessibility is powerful: explain clearly, hide bubble in password/banking,
  never read screen content beyond the focused text field.

## 5. Screens map

```
Bottom tabs:  Home | Dictionary | Style | Snippets | Export/Import
Home top:     TalkScript | Notebook | Search        (+ gold Create button)
Settings:     Sync & Backup
              Speech Engines
              Bubble (visibility · position · size · opacity)
              Style & Punctuation
              Import & Export
              Open Source Licences
              About / version / Check for update
```

- Home swipe cards: words · streak · WPM · Unlimited (later: plan status).
- Create box (central dialog): New note · New folder · Voice note · Import audio.
- Notebook: infinite nesting, breadcrumbs, pin/rename/move/delete,
  Created (fixed) + Edited shown, sort alphabetical / modified / created.
- Voice note: record in current folder → stop → name box → save →
  playback + Transcribe button beside it.

## 6. Data model (simple)

```
Notebook
 └─ Folder (infinite nesting)
     ├─ Folder …
     └─ Note { id, title, body, tags, pinned,
               createdAt (never changes), editedAt,
               audioFile? , transcript? }
TalkScript entry { id, title, text, appName, createdAt, engineUsed }
Dictionary entry { heard → correct }
Snippet { trigger → expansion, {date} {time} {name} }
Settings { theme, bubble size/opacity/position/visibility,
           style, punctuation on/off, active engine, sync status }
```

- Created date/time is written once at creation and **never edited**,
  including on import (archive carries original Created).
- Export ZIP = Markdown folder tree + JSON full data + audio notes.
- Import shows preview (counts, folders, conflicts) → Merge or Replace.

## 7. Speech engines in detail

Only **one engine runs at a time**. Packs download on Wi-Fi by choice;
nothing big is forced. Storage screen shows pack sizes, Install/Remove/Set active.

- **TinyASR** — default, built in. ~30–38 MB per language, ~75 languages,
  Apache 2.0. English offline from first open.
- **Moonshine Streaming** — optional. Best live English; MIT for streaming
  models. Avoid legacy non-English Moonshine models (non-commercial licence)
  in a paid app.
- **Whisper Small** — optional ~466 MB, ~99 languages, MIT.
  Chunked (not true streaming); needs silence controls so it does not invent words.
- **Parakeet TDT 0.6B v3** — optional ~615 MB, 25 European languages,
  CC-BY-4.0 (must credit NVIDIA). Best accuracy; heavy RAM/battery,
  warn before download, test on Galaxy A52 class phones.

Test rule before release: Nigerian English, sermon vocabulary, names,
background noise, long dictation, low battery, small RAM phone.

## 8. Writing layer (on top of any engine)

- Intelligent punctuation + spelling only. Grammar untouched.
- Styles: Official Email · Casual WhatsApp · Social Chunks · Plain Notes · Sermon Lines.
- Dictionary + Snippets applied after transcription.
- Cleanup levels, Backtrack ("scratch that"), command mode, transforms
  carry over from Glaz Flow (offline rules, honestly labelled, no cloud AI claim).

## 9. Sync design

- **Drive**: user picks folder once (file picker). App keeps
  `talkflow-backup.json` (full restore) + Markdown tree ZIP updated.
  Optional passphrase encryption (AES-GCM) for the snapshot.
- **GitHub**: OAuth "Authorize TalkFlow" flow (normal users).
  App creates/selects **private** repo `talkflow-backup`, syncs Markdown
  mirroring folders + JSON. Token fallback under Advanced only.
  Developer one-time job: register TalkFlow as GitHub OAuth/GitHub App.
- Triggers: ~20s after change, on open if stale, background ~6h, Sync now.
- Restore merges: newer edit wins, restore never deletes phone data.
- Wi-Fi-only option. Status pill: Synced / Setup needed / Sync issue.

## 10. Security and privacy

- Voice never leaves phone. No account. No analytics by default.
- Tokens in Android Keystore, masked in UI, never in chat/email.
- Bubble hidden in password/banking fields; snooze and manual hide.
- Release build only (no debug), signed v1+v2+v3, zipaligned, verified
  with `apksigner` + `aapt2` badging before every release.
- Privacy policy page required even outside Play Store (stores ask for it):
  what is collected (nothing by default), permissions and why, sync explained.

## 11. Licences (must ship in app: Settings → Open Source Licences)

- TinyASR code + models: **Apache 2.0** — commercial sale allowed, closed
  source allowed, include licence + attribution + modification notice.
- Silero VAD: **MIT** — include copyright + licence.
- YODAS v3 / ESPnet training data: **CC BY 3.0** attribution.
- Moonshine streaming: **MIT**. Whisper: **MIT**.
- Parakeet: **CC-BY-4.0** — credit NVIDIA.
- No trademark use: never imply Telegram, Wispr, NVIDIA, OpenAI or Moonshine
  endorses TalkFlow. TalkFlow branding must stay distinct from Wispr Flow.

## 12. Known honest limits

- Sideloaded APK + Accessibility = Google Play Protect may warn
  "app not safe / install anyway". Proper signing and clear install guide
  reduce fear; only Play Store distribution fully removes the warning.
  Gabriel's decision: **no Play Store** — so design for trust outside it.
- Some apps refuse Accessibility insert → clipboard + history fallback.
- Keyboard detection varies by keyboard/app → focused text field is fallback.
- Big engine packs need storage, RAM, battery. Always warn with size first.


---

## Production reality v1.0 (31 Dec 2026)

- Built from the Glaz Flow Java base, new package, reusing TinyASR native
  libs/models, Store, VoiceEngine, Exporter, SyncEngine, FlowText/History.
  New: TalkFlow shell (Home/TalkScript/Notebook/Search, bottom tabs, drawer),
  exact Dictate behaviour, voice-note player, Trash, Engines screen,
  Bubble settings, Help/Licences, update checker, GitHub device-flow code.
- TinyASR bundled/working. Moonshine/Whisper/Parakeet: pack architecture
  only in v1.0, not bundled/downloadable, app says so and falls back.
- GitHub Authorize: device-flow code built; needs one-time OAuth App
  Client ID registration (`SyncEngine.GITHUB_CLIENT_ID`). Advanced token
  fallback works today. Never ship a client secret.
- Signing: same workspace key as Glaz Flow, v2+v3 verified, zipalign OK,
  universal ABIs, minSdk 26, targetSdk 34. Back the key up.
- Not tested on a physical phone in the build environment; Galaxy A52
  checklist in PRODUCTION-REPORT-v1.md.
