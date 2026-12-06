# vidmake for Mac

Release builds of [vidmake](https://vidmake.dev): programmatic video for AI agents, as one Mac app that holds
vidmake studio and the `vidmake` command. This repository holds builds only; vidmake's source is private.

## Download

**[Download vidmake for Mac](https://github.com/digiup/vidmake-release/releases/latest/download/vidmake-mac.dmg)**:
one app for Apple silicon and Intel, macOS 11 or later. Open the DMG, drag vidmake to Applications and open it.
vidmake asks for a license the first time: buy one in the app, or enter your key. See
[installation](https://vidmake.dev/docs/installation) and [licensing](https://vidmake.dev/docs/licensing).

## What a release holds

| file | what it is |
|---|---|
| `vidmake-mac.dmg` | the installer |
| `vidmake-mac.zip` | the app alone, which vidmake's updater installs |
| `SHA256SUMS` | the SHA-256 checksums of both |

vidmake updates itself: it checks these releases when it opens and every few hours, offers new versions in its
toolbar and in **vidmake › Check for Updates…**, and `vidmake update` installs them from a terminal. An update is
installed only when it matches `SHA256SUMS` and is signed by the same developer as the app it replaces.

Releases are published by vidmake's build pipeline. Please don't open issues or pull requests here: help is at
[vidmake.dev/docs](https://vidmake.dev/docs/).
