# ADB checks (read-only)

## Optional: inspect an installed app with ADB (read-only)

For users comfortable with a computer and USB debugging. These commands only
read information; they change nothing on the phone. Enable Developer Options
and USB debugging only if you understand what they do, and turn USB debugging
off afterwards.

List installed packages matching a name:

    adb shell pm list packages | grep -i example

Show an installed app's version and installer source:

    adb shell dumpsys package com.example.app | grep -E "versionName|versionCode|installerPackageName"

- `installerPackageName=com.android.vending` means it came from Google Play.
- Anything else (or `null`) means it was sideloaded or preinstalled — worth
  knowing before you trust it with an account.

Show the permissions an installed app holds:

    adb shell dumpsys package com.example.app | grep -A 30 "granted=true"

Compare that list against the app's job, using the red flags above.

Warnings: never run ADB commands copied from a page you do not trust, never
grant permissions via ADB to "make a mod work", and never use ADB to disable
Play Protect or signature checks. If a guide tells you to, close it.
