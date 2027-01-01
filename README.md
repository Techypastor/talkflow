# TalkFlow

**Talk. It types. Your voice stays on your phone.**

TalkFlow is a native Android app by **Gabriel Aroboinonsen (Techypastor)**.
It joins four things in one app:

1. **Dictation in any app** — a movable Flow bubble (mic icon) that types where your cursor is.
2. **A notebook** — infinite folders inside folders, with notes and voice notes.
3. **Speech engines you can choose** — small and fast, or bigger and more accurate.
4. **Your own backup** — autosync to your Google Drive and your GitHub. No TalkFlow server.

> Status (31 Dec 2026): **TalkFlow v1.0 production APK is built** (native Android,
> not a web wrap). Package `com.techypastor.talkflow`, versionCode 1, installs
> beside its sister app **Glaz Flow v2.0** (`com.techypastor.glaz`).
> Distribution is GitHub Releases (no Play Store). See `PRODUCTION-REPORT-v1.md`
> for what is truly working, honest gaps, setup steps and the phone test checklist.

## Simple words first (industry terms explained)

| Term | Simple meaning |
|---|---|
| Native Android app | Built for Android itself. Fast, full access to mic, bubble, files. |
| Web wrap | A website put inside an app shell. TalkFlow is **not** this. |
| APK | The install file for Android, like `.exe` on Windows. |
| Speech engine / ASR | The part that turns voice into text. ASR = Automatic Speech Recognition. |
| On-device / offline | Works on the phone. No internet, voice does not leave the phone. |
| Accessibility service | Android permission that lets TalkFlow see the text box you tapped and type into it. |
| Overlay / display over other apps | Permission for the bubble to float above WhatsApp, Gmail, etc. |
| Paywall | The point where free use stops and payment is asked. |
| Sideload | Installing an APK directly, not from Play Store. |
| Signing key | The developer's private stamp on the app. Same stamp = update. Different stamp = Android refuses. |
| versionCode | A number Android uses to know "this is newer". Must go up every release. |
| OAuth | "Authorize" button login. You approve on GitHub/Google; app never sees your password. |

## What TalkFlow does

### Home
- Bottom tabs: **Home · Dictionary · Style · Snippets · Export/Import**.
- Home top tabs: **TalkScript · Notebook · Search**.
- **TalkScript** = every dictation, in order, with title, app it was spoken in, and time.
- **Notebook** = infinite folders and notes nesting, clean navigation: back arrow plus the current folder name only — no breadcrumbs.
- **Search** = notes, folders and transcripts, showing full folder path.
- Swipe cards on Home: words spoken · speaking streak · words per minute (WPM) · Unlimited.
- Gold **+** button opens the central **Create** box: New note · New folder · Voice note · Import audio · Cancel. Inside a folder it says "Create in [folder name]".

### Voice note
- Opens a new note **inside the folder you are in** and records.
- When you stop, a name box appears with date-and-time name. Change it, save.
- Saved audio note can be **played back**, with a **Transcribe** button beside it.

### Dates you can trust
- Every notebook, folder and note shows **Created** date/time. It never changes.
- **Edited** date/time shows separately and updates when you edit.
- Sort by: Alphabetical · Date modified · Date created.

### Dictate (inside TalkFlow)
- Gold **+** (40px) with the **Dictate mic (40px) directly under it**, persistent on all screens.
- **Outside a note:** tap Dictate → brand-new dated **"Dictation — date·time"** note in the current folder.
- **Inside a note:** Dictate goes into that **same note** at the cursor. No new note.
- **Moonshine Streaming:** live words as you speak, **Stop & keep text** (pack pending in v1.0, see Engines).
- **TinyASR / Whisper / Parakeet:** record first (note untouched, Recording timer), then **Finish & transcribe**.
- **Cancel keeps nothing:** new-note cancel removes the empty note; inside-note cancel leaves the note unchanged.

### Flow bubble (over other apps, keyboard-only)
- Mic icon bubble floats over other apps. **Drag it anywhere**; position is remembered.
- Size from normal down to an **18px dot**; mic icon shrinks in exact proportion.
- Opacity (see-through) slider 20–100%.
- Visibility choices: **only when keyboard is open** (recommended), always show,
  only in chosen apps, manual show/hide, snooze. Hides in password/banking fields.
