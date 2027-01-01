---
title: TalkFlow Privacy Policy
description: How TalkFlow accesses, uses, stores, shares and deletes Google user data and other information.
permalink: /privacy/
---

<link rel="icon" href="../assets/talkflow-icon.png">
<link rel="stylesheet" href="../assets/style.css">

<header>
  <div class="wrap nav">
    <a class="brand" href="../"><img src="../assets/talkflow-icon.png" alt="TalkFlow icon">TalkFlow</a>
    <nav aria-label="Main navigation"><a href="../">Home</a><a href="../terms/">Terms</a><a href="mailto:techypastor@gmail.com">Support</a></nav>
  </div>
</header>

<main class="doc" markdown="1">

# TalkFlow Privacy Policy

<div class="meta"><strong>Effective date:</strong> 1 January 2027<br>
<strong>Developer:</strong> Gabriel Aroboinonsen (Techypastor)<br>
<strong>Contact:</strong> <a href="mailto:techypastor@gmail.com">techypastor@gmail.com</a></div>

TalkFlow is an Android dictation and notebook application. This Privacy Policy explains what information TalkFlow accesses, why it accesses it, where it is stored, when it is shared, how long it is kept and how you can delete it or withdraw permission.

<div class="callout"><strong>The short version:</strong> speech transcription happens on your phone. TalkFlow has no server for your voice, notes or account. Google sign-in and backup are optional. If you connect Google, your backup is stored in your own Google Drive. TalkFlow does not sell personal data, show advertising, or use Google user data for advertising, profiling or training artificial-intelligence models.</div>

## 1. Information TalkFlow processes on your phone

### Voice recordings and transcripts

When you dictate or record a voice note, TalkFlow uses the microphone only after you start recording or dictation and grant Android microphone permission. The selected speech-recognition engine processes the audio on your phone and produces text.

TalkFlow does not send your voice recordings to a TalkFlow server for transcription. Voice-note audio and transcripts remain in TalkFlow's storage on your phone unless you export, share or back them up using a feature you choose.

### Notes, folders and imported files

TalkFlow stores the notes, folders, titles, tags, dates, settings, dictionary entries, snippets, dictation history and other content you create or import. This information is stored locally on your phone unless you export it or connect a backup service.

If you import a ZIP, Markdown, text, JSON or audio file, TalkFlow reads the file you select so it can add or transcribe its contents. It does not upload that file to a TalkFlow server.

### Accessibility and overlay permissions

TalkFlow's optional Flow bubble uses Android Accessibility and display-over-other-apps permissions, only if you enable them. These permissions let TalkFlow detect when a keyboard or text field is active, show the bubble, and insert dictated text into the field you selected.

TalkFlow is designed to hide the bubble in password and banking contexts. Accessibility information is used on the phone to operate the bubble and text insertion. TalkFlow does not send the contents of other apps to a TalkFlow server.

You can disable these permissions at any time in Android Settings. The notebook and in-app dictation can still be used without the external bubble.

### Notifications and background sync

If you allow notifications and enable autosync, TalkFlow may show sync or recording status and run background jobs to back up changes to services you connected. Notification content is generated on your phone.

## 2. Google user data TalkFlow accesses

Google sign-in is optional. TalkFlow works as a local notebook without it. If you choose **Sign up with Google**, **Sign in with Google**, or **Sign in with Google — connect Drive**, Android and Google show the account and consent screens. TalkFlow never receives or stores your Google password.

With your consent, TalkFlow requests only these Google permissions:

| Google permission | Data accessed | Why TalkFlow uses it |
|---|---|---|
| `userinfo.email` | Your Google account email address | To identify and display the connected account and confirm where backup will go. |
| `userinfo.profile` | Your basic profile information, such as name and profile picture | To display the connected account in TalkFlow. |
| `https://www.googleapis.com/auth/drive.file` | Google Drive files TalkFlow creates or files you specifically use with TalkFlow | To create and update TalkFlow backup files, find them again, and restore them at your request. |

TalkFlow does **not** request broad permission to read, edit or delete all files in your Google Drive. The `drive.file` permission is limited to files TalkFlow creates or that you specifically open or use with TalkFlow.

## 3. How TalkFlow uses Google Drive

When Google Drive backup is connected, TalkFlow may create a folder named **TalkFlow** in your My Drive. It may store files such as:

- `talkflow-backup.json` or an encrypted equivalent, containing a restore snapshot of folders, notes and related TalkFlow data; and
- `TalkFlow-tree.zip`, containing an exported folder tree.

TalkFlow accesses those files to synchronise changes, check backup status and restore your notebook when you ask it to. The backup belongs to your Google account and is governed by your Google Drive settings and Google's terms and privacy policy.

TalkFlow does not copy your Drive backup to a TalkFlow-owned Drive, server or database.

## 4. Google API Limited Use disclosure

TalkFlow's use and transfer to any other app of information received from Google APIs will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

In particular, TalkFlow:

- uses Google user data only to provide or improve the user-facing Google sign-in, Drive backup and restore features described in this policy;
- does not sell Google user data;
- does not use Google user data for advertising, personalised advertising, retargeting, credit decisions, lending decisions or determining eligibility for employment, housing, insurance or similar services;
- does not use Google user data to train, improve or develop generalised artificial-intelligence or machine-learning models;
- does not allow humans to read Google user data except where you give explicit consent for a specific support purpose, where necessary for security or to comply with applicable law, or where the data has been aggregated and anonymised for internal operations permitted by Google policy; and
- does not transfer Google user data to third parties except as necessary to provide the features you request, comply with law, protect against fraud or security threats, or as part of a merger, acquisition or sale of assets with appropriate notice and consent where required.

