# TalkFlow — Updates, Distribution, Paywall

Gabriel's decisions: **no Play Store**, simple communication,
paywall later for other users, Gabriel himself always unlimited.

---

## 1. How updates work (the developer routine)

Every update follows the same safe routine:

1. Fix/add features in code. Test on a real phone (Galaxy A52 class).
2. Raise **versionCode** by 1 (e.g. 3 → 4) and set **versionName** (e.g. 1.1).
3. Build **release** APK (never debug), sign with the **same signing key**.
4. Verify: `apksigner verify`, `zipalign -c`, `aapt2 dump badging`
   (name, version, permissions, CPU types). Record SHA-256 checksum.
5. Upload APK to **GitHub Releases** (tag `v1.1`) with release notes.
6. Update the **update info file** (small JSON, see below).
7. Submit same APK to APKPure / Uptodown (they re-check each version).
8. Announce: WhatsApp Channel, LikeGod Letters, socials, with install guide link.

Golden rules:
- Same package name + same signing key + higher versionCode = clean update,
  notes and settings kept. Break any one and users must uninstall (data risk).
- Never reuse a versionCode. Never ship a debug build.
- Keep every release APK + checksum archived. Users may need rollback.

### In-app update checker (build this into TalkFlow)

App checks a small file on GitHub, e.g. `update.json`:

```json
{
  "versionCode": 4,
  "versionName": "1.1",
  "apkUrl": "https://github.com/Techypastor/talkflow/releases/download/v1.1/TalkFlow-v1.1.apk",
  "notes": "Bubble dot size, faster Moonshine, bug fixes.",
  "sha256": "…checksum of the APK…",
  "minAndroid": 26,
  "forceUpdate": false
}
```

Flow: app opens → checks file (once a day max) → if newer, shows
"TalkFlow 1.1 is ready" → Download → verify checksum → Android install screen.
User always taps install themselves (Android rule outside Play Store).
`forceUpdate: true` only for serious security fixes.

## 2. Distribution outside Play Store

| Place | Cost | How it works | Notes |
|---|---|---|---|
| **GitHub Releases** | Free | Upload APK, direct download link | Main home. Proven with Glaz Flow. |
| **Own download page** | Free (GitHub Pages) | Simple page: what it is, screenshots, install steps, checksum | Builds trust, explains Play Protect warning honestly. |
| **APKPure** | Free submit | Developer account, upload APK + listing | Popular; they scan and list. |
| **Uptodown** | Free submit | Developer console, upload APK | Good reach, clean pages. |
| **APKMirror** | Free, strict | Manual review, signature must match | Harder for new apps; try after reputation grows. |
| **F-Droid** | Free, strictest | Open-source only, builds from source | Only if Gabriel opens TalkFlow source. Skip for paid closed app. |
| Direct WhatsApp/Telegram file | Free | Send APK file | Works, but no update path. Always send download page link too. |

Play Protect warning ("app not safe, install anyway"):
- Cause: APK from outside Play Store + Accessibility permission.
- Reduce fear: proper release signing, same key every time, checksum on
  download page, clear 4-step install guide with screenshots, privacy policy,
  no strange permissions, consistent developer name (Techypastor).
- Cannot be fully removed without Play Store. Say so honestly in the guide;
  users who trust Gabriel will tap "Install anyway" once, updates after that
  are smoother.

## 3. Paywall design (for other users, later)

Gabriel's phone: **owner licence, unlimited forever, no paywall.**
For the public, choose one simple model (decide before production):

**Option A — Free + Pro unlock (recommended)**
- Free: TinyASR engine, bubble, notebook, basic styles, Drive sync.
- Pro (one-time payment): Moonshine/Parakeet packs, all styles,
  GitHub sync, import/export archive, priority updates.
- Simple to explain, no monthly fear, fits Nigerian market.

**Option B — Free trial → subscription**
- 14 days full, then monthly/yearly. More income over time, more support work,
  payment failures to handle.

**Option C — Paid download only**
- Pay before download (payment page → private download link).
- Simplest tech, weakest reach, piracy easiest (APK can be shared).

### How payment works without Play Store
- Payment link (e.g. Paystack / Flutterwave for Nigeria, card + transfer),
  or Gumroad / Lemon Squeezy for global buyers.
- After payment, buyer gets a **licence key** (code) by email/WhatsApp.
- In app: Settings → Enter licence key → unlock stored on phone,
  included in backup so a new phone restores Pro.
- Licence check must work **offline** after activation (signed key check
  inside app). No server needed for Option A.
- Stores (APKPure/Uptodown) list the free APK; they do not collect payment.
  Paywall lives **inside the app**, that is allowed.

### Paywall rules
- Never lock user's own notes/data behind paywall. Export always free.
- Never cut dictation mid-sentence. Limit checks happen before starting.
- Price, what unlocks, and refund terms shown plainly on paywall screen.
- Engine licences allow selling (Apache/MIT/CC-BY with credit — see breakdown).

## 4. Release checklist (copy for every version)

- [ ] Features tested on real phone, Nigerian English + noise + long dictation
- [ ] versionCode raised, versionName set, release notes written simply
- [ ] Release APK signed same key, apksigner + zipalign + badging verified
- [ ] SHA-256 recorded, APK archived with source tag
- [ ] GitHub Release published, direct download tested logged-out
- [ ] update.json updated (version, link, notes, checksum)
- [ ] APKPure / Uptodown submitted
- [ ] Download page + install guide still accurate
- [ ] Announced with click-to-copy link
- [ ] Old version kept available for rollback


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
