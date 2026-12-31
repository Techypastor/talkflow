# TalkFlow v1.1 — production report (31 Dec 2026)

Production native Android app only. The Space is the mockup/reference; this APK is the real app.

- APK: TalkFlow-v1.1.apk, 41,973,653 bytes
- SHA-256: 1e805d7fd79b1d4de89286ffce55f138e24de2ef68b87a72ba08c9d781f0c2cb
- Package: com.techypastor.talkflow, versionCode 2, versionName 1.1, minSdk 26, targetSdk 34
- Signing: same workspace key as v1, v1+v2+v3 verified, zipalign OK
- Native code: arm64-v8a, armeabi-v7a, x86_64; launchable MainActivity; label TalkFlow

## Exact-mockup changes
- Blue/white design all through: mockup light palette and mockup dark blue palette.
- Mockup logo exact: gradient circle white mic app icon all densities; header three ink bars 14/20/11 + TalkFlow centred, hamburger left, gear right.
- Glowing bubble flow button, not solid mic: accent-to-teal gradient, glow, pulse ring, white outline mic at 42%, red while recording. Same in-app Dictate and external Flow bubble; external menu blue/white rounded.
- Plus button: blue outer both themes; light theme white + symbol, dark theme black + symbol.
- Inside a note: plus removed, more text headroom (slimmer top bar, less top/bottom body padding), Dictate glowing mic remains.
- Text tools exact mockup size/positioning: white card radius16, margin 8 top / 10 sides, padding 6, two equal rows of 11, each button height 40 radius10, order B I U S bullet numbered checklist quote code link divider / H1-H6 Aa outdent indent undo redo clear.
- Home TalkScript/Notebook/Search segmented pill, single stats carousel card exact copy, TalkScript cards with overflow menu.
- Notebook file-manager header/toolbar, detailed/list/grid 3-column, divider rows, icon tiles.
- Dictionary/Snippets mini-lists with Add; Style tool cards, style chips, preview, Punctuate & format, Put preview in note, punctuation toggles, Commands.
- Export/Import import-first cards; Settings grouped mockup rows/sections; Engines blue/white cards; bubble size 18-88.
- Editor menu mockup-first: Download .md, Download .txt, Copy note, Export / Import archive, Theme, then retained native tools.

## Honest gaps (unchanged, not faked)
- Moonshine / Whisper Small / Parakeet packs are not bundled/downloadable yet; TinyASR works offline, fallback is stated in-app.
- GitHub one-tap Authorize needs one-time OAuth App Client ID registration; Advanced token fallback works.
- Not tested on Gabriel's Galaxy A52 yet. Play Protect sideload warning may remain; no Play Store per Gabriel's direction.
- Fonts: system sans/serif, not bundled Plus Jakarta/Newsreader, so type is close, not font-exact.
