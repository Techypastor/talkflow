# TalkFlow — Schematics

Diagrams in plain text. Read top to bottom, arrows show flow.

## 1. Whole app at a glance

```
                        ┌─────────────────────────┐
                        │        TALKFLOW         │
                        │   native Android app    │
                        └───────────┬─────────────┘
        ┌───────────────┬───────────┼───────────────┬────────────────┐
        ▼               ▼           ▼               ▼                ▼
   FLOW BUBBLE      NOTEBOOK    TALKSCRIPT      WRITING LAYER     SETTINGS
   mic over apps    infinite    every           punctuation/      sync, engines,
   drag, 18px dot   folders +   dictation       spelling,         bubble, style,
   keyboard-only    notes +     in order        styles,           import/export,
                    voice notes                 dictionary,       licences
                                                snippets
        │               │           │               │
        └───────┬───────┴─────┬─────┴───────────────┘
                ▼             ▼
        SPEECH ENGINES    YOUR BACKUP
        TinyASR (built)   Google Drive (your folder)
        Moonshine (pack)  GitHub (your private repo)
        Whisper (pack)    ZIP / MD / JSON archive
        Parakeet (pack)
```

## 2. Dictation flow (bubble in another app)

```
User taps text box in WhatsApp/Gmail/…
        │
Keyboard opens ──► bubble appears (if keyboard-only mode)
        │
User taps bubble (mic) ──► recording starts, waveform shows
        │
Speech engine (chosen one) turns voice → raw text ON PHONE
        │
Writing layer: punctuation + spelling → dictionary → snippets → style
        │
Text inserted at cursor ──► saved to TalkScript history
        │                         (title, app, time, engine)
        └─ If app refuses insert ──► clipboard + history, user pastes
Keyboard closes ──► bubble disappears
```

## 3. Voice note flow

```
Notebook folder ──► + ──► Create box ──► Voice note
        │
New note opens IN THAT FOLDER, recording starts
        │
User stops ──► name box (date-and-time name prefilled)
        │
Rename ──► Save ──► audio note in folder
        │
   [▶ Play]  [Transcribe]  ← buttons beside the note
        │
Transcribe ──► text added to note (Created date unchanged, Edited updates)
```

## 4. Notebook data shape

```
Notebook
 └─ Sermons                         Created: fixed · Edited: shown
     └─ 2026 Series
         └─ LikeGod
             └─ Week 1
                 ├─ Note (text)
                 ├─ Voice note (audio + transcript)
                 └─ Folder … (infinite)
Sort: Alphabetical | Date modified | Date created
```

## 5. Sync flow

```
Change on phone
   │  (~20 seconds, or on open, or background, or Sync now)
   ├──────────────► Google Drive folder (user picked)
   │                 talkflow-backup.json + Markdown tree ZIP
   └──────────────► GitHub private repo (user authorized)
                     notes/…/Title-id.md  (folders mirrored)
Restore: download ──► merge ──► newer edit wins ──► nothing deleted
```

## 6. GitHub connect flow (simple for users)

```
Settings → Sync & Backup → [Connect GitHub]
        │
GitHub opens in browser ──► user taps [Authorize TalkFlow]
        │
Returns to app connected ──► private repo created/selected
        │
First sync runs ──► status: ✓ Synced
(Advanced only: paste token by hand. Normal users never see this.)
```

## 7. Update flow (outside Play Store)

```
Developer builds new APK (same package, same signing key, versionCode +1)
        │
Upload to GitHub Releases (+ APKPure / Uptodown / own page)
        │
Update info file (JSON) updated: version, download link, notes, checksum
        │
App checks on open / Settings → Check for update
        │
"TalkFlow 1.1 is ready" ──► user taps Download ──► Android install screen
        │
Install over old app ──► notes, settings, sync all kept
```

## 8. Paywall flow (future, for other users)

```
Free user ──► uses free plan (limits set by Gabriel)
        │
Taps locked feature / hits limit ──► paywall screen (price, what unlocks)
        │
Pays (payment link / licence key) ──► unlock stored on phone + backup
        │
Pro features on. Gabriel's own phone: owner licence, always unlimited.
```

## 9. Permission setup flow (first run)

```
Welcome ──► 1. Microphone [Allow]
          ──► 2. Bubble: Accessibility [Open settings → TalkFlow → On]
          ──► 3. Display over other apps [Allow] (if Android asks)
          ──► 4. Optional: Connect Drive / GitHub (skip allowed)
          ──► Home. Bubble appears when keyboard opens.
```


---

## Production reality v1.0 (31 Dec 2026)

TalkFlow v1.0 APK is built (native, `com.techypastor.talkflow`, versionCode 1).
Dictate matches the final mockup exactly: 40px mic under gold +, outside note =
new dated "Dictation — date·time" note in current folder, inside note = same
note at cursor; Moonshine live + Stop & keep (pack pending); TinyASR/Whisper/
Parakeet record-first + Finish & transcribe; cancel keeps nothing; external
bubble keyboard-only. TinyASR bundled/working; Moonshine/Whisper/Parakeet packs
pending hosting/integration. GitHub Authorize device flow built, needs one-time
OAuth App Client ID; Advanced token fallback works. Updates via GitHub Releases
+ `update.json`; no Play Store; Play Protect sideload warning is normal.
Full evidence: `PRODUCTION-REPORT-v1.md`.
