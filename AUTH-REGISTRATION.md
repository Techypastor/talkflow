# TalkFlow — one-time Google + GitHub sign-in registration (browser pack)

Purpose: create the two public OAuth Client IDs that switch on proper
Google account sign-in and GitHub Authorize in TalkFlow. Client IDs are
public identifiers, not secrets. **Never create, copy or ship a client
secret.** Gabriel should not be asked for passwords/tokens in chat;
sign-in happens on Google/GitHub pages in the browser.

App facts (verified from the build/signing key):
- Package: `com.techypastor.talkflow`
- Signing certificate SHA-1: `04:2F:2B:28:36:83:ED:64:9A:55:45:3D:13:50:22:3F:53:29:37:C7`
- Signing certificate SHA-256: `91:70:53:0F:A2:1A:EC:67:4B:C1:39:20:ED:67:F7:22:72:29:69:73:0B:DB:37:8B:E0:03:68:7F:34:54:1B:0B`
- Homepage: `https://github.com/Techypastor/talkflow`
- Google scopes used: `openid`, `email`, `profile`,
  `https://www.googleapis.com/auth/drive.file` (non-sensitive scope;
  only files TalkFlow creates/opens).
- GitHub scope used: `repo` (private `talkflow-backup` repo sync).

## A. GitHub OAuth App (Device Flow) — account Techypastor

**DONE 1 Jan 2027.** Client ID `Ov23liGU7TggVdHtjYnl` inserted in
`SyncEngine.GITHUB_CLIENT_ID`, shipped in TalkFlow v1.6. No secret created/shipped.

1. Sign in to GitHub as **Techypastor** (verify the account shown before
   acting; do not assume a saved login is the right one).
2. Settings → Developer settings → OAuth Apps → **New OAuth App**
   (`https://github.com/settings/applications/new`).
3. Application name: `TalkFlow`
4. Homepage URL: `https://github.com/Techypastor/talkflow`
5. Application description: `TalkFlow — speak anywhere, keep every word
   in your own notebook. Syncs to your private talkflow-backup repo.`
6. Authorization callback URL: `https://github.com/Techypastor/talkflow`
   (required by the form; TalkFlow uses Device Flow, not the callback).
7. Tick **Enable Device Flow**.
8. Register application. Copy the **Client ID** only.
   Do NOT generate/copy a client secret.
9. Return the Client ID to the parent agent. It goes in
   `SyncEngine.GITHUB_CLIENT_ID`, then rebuild + publish.

Expected user flow after that build: Connect GitHub — Authorize →
code shown/copied → github.com/login/device → approve → app finishes
connecting and creates/selects private `talkflow-backup`.

## B. Google Cloud OAuth (Android) — Gabriel's Google account

**PENDING Gabriel's account choice** (which Google account to register under).

Use the Google account Gabriel names for TalkFlow (he has several;
confirm which one before registering — do not assume). Developer
registration account can be his student/personal account; end users
sign in with their own Google accounts once the consent screen is
published.

1. Google Cloud Console (`https://console.cloud.google.com/`) →
   create project **TalkFlow** (or select an existing TalkFlow project
   if one was already made — check first, do not duplicate).
2. APIs & Services → Library → enable **Google Drive API**.
3. APIs & Services → OAuth consent screen:
   - User type: **External**
   - App name: `TalkFlow`
   - User support email: the registration account's email
   - Developer contact email: same
   - Scopes: add `openid`, `email`, `profile`,
     `https://www.googleapis.com/auth/drive.file`
   - Test users: add Gabriel's Google email(s) while in Testing.
   - Publish app when ready (drive.file is non-sensitive; no Google
     verification review should be required for these scopes).
4. APIs & Services → Credentials → Create credentials →
   **OAuth client ID** → Application type: **Android**
   - Name: `TalkFlow Android`
   - Package name: `com.techypastor.talkflow`
   - SHA-1 certificate fingerprint:
     `04:2F:2B:28:36:83:ED:64:9A:55:45:3D:13:50:22:3F:53:29:37:C7`
5. Copy the **Client ID** (ends `.apps.googleusercontent.com`).
   Android clients have no secret to ship.
6. Return the Client ID to the parent agent. Final auth build must:
   - set `SyncEngine.GOOGLE_CLIENT_ID` to it;
   - set `SyncEngine.DRIVE_REDIRECT` to the reversed client ID form
     `com.googleusercontent.apps.<prefix>:/oauth2redirect`
     (prefix = client ID without `.apps.googleusercontent.com`);
   - update the AndroidManifest VIEW intent-filter scheme to
     `com.googleusercontent.apps.<prefix>` with path `/oauth2redirect`
     (Google rejects arbitrary custom schemes for Android clients —
     the current `com.techypastor.talkflow` scheme is a placeholder);
   - rebuild, verify signing/package, publish release.

Expected user flow after that build: Connect Google Drive → Google
sign-in page → choose account → consent (Drive files TalkFlow creates)
→ back in TalkFlow, Account card shows name + email ✓ signed in, backup
folder `TalkFlow` created in My Drive.

## Guardrails

- Verify exact account before registering anything (Gabriel, 31 Dec:
  "Be thinking well"). If Google/GitHub asks for password/2FA, that is
  Gabriel's step via takeover/secure entry — never chat.
- If a TalkFlow project/OAuth app already exists, reuse it and return
  its Client ID; do not create duplicates.
- Client IDs may be shared back to the parent agent (public). Secrets,
  tokens and passwords must not be.