- Tap bubble → speak → text appears at your cursor. If an app refuses, text goes to clipboard + TalkScript history.

### Writing help (your words stay your words)
- **Intelligent punctuation and spelling only** — commas, full stops, question marks,
  apostrophes from your pauses; spelling fixed, including your Dictionary names.
  It does **not** correct grammar, word order, or sentence structure.
- **Styles** = punctuation choice + formatting choice:
  Official Email · Casual WhatsApp · Social Chunks (short lines, breathing space) ·
  Plain Notes · Sermon Lines.
- **Dictionary** (names it must spell right) and **Snippets** (short trigger → full text).
- Cleanup levels and command mode from Glaz Flow carry over.

### Speech engines (choose, download only what you want)
One app. Engines are **optional packs**. Only one engine runs per dictation (saves battery/RAM).

| Engine | Size | Languages | Licence | Best for |
|---|---|---|---|---|
| TinyASR (default, built in) | ~30–38 MB per language | ~75 | Apache 2.0 | Small phones, many languages |
| Moonshine Streaming | medium pack | ~10 | MIT (streaming models) | Live English, words appear as you speak |
| Whisper Small | ~466 MB | ~99 | MIT | Broad languages, slower |
| Parakeet TDT 0.6B v3 | ~615 MB | 25 European | CC-BY-4.0 (credit NVIDIA) | Best accuracy, heavy |

### Sync and backup (free, your accounts)
- **Google Drive**: connect once, pick a folder, autosync. Restore on a new phone.
- **GitHub**: tap **Connect GitHub → Authorize TalkFlow** on GitHub → connected.
  No token pasting for normal users (token stays under Advanced).
  Notes sync as Markdown files mirroring your folders, in a private repo.
- Autosync: seconds after a change, on app open, in background, and **Sync now**.
- Import/export whole archive as **ZIP / Markdown / JSON**, keeping folder
  architecture and Created dates. Preview counts and conflicts before merge/replace.

### Themes and navigation
- Two themes only: **Light** and **Dark**, **System default** (follows phone).
- Back arrow top-left on every sub-screen and phone Back / edge-swipe work. No breadcrumbs — clean screens, current title only.
- A text note fills the whole screen between the top navigation bar and the persistent bottom tabs.
- Settings holds everything: Sync & Backup · Speech Engines · Bubble
  (visibility, position, size, opacity) · Style & Punctuation · Import & Export.

## How to Use

### Folder and notes navigation
1. Open TalkFlow — **Home** is the default screen.
2. Tap **Notebook** (top tab) to see your folders and notes.
3. Tap a folder to go inside it. Folders nest infinitely — folder inside folder inside folder.
4. Tap the gold **+** to create inside the folder you are in: **New note · New folder · Voice note · Import audio**.
5. Use the **back arrow** (or phone Back / edge-swipe) to step back out. Screens stay clean: current folder or note title only, no breadcrumbs.
6. Sort with the sort button (Date · Alphabetical · Date created · Date modified) and flip order with the arrow beside it. Search sits on the same toolbar row.

### The three-dot menu (⋮)
Tap the vertical **⋮** at the right end of the Notebook toolbar:

- **Select** — tick several folders/notes at once, then move them to Trash together.
- **View** — choose how the list looks:
  - **List** — compact rows, name only.
  - **Detailed list** (default) — icon, name, date/time and size/count on each row.
  - **Grid** — tiles.
- **Trash** — deleted folders/notes wait here. **Restore** brings them back; **Delete** removes them for good.
- **Settings** — opens Settings: Sync & Backup · Speech Engines · Bubble · Style & Punctuation · Import & Export · About / How to Use.
7. **Search** (top tab) finds notes, folders and transcripts everywhere.
8. Opening a text note fills the screen between the top bar and the bottom tabs, so you write with maximum room.

