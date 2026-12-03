# Lit (Literotica Android app): unofficial 2.2 fix

The official Literotica Android app ("Lit") hasn't been updated in years. On current phones, logging in fails with **"username is empty"**, and features that need a login (favorites, voting) don't work either. This is a small patched build, 2.2, that fixes that. It also stops Google Play Protect's "built for an older version of Android" warning.

This is an unofficial, personal fix. It is not from Literotica.

## Starting point

- **App:** Lit 2.1.1 (from `lite-v2.1-r18-rc5.apk`), package `com.literotica.android`.
- **Built for:** Android 8.1 (targetSdk 27).
- **Symptoms:**
  - Login always failed with "username is empty", even with the username filled in.
  - Anything that sends data to the site (favorites, voting, etc.) failed as well.
  - Installing showed a Play Protect "Unsafe app blocked: built for an older version of Android" warning, which needed "Install anyway".

## Why it stopped working

The app sends every request to the site's API over plain **`http://`**. Literotica now runs only on **`https://`**, so it answers every `http://` request with a redirect to the `https://` address.

That's harmless for page loads, but not for logins. When the app's old networking code follows a redirect, it turns a form submission (POST) into a plain fetch (GET) and **drops the form data**. So the username and password never reached the site. The server saw a login with no username and replied "username is empty". That message comes from the server, not the app, which is how the cause was tracked down.

The site's old app API itself still works. Nothing needed to be rewritten. The app only needed to use the right address.

## What changed in 2.2

| Change | Why |
|---|---|
| All Literotica addresses switched from `http://` to `https://` | The actual fix: the login and other submissions now reach the server intact. |
| Package name changed to `com.literotica.android.patched` | On the test phone, the patched build refused to install under the original package name ("App not installed"), even after uninstalling the old app. A separate package name avoids any clash, and it can sit next to the official app. |
| Now targets Android 15 (targetSdk 35), up from 8.1 | Removes the Play Protect "built for an older version of Android" warning. |
| Small housekeeping changes required by newer Android versions | These keep the app working once it targets Android 15: <br>• Screens are marked as openable or not by other apps (required since Android 12). <br>• The older web library the app depends on is declared, since it's no longer loaded automatically. <br>• Old plain-http analytics addresses are still allowed (they're unused and harmless). <br>• Screens are kept from drawing under the status bar (Android 15 would do that by default). |
| Version 2.2 (versionCode 24) | New version number, so it's clearly a different build from the original 2.1.x. |

Nothing else changed: the app's screens, features and behaviour are the same as the original.

## Installing

1. Download `lite-v2.2.apk` to your phone and open it. Allow installs from your file manager or browser if Android asks.
2. If Play Protect shows an "unknown developer" notice, tap **Install anyway**. The build is signed with a personal key, not a Play Store developer account.
3. Open the app and log in with your Literotica account.

Notes:
- You don't need to uninstall the official app, because this one installs alongside it. Once 2.2 works, you can remove the old one.
- Later updates to this build only install over it if they're signed with the same key, so get them from the same person.
- Settings, reading history and the PIN lock from the old app don't carry over. Favorites are stored in your Literotica account, so they show up after you log in.

## For Literotica

The whole fix on the official app's side is changing the app's API address from `http://www.literotica.com/api/` to `https://www.literotica.com/api/`, and the other Literotica addresses to `https://` the same way. Raising the target Android version would also stop the install warning for everyone.
