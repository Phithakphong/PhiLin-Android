PhiLin GPS Android V1.0 — prototype source (Java, native Android UI)
Open this folder in Android Studio, JDK 17, install Android SDK 35, sync Gradle 8.9, Build APK. No APK or Gradle wrapper included. Allow precise location. Connect PhiLin Wi-Fi and enable mobile data. Keep app open. Test parked.
Uses existing GPS and session RGB565 multipart endpoints. Search up to 30 Nominatim results by straight-line distance. Public services subject to usage policies; no production SLA. Motorcycle routing is experimental; exclusions are not guaranteed and road signs take priority. No long-route splitting, turn-by-turn voice, background service, full bilingual UI or automatic rerouting yet. Night mode is a simple tint. No Android SDK available here to compile/test.

PhiLinapp 1.8.3 — ECU Library
Native ECU catalog: 107 entries, search, family filter, favorites, recent, per-file details.
Cloud settings: enter your HTTPS Render base URL and PHILIN_API_KEY (key is session-only). Uses GET /v1/file/<sha256>, checks size and SHA-256, saves privately to ECUCache.
Offline catalog is metadata only; firmware files are not bundled. No ECU auto-detection, no automatic pair loading, no flashing or tuning. Compatibility remains unverified. Vehicle photos are not bundled; use authorized images later. Existing app color palette and native dashboard/navigation remain unchanged.
Source only: iOS syntax parsed, no Xcode or Android SDK build/device test performed.
