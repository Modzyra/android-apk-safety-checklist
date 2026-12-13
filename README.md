# Android APK Safety & Troubleshooting Checklist

A plain-English checklist for anyone who installs an Android app from outside
Google Play — an older version, a region-locked release, a beta build, or a
modified app — plus a decoder for the install errors Android throws at you.

**This repository contains no APK files and no download links.** It is a
checking tool, not a source of apps.

> Modified apps are unofficial third-party builds. They are not made or
> approved by the original developers, they cannot receive normal Google Play
> updates, and using one can cost you your account with the service it imitates.
> Where an official Google Play version exists, it is almost always the safer
> choice — especially for banking, messaging, work and anything tied to an
> account you care about.

## Who this is for

- People who were handed an APK file and want to know what to check before tapping Install.
- People stuck on "App not installed" and similar errors who want to know what the message actually means.
- Anyone comparing what a download page claims with what the file actually is.

## The four checks (run these before installing anything)

### 1. Version — does it make sense?
Compare three numbers: the version the download page claims, the version inside
the file, and the current version on Google Play. Walk away if the page
advertises a release that does not exist yet, or the file is much older than
the listing suggests — stale builds miss security patches, and inflated version
numbers are a classic trick to make an old repackaged file look new. File size
is part of the check: a full-featured app that suddenly weighs a few megabytes
is usually a downloader stub or something else entirely.

### 2. Signer — who actually made this build?
Android apps are cryptographically signed. The official release carries the
developer's key; a modified app cannot, so it is re-signed by whoever modified
it. A different signer means you are trusting a different author — sometimes a
known community, often an anonymous one. It also explains the most common
sideloading error: "App not installed" is usually a signature conflict with the
official version already on the phone, not a broken device. If nobody can tell
you who signed a build, treat that as information in itself.

### 3. Permissions — read them like a contract
Check what the app wants during installation, and again afterwards under
Settings → Apps → Permissions. Read the list against the app's job: a photo
editor asking for SMS access, a flashlight asking for contacts, or a game
asking to read notifications is telling you something the download page did not.

Red flags that should end the install:
- **Accessibility services** — can observe almost everything on screen.
- **Device-admin rights** — can resist uninstallation.
- **Install other apps** permission — a legitimate app rarely needs it.
- SMS, call-log or notification access in an app with no reason for them.

"The mod needs it to work" is a claim, not evidence.

### 4. Update source — what happens when it breaks?
An app installed outside Play gets no Play Store updates. Security fixes,
compatibility updates and server-side changes all depend on whoever published
the file remembering to publish a new one. Modified builds also break
predictably: the official app changes its API, the service starts checking app
integrity, or your account gets flagged for using an unofficial client. Before
installing, decide your exit plan: can you uninstall cleanly, is your data
backed up somewhere the app cannot touch, and would losing this account matter?
If yes, use the official app.

## Install-error decoder

| Message you see | What it usually means | What to do |
|---|---|---|
| **App not installed** | Signature conflict with an existing version, a downgrade attempt, or a corrupted/incomplete file | Uninstall the conflicting version first (back up data), or get a file whose version is newer than the installed one. Never force it. |
| **Parse error / "There was a problem parsing the package"** | The file is corrupted, incomplete, or built for a newer Android version than your phone runs | Re-download from the original source and check the minimum Android version. If it needs a newer Android, stop — do not hunt for "fixed" copies. |
| **Signature conflict / "signatures do not match"** | The new file was signed by a different author than the installed app | This is Android protecting your data. Uninstall the old app first if you truly want the other build, knowing its data goes with it. |
| **Insufficient storage** | Not enough free space for the app plus its unpacked data (often 2–3× the file size) | Free up space properly; do not use "cleaner" apps that ask for accessibility access. |
| **Blocked by Play Protect** | Google scanned the app and found it harmful or unknown | Read the warning. "Unknown" is not the same as "safe". For anything account-based, take the hint and use the official app. Do not disable Play Protect to force an install. |
| **App not compatible with your device** | Wrong CPU architecture (arm64 vs armv7 vs x86), wrong screen density variant, or a split-APK piece installed on its own | Check the variant matches your device. Split APKs need all their parts installed together with a proper installer. |

## Prefer the official alternative

Most reasons people sideload have an official answer: the Play Store version,
the developer's own website or beta programme, a free tier, a regional release,
or a different app that does the same job without the risk. A modified build
should be the last resort, not the first tap — and never for banking, payments,
messaging or work accounts.

## Further reading

- How we check listings, and what that does and does not prove: https://modzyra.com/testing-methodology/
- Are modified APKs safe? An honest answer: https://modzyra.com/are-mod-apks-safe/
- "MOD APK not installing" — full error guide: https://modzyra.com/mod-apk-not-installing/
- The "App not installed" error in detail: https://modzyra.com/app-not-installed-error-mod-apk/

## Disclosure

This checklist is maintained by the Modzyra team. Modzyra is an independent
website publishing Android app guides, version information and comparisons; it
is not affiliated with Google, Google Play or any app developer mentioned.
Corrections and additions are welcome via issues and pull requests — please
keep contributions educational: no APK uploads, no download links, no bypass
instructions.
