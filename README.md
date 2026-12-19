# Amixer
Volume control app powered by Shizuku. Arabic / English, dark mode, Android 18 beta style volume panel (deep black, vivid red), per-app volume.

- The panel shows the real audio output (phone speaker or the connected headphones) and remembers per-app levels separately for each.
- Per-app volume only touches media players (music/video/games). Calls, alarms, ringtones and notification sounds are never changed.
- Calls, alarms and notifications cannot be dragged to silence; ring goes to vibrate instead, and Notification is disabled while ring is muted.
- Android's safe-volume protection for headphones is never bypassed.

Build: push to GitHub and run the "Build Amixer APK" workflow (or `gradle assembleDebug`).
The APK is signed with signing/debug.keystore so every new build installs over the previous one.

Setup: install Shizuku, start it, open Amixer > Permissions > "Grant all permissions".

Version 1.1: black + red Android 18 beta panel; notification channel raised from IMPORTANCE_MIN (hidden on many phones) to a visible silent LOW channel, foreground start failures no longer swallowed, service restarts after swipe-from-recents, Shizuku shell reads can no longer deadlock the background thread.
