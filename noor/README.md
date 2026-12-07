# نور · Minimalist Quran — zero-dependency native Android Quran reader

**Status:** Shipped APK build (`v0.1.2`, Android 11+ / API 30+, private repository)
**Stack:** Kotlin · Android Framework Views · Kotlin stdlib · Custom Naskh Kashida Engine · Python Data Validation

## The problem

Most mobile Quran apps ship tens of megabytes of third-party UI toolkits, analytics SDKs, ad networks, or account gates wrapped around a dashboard. When an elderly Arabic reader simply wants to open the Mushaf and read at large text sizes (`16sp`–`80sp`) without distraction, standard Android justification breaks: `JUSTIFICATION_MODE_INTER_WORD` stretches inter-word spaces into uneven rivers around ayah medallions, and naive dark themes flatten colored Tajweed markings.

## What I built

A native Kotlin Android Quran reader (`app.noor.quran`, ~4.2 MB debug APK) built strictly on Android framework `View`s and the Kotlin standard library with **zero third-party runtime dependencies** — even JSON payloads for recitation timestamps and tafseers are parsed by an in-house 151-line RFC-8259 parser (`MiniJson.kt`).

- **Complete offline corpus:** All 114 surahs and 6,236 numbered ayahs (`quran.txt` via Quranpedia / KFGQPC HAFS Uthmanic Script 3.0), 604 page groupings and 30 juz boundaries (`surahs.txt` via Tanzil metadata), offline Sahih International English translation (`translation_en.txt`), and 85,602 non-overlapping Tajweed spans (`tajweed.txt`).
- **Two reading surfaces (`ReaderView.kt`, `SwipePageLayout.kt`):** Traditional 604-page Mushaf layout with fixed running Surah/Juz header and page footer, double Mushaf border, `AyahMarkerSpan` medallions, and RTL finger-following page swipes; plus vertically scrolling Ayah mode with RTL horizontal surah swiping across all 114 surahs.
- **Long-press Ayah Sheet & audio player (`AyahSheetView.kt`, `AudioRepository.kt`, `RecitationPlayer.kt`, `TafsirRepository.kt`):** Bundled offline English translation, 13 on-demand free reciters (12 via Quran.com v4 + QuranicAudio, plus Sheikh **محمد اللحيدان** via CC0 `its3li/quran-word-timings` + `cdn.mp3quran.net`) with atomic whole-surah downloads, millisecond ayah seeking via `MediaPlayer.SEEK_CLOSEST`, `SeekBar` scrubbing, mini player bar, and 7 downloadable Arabic/English tafsirs (`spa5k/tafsir_api` with jsDelivr fallback).
- **8-rule Tajweed & Settings-only appearance (`Tajweed.kt`, `SettingsView.kt`, `AudioIcons.kt`, `MainActivity.kt`):** Hue-matched Light and contrast-lifted Dark Tajweed palettes with an 8-rule circular-dot legend, Settings-only Dark Mode styling all surfaces, dialogs, and System UI bars (`WindowInsetsController` + API 30 compatibility flags), an optional `إبقاء صفحات المصحف بيضاء` toggle keeping Quran pages white while app chrome stays dark, and a `كلمات واضحة` / `أيقونات` control style toggle.

## Screenshots

Captured from the running build on a real Android 11 device (`3e67d9cc`) — not an emulator, not a mockup.

| | |
|---|---|
| ![Page mode with Kashida justification](../screenshots/noor-page-kashida.png) | ![Dark mode Tajweed](../screenshots/noor-tajweed-dark.png) |
| Page mode: fixed Surah/Juz header, `AyahMarkerSpan` medallions, and `KashidaJustifier` Naskh tatweel alignment | Dark mode: contrast-lifted hue-matched 8-rule Tajweed palette |
| ![Ayah sheet audio player](../screenshots/noor-audio-sheet.png) | ![Split dark UI white page](../screenshots/noor-tools-split-theme.png) |
| Long-press Ayah Sheet with Sheikh محمد اللحيدان playback and vector controls | Split theme (`إبقاء صفحات المصحف بيضاء`): dark System UI & tools framing a white Tajweed page |

## Decisions worth reading

**Calligraphic Kashida justification instead of stretched word spaces (`KashidaJustifier.kt`).** Android's `JUSTIFICATION_MODE_INTER_WORD` produced wide gaps after ayah markers. `KashidaJustifier` inserts display-only Naskh tatweel (`U+0640`, capped at 3 per word) at scored connection slots while strictly skipping sacred ligatures (*Lafz al-Jalalah* `الله`/`لله`, *Lam-Alef* `لا`), dagger-alef (`\u0670`), and maddah (`\u0653`), verifying every candidate line width via `Layout.getDesiredWidth`, shifting `AyahSpan` hit-testing offsets cleanly, and leaving `quran.txt` untouched.

**Binary-search `StaticLayout` Auto page fit (`KashidaFit` in `KashidaJustifier.kt`, `ReaderView.schedulePageFit`).** In Auto sizing mode, `KashidaFit` binary-searches font size (`14–40sp`, `0.5sp` steps) and line-spacing multiplier (`0.8–1.4x`, `0.01x` steps) with a `4dp` safety margin so every Mushaf page fills the viewport height without a tiny residual vertical scroll, while `SwipePageLayout` preloads adjacent `currentPage ± 1` views while idle and promotes active pages to hardware layers during drags.

**Zero third-party runtime libraries.** Dropping external UI, HTTP, and JSON dependencies keeps the debug APK around 4.2 MB, guarantees zero analytics or accounts, and restricts `INTERNET` strictly to user-initiated surah recitation and tafseer downloads stored under `filesDir` with Settings deletion controls.

**Scripture integrity checked at asset-build and test time.** `tools/validate_quran.py` checks exact character-concatenation SHA-256 against the upstream Quranpedia KFGQPC dump and Tanzil page/juz boundaries, while `tools/build_extra_assets.py --validate-only` validates all 6,236 translations and 85,602 non-overlapping Tajweed spans.

## Verification

- **11 JVM unit tests** (`QuranTest.kt`) verifying corpus structure (6,236 ayahs / 114 surahs / 604 pages / 30 juz), Basmalah integrity, diacritic-insensitive Arabic search, full English translation coverage, Tajweed span bounds, atomic audio/tafsir downloads, Al-Luhaidan QUL timing parsing, light/dark theme palettes, and `KashidaJustifier` sacred-ligature & span-shift rules.
- **9 Android instrumentation tests** (`NoorUiTest.kt`) executed on a Redmi Note 5A (Android 11 / API 30) exercising tool reveals, Settings persistence, bookmarks, normalized search, RTL finger-following page swipes, ayah-mode surah swipes, long-press Ayah Sheet, Tajweed spans, Dark Mode + split-page mode, and download deletion.
