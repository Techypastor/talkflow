---
title: TalkFlow — Speak anywhere. Keep every word.
description: TalkFlow is a private Android dictation and notebook app by Gabriel Aroboinonsen (Techypastor). Speech is transcribed on your phone, with optional backup to your own Google Drive and GitHub.
permalink: /
---

<link rel="icon" href="assets/talkflow-icon.png">
<link rel="stylesheet" href="assets/style.css">

<header>
  <div class="wrap nav">
    <a class="brand" href="./"><img src="assets/talkflow-icon.png" alt="TalkFlow icon">TalkFlow</a>
    <nav aria-label="Main navigation">
      <a href="#features">Features</a>
      <a href="#google">Google sign-in</a>
      <a href="privacy/">Privacy Policy</a>
      <a href="terms/">Terms</a>
      <a href="mailto:techypastor@gmail.com">Support</a>
    </nav>
  </div>
</header>

<main>
  <div class="wrap hero">
    <div>
      <div class="eyebrow">Android dictation + notebook</div>
      <h1>Speak anywhere.<br>Keep every word.</h1>
      <p class="lead">TalkFlow turns your voice into clean text inside its own notebook and, when you choose, into text fields in other Android apps. Transcription runs on your phone. There is no TalkFlow server collecting your voice or notes.</p>
      <div class="actions">
        <a class="button" href="#google">How Google sign-in works</a>
        <a class="button secondary" href="privacy/">Read the Privacy Policy</a>
      </div>
    </div>
    <aside class="phone" aria-label="TalkFlow summary">
      <div class="bubble" aria-hidden="true">🎙</div>
      <p><strong>Your voice stays on your phone.</strong></p>
      <p>Choose an on-device speech engine, dictate into a note or another app, organise everything in nested folders, and export in open formats.</p>
      <div class="mini">Optional backup goes only to accounts you connect: your Google Drive and your GitHub.</div>
    </aside>
  </div>

  <section class="soft" id="features">
    <div class="wrap">
      <div class="eyebrow">What TalkFlow does</div>
      <h2>Dictation without giving away your notebook</h2>
      <p class="muted">TalkFlow is developed by Gabriel Aroboinonsen, also known as Techypastor.</p>
      <div class="grid">
        <article class="card"><div class="icon" aria-hidden="true">🎙️</div><h3>On-device speech</h3><p>TinyASR is built in for offline dictation. Optional Moonshine, Whisper Small and Parakeet packs can be downloaded once and then used offline on the phone.</p></article>
        <article class="card"><div class="icon" aria-hidden="true">🗂️</div><h3>Notebook and folders</h3><p>Create notes and folders with unlimited nesting, search everything, import existing Markdown or ZIP archives, and export notes as Markdown, text, PDF, DOCX, JSON and other open formats.</p></article>
        <article class="card"><div class="icon" aria-hidden="true">✨</div><h3>Clean, natural text</h3><p>TalkFlow adds intelligent punctuation and spelling while preserving your words and sentence structure. Styles help format dictation for email, WhatsApp, social posts, notes and sermons.</p></article>
        <article class="card"><div class="icon" aria-hidden="true">🫧</div><h3>Flow bubble</h3><p>With your permission, a movable bubble can appear when a keyboard is open in another app so dictated text can be inserted where you are typing. It is designed to hide in password and banking contexts.</p></article>
        <article class="card"><div class="icon" aria-hidden="true">☁️</div><h3>Your own backup</h3><p>Connect Google Drive for backup and restore in a TalkFlow folder in your own Drive. GitHub is available as an optional second backup in your private repository.</p></article>
        <article class="card"><div class="icon" aria-hidden="true">🔒</div><h3>No TalkFlow account server</h3><p>TalkFlow does not create a separate password or operate a server for your notes. Your phone communicates directly with Google or GitHub only when you connect those services.</p></article>
      </div>
    </div>
  </section>

  <section id="google">
    <div class="wrap split">
      <div>
        <div class="eyebrow">Google sign-in and Drive backup</div>
        <h2>Why TalkFlow asks for Google access</h2>
        <p>Google sign-in is optional. It identifies the account you choose and lets TalkFlow back up and restore your notebook in that account's Google Drive.</p>
        <ul class="checklist">
          <li><strong>Name, email address and profile picture:</strong> shown in TalkFlow so you can confirm which Google account is connected.</li>
          <li><strong>Google Drive file access (<code>drive.file</code>):</strong> used only for files TalkFlow creates or that you specifically use with TalkFlow, such as its backup files in the TalkFlow folder.</li>
          <li><strong>No broad Drive access:</strong> TalkFlow does not request permission to read all files in your Drive.</li>
          <li><strong>Your backup stays yours:</strong> it is stored in your Drive, not in a TalkFlow-owned Drive or server.</li>
        </ul>
        <p>You can log out in TalkFlow. Logging out removes the local Google connection from the app; it does not delete your notes or the backup already stored in your Drive. You can also revoke TalkFlow's access from your Google Account permissions page.</p>
      </div>
      <div class="notice">
        <h3>Privacy in plain words</h3>
        <p>TalkFlow does not sell personal data, show advertising, or use Google user data for advertising, profiling or training artificial-intelligence models.</p>
        <p>Read the full <a href="privacy/">TalkFlow Privacy Policy</a> for exactly what is accessed, used, stored, shared and deleted.</p>
        <p>Questions: <a href="mailto:techypastor@gmail.com">techypastor@gmail.com</a></p>
      </div>
    </div>
  </section>

  <section class="soft">
    <div class="wrap split">
      <div>
        <div class="eyebrow">Availability</div>
        <h2>Private Android build</h2>
        <p>TalkFlow is currently distributed privately by the developer rather than through Google Play. This public page exists so users and Google can verify the app's identity, purpose, privacy practices and terms before sign-in.</p>
      </div>
      <div>
        <h3>Developer</h3>
        <p>Gabriel Aroboinonsen (Techypastor)<br>Support: <a href="mailto:techypastor@gmail.com">techypastor@gmail.com</a></p>
        <p><a href="privacy/">Privacy Policy</a> · <a href="terms/">Terms of Service</a></p>
      </div>
    </div>
  </section>
</main>

<footer>
  <div class="wrap foot">
    <span>© 2027 Gabriel Aroboinonsen (Techypastor). TalkFlow.</span>
    <nav aria-label="Footer navigation"><a href="./">Home</a><a href="privacy/">Privacy Policy</a><a href="terms/">Terms of Service</a><a href="mailto:techypastor@gmail.com">Support</a></nav>
  </div>
</footer>