## 5. GitHub backup

GitHub connection is optional and separate from Google sign-in. If you connect GitHub, TalkFlow may access your GitHub account name and username and create or use a private repository, normally named `talkflow-backup`, to store Markdown copies of notes and a restore snapshot.

Your GitHub authorisation token is stored on your phone using Android Keystore-backed encryption. TalkFlow sends backup data directly from your phone to GitHub. It does not send your GitHub token or repository contents to a TalkFlow server.

You can disconnect GitHub in TalkFlow and revoke TalkFlow's authorisation in your GitHub settings. Disconnecting does not automatically delete the repository or its history; you control deletion in GitHub.

## 6. Speech-engine and language-pack downloads

TinyASR English support is included with TalkFlow. If you choose to download additional TinyASR language packs or optional Moonshine, Whisper Small or Parakeet packs, TalkFlow downloads model files from Hugging Face. If that download fails, TalkFlow may try the official sherpa-onnx GitHub release mirror.

These downloads request model files; they do not upload your voice, notes or Google data. The download services may receive ordinary network information needed to deliver the files, such as your IP address, device or app request information and the file requested, under their own privacy policies.

Downloaded models are stored in TalkFlow's private app storage and then run on your phone.

## 7. Information TalkFlow does not collect

TalkFlow does not operate a user-account server and does not collect your notes or recordings for the developer. TalkFlow does not include advertising or sell personal data.

TalkFlow does not ask for your Google or GitHub password. Sign-in and authorisation happen through Google or GitHub.

## 8. Sharing

TalkFlow shares information only when necessary for a feature you choose, for example:

- sending backup files to your Google Drive after you connect Google;
- sending backup files to your GitHub repository after you connect GitHub;
- downloading speech models from Hugging Face or GitHub after you choose a pack;
- exporting or sharing a note through another app or service you select; or
- inserting dictated text into another app at your direction.

TalkFlow may disclose information if required by law or to protect rights, safety and security, but the developer does not hold your local notes or Drive backup and therefore ordinarily cannot produce them.

## 9. Storage, retention and security

Local notes, settings, downloaded models and account connection information remain on your phone until you delete them, clear TalkFlow's app data, or uninstall TalkFlow, subject to Android backup settings and any copies you exported.

Google and GitHub authorisation tokens are stored on the phone using Android Keystore-backed encryption. Access tokens are renewed through Google or GitHub when needed for connected backup.

Backups in Google Drive remain until you delete them from Drive or Google deletes them under your account settings. Backups and commit history in GitHub remain until you delete them from GitHub.

No method of electronic storage is completely secure. Protect your phone, Google account and GitHub account with strong passwords, screen lock and two-factor authentication where available.

## 10. Logging out, revoking access and deleting data

### Log out of Google in TalkFlow

Use **Log out** in TalkFlow's Account or Sync & Backup settings. TalkFlow attempts to revoke the Google grant, removes local Google tokens and profile information, and stops Drive sync. Logging out does not delete notes on your phone or backups already in your Google Drive.

### Revoke Google access

You can also remove TalkFlow's access from your [Google Account third-party access settings](https://myaccount.google.com/permissions). After revocation, TalkFlow cannot access your Google profile or Drive backup files unless you sign in and consent again.

### Delete local data

Delete individual notes and folders in TalkFlow, clear the app's storage in Android Settings, or uninstall TalkFlow. Before doing so, export or back up anything you want to keep.

### Delete cloud backups

Delete the TalkFlow folder and backup files from your Google Drive, including from Drive trash if you want permanent deletion. Delete the `talkflow-backup` repository or its contents in GitHub if you no longer want that backup.

### Request help

For privacy questions or deletion help, contact [techypastor@gmail.com](mailto:techypastor@gmail.com). Because TalkFlow has no server copy of your notes, the developer cannot delete local, Drive or GitHub copies for you, but can explain the steps.

## 11. Children

TalkFlow is a general productivity app and is not directed to children under 13. If you believe a child has provided personal information through a support message, contact the developer so it can be reviewed and deleted where appropriate.

## 12. International processing

Your phone may communicate with Google, GitHub or Hugging Face services in countries other than your own when you use connected backup or download a model. Those providers process network and account information under their own policies and applicable law.

## 13. Changes to this policy

This policy may be updated when TalkFlow's features or data practices change. The effective date at the top will be revised. Material changes to how Google user data is used will be disclosed in this policy and, where required, through renewed consent or in-app notice.

## 14. Contact

Gabriel Aroboinonsen (Techypastor)  
Email: [techypastor@gmail.com](mailto:techypastor@gmail.com)  
Homepage: [TalkFlow](../)

</main>

<footer>
  <div class="wrap foot">
    <span>© 2027 Gabriel Aroboinonsen (Techypastor). TalkFlow.</span>
    <nav aria-label="Footer navigation"><a href="../">Home</a><a href="./">Privacy Policy</a><a href="../terms/">Terms of Service</a><a href="mailto:techypastor@gmail.com">Support</a></nav>
  </div>
</footer>
