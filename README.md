# Zoopli — releases

Public APK downloads of **Zoopli**: an animal learning game for young children, in Hebrew and English, with ninety-three animals with cartoon icons, real photos, their actual sounds and their names spoken in both languages, twenty-two countries to travel to and three gentle quiz modes.

**[Download the latest APK](https://github.com/il90il90/Zoopli-releases/releases/latest/download/Zoopli.apk)** · [All versions](https://github.com/il90il90/Zoopli-releases/releases)

The easiest way to install it and keep it up to date is [Israel App Manager](https://github.com/il90il90/israel-app-manager), which lists all of my apps.

## How a release gets here

The source code lives in a private repository. After each release there, its *Public release* workflow checks that the APK is signed with the key whose fingerprint is in [`signing-cert.sha256`](signing-cert.sha256) and copies it here, so the links above always point at the newest one.

A release can also be handed in by pushing a signed APK and a `release.json` to the `release-inbox` branch; the *Publish release* workflow here makes the same check and creates the release.
