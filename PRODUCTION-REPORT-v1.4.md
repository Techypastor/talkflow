# TalkFlow v1.4 — import folders visible, ZIP root stripped, proper account

Version: 1.4 (versionCode 5), package `com.techypastor.talkflow`,
41,981,845 bytes, SHA-256
`389d9ca75644e52fa84aeadb62b3b582565aa981341fc7f16fc59f0b0dc7dd7c`.
Same signing key as v1–v1.3; v1+v2+v3 signing verified by build script,
zipalign OK, launchable MainActivity, native code arm64-v8a +
armeabi-v7a + x86_64. Not yet tested on Gabriel's Galaxy A52.

Gabriel's report (1 Jan 2027, screenshots 2:17–2:18am): "App is buggy.
Imported folders not showing. When you import zip, don't add the root
name folder of the entire zip. Address the issue of attached image.
Add proper authentication with Google so I have a proper account."
The screenshots showed the Connect Google Drive / Connect GitHub
developer-registration dialogs.

## Import fixed

- **ZIP root stripped.** A single shared root folder in the ZIP
  (e.g. `Writer (1)/`) is no longer added. Its subfolders and notes
  land at the top of the Notebook. Verified against Gabriel's Writer
  zip: **414 folders, 1,424 notes, 14 top-level folders**
  (WORK & PROJECTS, PERSONAL, LIVING FAITH CHURCH, RESEARCH STUDY,
  SONG LYRICS, …) **+ 30 root notes** — no Writer wrapper.
- **Existing v1.3 import repaired on first open:** a pinned top-level
  `Writer` / `Writer (n)` wrapper is unwrapped (children and notes move
  to top level), orphan folders/notes (missing parent) move to top
  level, duplicate ids keep the newer copy. So Gabriel does not need to
  re-import; installing v1.4 over v1.3 should reveal the folders.
- **After Merge/Replace the app lands in Notebook top level with folder
  view forced on** (previously it stayed on Export/Import, and a saved
  notes-only toggle hid folders).
- **Re-import does not duplicate:** same title + Created + body moves to
  the new stripped folder instead of creating a second copy.
- **Big-library rendering capped** at 250 rows with "Show more" (drawing
  1,424 note rows at once froze the screen — part of "buggy").
- Import save is now verified; a failed save reports failure instead of
  silently losing the import.

## Proper account (Google + GitHub)

- Settings → Sync & Backup now has an **Account card**: Google name +
  email "✓ signed in" (or plain "not signed in yet" guidance), GitHub
  name + @login "✓ connected".
- Google sign-in now requests `openid email profile` +
  `drive.file` and fetches the proper account profile
  (name/email/picture) from Google userinfo; Drive backup lives in the
  user's own Drive. No extra TalkFlow password, no TalkFlow server.
- GitHub setup stores account name/login/avatar from `/user`.
- The developer-registration dialogs in Gabriel's screenshots are gone
  from the user face; copy now says sign-in is being switched on and
  the working fallback (Drive folder / GitHub token) is offered plainly.

## Still needs one-time registration (browser, parent route)

Proper Google/GitHub sign-in cannot open until OAuth Client IDs exist.
They cannot be invented and a generic subagent cannot operate the
browser/sign-in. Exact click-by-click registration pack, with package
name and signing SHA-1, is in `AUTH-REGISTRATION.md`. After registration:

1. Put the Google Android Client ID in `SyncEngine.GOOGLE_CLIENT_ID`
   and set the manifest redirect scheme to the reversed client ID
   (`com.googleusercontent.apps.<id-prefix>:/oauth2redirect`) +
   `SyncEngine.DRIVE_REDIRECT` to match; rebuild.
2. Put the GitHub OAuth App Client ID (Device Flow enabled) in
   `SyncEngine.GITHUB_CLIENT_ID`; rebuild. No secret is ever shipped.
3. Publish that build as the next release; Gabriel taps Connect Google
   Drive / Connect GitHub — Authorize and signs in properly.

Until then the fallbacks in the screenshots already work: Drive folder
connected ✓ (backups go to his Google account via the Drive app) and
GitHub Advanced token.

## Publish steps (parent/browser)

Publish release `v1.4.0` in `Techypastor/talkflow` with
`TalkFlow-v1.4.apk`, commit `update.json`, this report and
`AUTH-REGISTRATION.md`, verify
`github.com/Techypastor/talkflow/releases/download/v1.4.0/TalkFlow-v1.4.apk`.
Never upload the private Writer import package.
