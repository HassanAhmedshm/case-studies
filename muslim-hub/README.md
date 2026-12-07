# Muslim Hub — offline-first bilingual Islamic companion

**Status:** Shipped APK build (`v1.0.2`, Android 8.0+ / API 26+, private repository; Adhan CDN hosted separately via `muslim-hub-adhans`)
**Stack:** Kotlin · Jetpack Compose · Material 3 · DataStore · WorkManager · `com.batoulapps.adhan` · OkHttp · Home-Screen Widgets

## The problem

Most daily Islamic utility apps fail on real devices in quiet, frustrating ways: prayer alarms silently vanish after a reboot or timezone change, Adhan audio either inflates the APK to tens of megabytes or breaks offline, and Qiblah compasses jump wildly across `0°`/`360°` or break when the phone is tilted upright.

## What I built

A bilingual (Arabic and English) Islamic companion app (`com.muslimhub.app`) organized around five core screens (`MuslimHubApp.kt`): Prayer Times (`HomeScreen`), Azkar & Duas (`AzkarListScreen` / `AzkarDetailScreen`), Hadith (`HadithListScreen` / `HadithDetailScreen`), Qiblah Compass (`QiblahScreen`), and Digital Tasbih (`TasbihScreen`), plus Settings, City Picker, and an on-demand Adhan Library.

- **Offline astronomical prayer engine (`PrayerTimeCalculator.kt`, `WorldCities.kt`, `LocationHelper.kt`):** Calculates Fajr, Sunrise, Dhuhr, Asr, Maghrib, and Isha offline using `com.batoulapps.adhan:adhan` across 12 calculation methods (Egyptian, Umm al-Qura, MWL, North America, Karachi, Dubai, Qatar, Kuwait, Singapore, Moonsighting, Turkey, Tehran), Shafi/Hanafi Asr, 3 high-latitude rules, per-prayer offsets, Hijri calendar dates (`HijrahDate`), and Qibla bearing.
- **Boot-resilient exact alarms & quiet-hour Dhikr reminders (`PrayerAlarmScheduler.kt`, `PrayerAlarmReceiver.kt`, `BootAndTimeReceiver.kt`, `DhikrReminderScheduler.kt`, `DhikrReminderWorker.kt`):** Schedules exact prayer alarms, pre-prayer reminders, and midnight rollover refreshes via `AlarmManager`, plus periodic WorkManager Dhikr notifications that skip configurable quiet hours (including overnight windows such as `22:00–06:00`).
- **Curated Adhan playback & CDN library (`AdhanCatalog.kt`, `AdhanDownloadManager.kt`, `AdhanPlaybackService.kt`):** Foreground `MediaPlayer` service with `AudioAttributes.USAGE_ALARM`, `AudioFocusRequest` handling, and hardware volume-button dismissal. Ships 3 bundled offline fallback `.m4a` tracks (`adhan_makkah.m4a`, `adhan_fajr_makkah.m4a`, `adhan_gentle_chime.m4a`) paired with an on-demand 42-track CDN library (`muslim-hub-adhans`, 26.3 MB total).
- **Sensor-driven Qiblah compass (`CompassSensorManager.kt`):** Combines `TYPE_ROTATION_VECTOR` (with accelerometer + magnetometer fallback), `GeomagneticField` true-north magnetic declination compensation, display-rotation and upright-hold axis remapping, and circular sin/cos low-pass smoothing.
- **Offline Azkar, Duas, Hadith, Tasbih & Tajweed (`AzkarRepository.kt`, `HadithRepository.kt`, `HadeethEncApiClient.kt`, `TasbihRepository.kt`, `TajweedRenderer.kt`):** Bundles `azkar.json` (132 chapters of Hisn al-Muslim with embedded Uthmanic Quran passages), `duas.json` (curated Qur'an & Sunnah occasions), and `hadiths.json` (7 categories with bilingual explanations), plus live `HadeethEnc` search/browsing with offline bookmark caching, 8-rule `TajweedRenderer` matching Noor's light/dark palettes, and **3 Android home-screen widgets** (`PrayerTimesWidgetProvider` with compact/full responsive layouts, `RandomHadithWidgetProvider`, `RandomDhikrWidgetProvider`) updated via `WidgetUpdater`.

## Decisions worth reading

**Pre-normalize and decouple the Adhan library from the APK.** Shipping 42 Adhan recordings inside the app binary would add over 26 MB to every install. Pre-processing all 42 tracks via `ffmpeg` (`-vn -map_metadata -1`, `loudnorm=I=-16:TP=-1.5:LRA=11`, mono AAC `24 kbps / 32 kHz`, `+faststart`) into a standalone CDN repository keeps the base APK lean while `AdhanCatalog.resolvePlaybackSource` deterministically falls back to bundled raw audio whenever a selected remote track isn't cached locally.

**Smooth compass bearings in vector space, not degrees.** Averaging scalar azimuth angles causes sharp needle flips across `359° → 0°`. `CompassSensorManager` applies exponential smoothing separately to `sin(θ)` and `cos(θ)` before reconstructing the angle with `atan2`, remaps coordinate axes for display orientation and upright holds (`abs(rotMatrix[8]) < 0.25f`), and adds `GeomagneticField` declination so the Qiblah needle tracks true north.

**Treat boot, timezone, and manual clock changes as one reschedule path.** `BootAndTimeReceiver` synchronously triggers `PrayerAlarmScheduler.scheduleNext`, `DhikrReminderScheduler.syncWithSettings`, and `WidgetUpdater.updateAll` so alarms, reminders, and home-screen widgets never drift silently across reboots or travel.

## Verification

- **16 JVM unit tests** across 4 suites: `PrayerTimeCalculatorTest` (3), `TajweedAndAccessibilityMathTest` (7), `AssetsIntegrityTest` (3 — validating all 132 Hisn al-Muslim chapters, Duas collection, and Hadith catalog), and `HadeethEncParsingTest` (3).
