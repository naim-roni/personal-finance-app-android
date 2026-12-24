# Personal Finance App — Android (APK)

Android WebView wrapper for Naim Roni's Personal Finance App, which lives as a
Muse space (`personal-finance-app`). This APK does **not** re-implement the
finance logic — it opens the same web app inside a WebView, so balances,
transactions, debts and offline-entry queue stay exactly the same.

## WebView URL

```
https://muse.ai/s/personal-finance-app-su6xgxxqlr2xpxu/dMLzlLbplxmk7SIkJ5V7kKJHUsS-jBLZGXbcblzTq0c
```

That is the space's public share link. Note: it shows a copy of an earlier
version until the space is synced/published from Muse, and it may ask for a
Muse sign-in first. If the share link is re-synced in Muse, the APK picks the
new version up automatically — no rebuild needed.

## Build (GitHub Actions)

Push to `main` and the `build-apk` workflow builds a **debug APK**
(`app-debug.apk`, signed with the debug keystore — fine for sideloading, NOT a
Play Store release). Download it from the workflow run's Artifacts.

## Install on the phone

1. Download `app-debug.apk` to the phone.
2. Tap it, allow "Install unknown apps" for the browser/files app if asked.
3. Open "Personal Finance App" — it loads the web app above.

## Limitations

- Needs internet on first load (and for syncing); offline entry depends on the
  web app's own offline cache/queue.
- Debug-signed, not a Play Store release.
- The web app may require Muse sign-in the first time.
