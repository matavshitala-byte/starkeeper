# Starkeeper
A small 3D game: walk around a tiny planet, collect 12 star shards, dodge shadow wisps. 4 planets. Keyboard or touch.

`index.html` is fully offline (three.js r128 is built in), so it can also be wrapped into an Android APK with Capacitor.

## Put it online
1. Create a new GitHub repo and upload everything here (keep the `.github` folder).
2. Settings > Pages > Source: **GitHub Actions**.
3. Push to `main`. Your game appears at `https://<username>.github.io/<repo>/`.

## Get the Android APK
The **Build Android APK** workflow runs on every push (or manually: Actions tab > Build Android APK > Run workflow).
When it finishes (a few minutes), open the run and download `starkeeper-apk` under Artifacts. Unzip it, copy `app-debug.apk` to your phone and install it (allow "install unknown apps" when asked).
This is a debug APK for personal use, not for the Play Store.