### Texting by voice (dictation)
1. In any app (WhatsApp, Gmail, X, Substack…), tap the **Flow bubble** once and speak. Text appears at your cursor.
2. **Double-tap** the bubble to open TalkFlow straight (on/off option in Settings → Bubble; single-tap dictation works either way).
3. **Drag** the bubble anywhere; **long-press** for its menu (Open TalkFlow, Dictate, Bubble settings, Snooze).
4. Every dictation also lands in **TalkScript**, in order, with title, app and time.
5. Pick a **Style** (Official Email, Casual WhatsApp, Social Chunks, Plain Notes, Sermon Lines). TalkFlow adds intelligent punctuation and correct spelling only — it never corrects your grammar or rewrites your sentences.
6. Add names to **Dictionary** so they spell right; save repeated text as **Snippets**.

### Markdown
- Markdown is plain text with simple marks (`#` heading, `**bold**`, `-` list) that any app can open. Your notes are never locked inside TalkFlow.
- Export one note or the **whole archive** as Markdown (`.md` files mirroring your folder tree), ZIP, or JSON from the **Export/Import** tab.
- Import a ZIP / Markdown folder / JSON archive and TalkFlow places everything back accurately, keeping folder architecture and Created dates.
- GitHub sync stores notes as Markdown files, so your backup is readable even without TalkFlow.

### Speech engines
- **TinyASR** is built in and default: smallest, ~75 languages, works offline.
- Optional packs in Settings → Speech Engines: **Moonshine** (live English), **Whisper Small** (broad languages), **Parakeet** (best accuracy, heavy). **Honest v1.0 status: those three packs are not bundled/downloadable yet** (hosting/integration pending); the Engines screen and routing are built, dictation falls back to TinyASR and says so. One engine runs per dictation.
- All engines run **on the phone**. No dictation limit, nothing behind a paywall for the owner.

### Settings and About
- Everything lives in **Settings**: Sync & Backup · Speech Engines · Bubble · Style & Punctuation · Import & Export · About / How to Use.
- **About TalkFlow** in the app explains the app, privacy, engines and licences in simple words. This README is the same guide on GitHub.

## Privacy in one line
Voice is processed **on the phone**. No TalkFlow account. No TalkFlow server.
Sync goes only to **your** Drive and **your** GitHub, only if you connect them.

## Documents in this pack
- `DEVELOPER-BREAKDOWN.md` — full technical breakdown: language, tools, permissions, data, security.
- `SCHEMATICS.md` — diagrams: app map, dictation flow, sync flow, update flow, paywall flow.
- `UPDATES-DISTRIBUTION-PAYWALL.md` — how updates work outside Play Store, APKPure/APKMirror/Uptodown/F-Droid, and paywall design.
- `PRODUCTION-REPORT-v1.md` — v1.0 build evidence, honest gaps, setup steps, Galaxy A52 test checklist.
- `update.json` — update-checker file published with each GitHub release.

## About
TalkFlow is built for one job: speak anywhere, get clean text, and keep every word
organised in your own notebook — offline, unlimited, on your phone.

Owner: Gabriel Aroboinonsen — Techypastor. TalkFlow name and branding are his.
Speech engines keep their own licences (see breakdown); no engine maker endorses TalkFlow.


## v1.1 exact-mockup production update
See PRODUCTION-REPORT-v1.1.md. Production app only; Space remains mockup/reference.

## v1.2 heading dropdown update
See PRODUCTION-REPORT-v1.2.md. Heading tools are one H dropdown with H1-H6 choices, not six separate buttons. Production app only; Space remains mockup/reference.

## v1.4 import + account update
See PRODUCTION-REPORT-v1.4.md and AUTH-REGISTRATION.md. ZIP root folder is stripped on import, imported folders show at Notebook top level, Settings shows a proper Google/GitHub Account card.

## v1.5 notebook-only-your-content update
See PRODUCTION-REPORT-v1.5.md. Imported ZIP folders populate as the only Notebook content: seeded/sample folders and notes are removed and no longer created; imported/self-created content is preserved. Folder icons are blue, not gold.

## v1.6 GitHub Authorize update
See PRODUCTION-REPORT-v1.6.md. GitHub OAuth App "TalkFlow" registered with Device Flow; public Client ID inserted in the app, so Connect GitHub — Authorize works with a one-time code, no token pasting. Google Drive proper sign-in registration pending Gabriel's account choice.
