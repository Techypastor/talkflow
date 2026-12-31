# TalkFlow

**Talk. It types. Your voice stays on your phone.**

TalkFlow is a planned native Android app by **Gabriel Aroboinonsen (Techypastor)**.
It joins four things in one app:

1. **Dictation in any app** — a movable Flow bubble (mic icon) that types where your cursor is.
2. **A notebook** — infinite folders inside folders, with notes and voice notes.
3. **Speech engines you can choose** — small and fast, or bigger and more accurate.
4. **Your own backup** — autosync to your Google Drive and your GitHub. No TalkFlow server.

> Status (31 Dec 2026): TalkFlow is at **mockup stage** (interactive Space preview).
> The working production app today is its sister app **Glaz Flow v2.0**
> (package `com.techypastor.glaz`, TinyASR engine, bubble, notes, Drive + GitHub sync).
> TalkFlow production will be a **native Android app**, not a web wrap.
> The mockup is only a preview you tap through in a browser.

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
- **Notebook** = infinite folders and notes nesting, breadcrumbs (path) at top.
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

### Flow bubble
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
- Back arrow top-left on every sub-screen, breadcrumbs, and phone Back / edge-swipe work.
- Settings holds everything: Sync & Backup · Speech Engines · Bubble
  (visibility, position, size, opacity) · Style & Punctuation · Import & Export.

## Privacy in one line
Voice is processed **on the phone**. No TalkFlow account. No TalkFlow server.
Sync goes only to **your** Drive and **your** GitHub, only if you connect them.

## Documents in this pack
- `DEVELOPER-BREAKDOWN.md` — full technical breakdown: language, tools, permissions, data, security.
- `SCHEMATICS.md` — diagrams: app map, dictation flow, sync flow, update flow, paywall flow.
- `UPDATES-DISTRIBUTION-PAYWALL.md` — how updates work outside Play Store, APKPure/APKMirror/Uptodown/F-Droid, and paywall design.

## Owner
Gabriel Aroboinonsen — Techypastor. TalkFlow name and branding are his.
Speech engines keep their own licences (see breakdown); no engine maker endorses TalkFlow.
