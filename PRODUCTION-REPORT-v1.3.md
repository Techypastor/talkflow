# TalkFlow v1.3 — generic import + Google Drive cloud

Version: 1.3 (versionCode 4), package `com.techypastor.talkflow`,
41,981,845 bytes, SHA-256
`f6b1e345cac53e0588dc780a72a2064f21004c35e6e29f152bd9c3d85a093f1b`.
Same signing key as v1/v1.1/v1.2; v1+v2+v3 signing verified, zipalign OK,
launchable MainActivity, native code arm64-v8a + armeabi-v7a + x86_64.
Not tested on Gabriel's Galaxy A52 yet.

## Import fixed — no TalkFlow backup needed

Export/Import now accepts, from any notes app:

- **ZIP of Markdown/text** (Writer, Obsidian, Joplin, Bear, Notion…):
  folder architecture preserved exactly, file dates become fixed Created
  (and Edited until edited in TalkFlow), a single shared root folder is
  kept as the wrapper with a trailing " (1)" cleaned, frontmatter
  title/tags/created/modified honoured.
- **Single .md / .txt** file.
- **JSON**: TalkFlow/Glaz backup, or generic `{notes:[…]}` / array of
  `{title, body|content|text, folder|path, created, modified, tags}`.
- ZIP containing `talkflow-backup.json` still restores exactly.

IDs are deterministic from path + date, so importing the same archive
twice merges instead of duplicating. Preview counts/conflicts and
Merge/Replace are unchanged. Safety caps: 20,000 entries, 200 MB
uncompressed. ZIP reading uses the central directory (`ZipFile`), because
real exports (Writer) contain STORED entries with data descriptors that a
streaming reader rejects — found by testing the actual file.

Verified against Gabriel's Writer zip (31 Dec 2026): **415 folders**
(Writer wrapper + 414), **1,424 notes**, max depth 7 below Writer,
dates 26 Sep 2026 05:45 – 31 Dec 2026 19:52 preserved, deterministic
re-import, body fidelity 0 mismatches. A private ready-made import
package was also prepared (`TalkFlow-Writer-Import.zip`); it contains
personal notes and must never be published to GitHub or a public link.

## Google Drive — cloud sign-in, not local folder

Settings → Sync & Backup now leads with **Connect Google Drive**:
sign in with Google in the browser (OAuth 2.0 + PKCE, `drive.file`
scope), TalkFlow creates a **TalkFlow folder in My Drive** and keeps
`talkflow-backup.json` (+ optional encrypted `.enc`) and
`TalkFlow-tree.zip` updated there via the Drive REST API. Restore reads
from the same cloud folder. Refresh token is stored encrypted in the
Android Keystore; no client secret is shipped. The old folder picker
remains only as **Advanced: synced folder (fallback)**.

One-time developer registration still required before the button can
open Google sign-in (same pattern as GitHub Authorize):

1. Google Cloud Console → create/select a project.
2. Enable the Google Drive API.
3. OAuth consent screen: External, app name TalkFlow, scope `drive.file`.
4. Credentials → OAuth client ID → Android: package
   `com.techypastor.talkflow` + signing-certificate SHA-1.
5. Put the Client ID in `SyncEngine.GOOGLE_CLIENT_ID` and rebuild.

Until that Client ID exists, tapping Connect Google Drive explains these
steps plainly instead of opening a local folder picker.

## Still pending (unchanged)

- Moonshine/Whisper Small/Parakeet packs not bundled/downloadable;
  TinyASR works offline, fallback stated in-app.
- GitHub Authorize needs its one-time OAuth App Client ID; Advanced
  token fallback works.
- Galaxy A52 test: install v1.3 over v1.2, import the Writer zip
  directly (Export/Import → Choose file → Merge), check Notebook
  Writer folder counts/dates, bubble keyboard-only, dictate
  inside/outside note.
