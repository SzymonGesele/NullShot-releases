<p align="center">
  <img src=".github/media/icon.png" width="128" height="128" alt="NullShot app icon">
</p>

<h1 align="center">NullShot</h1>

<p align="center">
  <strong>Screenshots, minus the nonsense.</strong><br>
  A free screenshot and screen recording app for macOS. No account, no tracking, no ads.
</p>

<p align="center">
  <a href="https://github.com/SzymonGesele/NullShot-releases/releases/latest"><img alt="Latest version" src="https://img.shields.io/github/v/release/SzymonGesele/NullShot-releases?label=version&color=C8F03C&labelColor=1C1F23"></a>
  <img alt="macOS 14 or later" src="https://img.shields.io/badge/macOS-14%2B-C8F03C?labelColor=1C1F23">
  <img alt="Apple silicon and Intel" src="https://img.shields.io/badge/Apple%20silicon%20%7C%20Intel-supported-C8F03C?labelColor=1C1F23">
  <img alt="Notarized by Apple" src="https://img.shields.io/badge/notarized-yes-C8F03C?labelColor=1C1F23">
  <img alt="Price" src="https://img.shields.io/badge/price-free-C8F03C?labelColor=1C1F23">
  <a href="https://github.com/SzymonGesele/NullShot-releases/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/SzymonGesele/NullShot-releases/total?color=C8F03C&labelColor=1C1F23"></a>
</p>

<p align="center">
  <a href="https://github.com/SzymonGesele/NullShot-releases/releases/latest/download/NullShot.dmg"><strong>Download for Mac</strong></a>
  &nbsp;|&nbsp;
  <a href="https://nullshot.app/">Website</a>
  &nbsp;|&nbsp;
  <a href="https://github.com/SzymonGesele/NullShot-releases/releases">Release notes</a>
  &nbsp;|&nbsp;
  <a href="https://nullshot.app/privacy/">Privacy</a>
</p>

<p align="center">
  <img src=".github/media/banner.png" width="820" alt="NullShot: screenshots, minus the nonsense. Free for Mac, no account, no tracking.">
</p>

## Features

- **Capture anything.** Area, window, whole screen, scrolling pages stitched into one tall image, and text straight out of anything on screen (recognized on your Mac). Self-timer of 3, 5 or 10 seconds.
- **Quick access card.** Every capture lands in a small card in the corner: copy, save, share, pin it on top of all windows, or drag it into any app.
- **Markup.** Arrows, boxes, ellipses, lines, pencil, highlighter, text, numbered steps, pixelate, redact, spotlight and crop.
- **Presentable in one key.** Backgrounds, padding, rounded corners, shadow and aspect ratios for social posts, saved as presets.
- **Private by default.** NullShot finds email addresses, API keys, card numbers and IP addresses in a capture on your Mac and hides them with one click. The same check runs again before every share or upload.
- **Record and trim.** Screen recording of an area, a window or the whole screen with microphone, system sound, a camera bubble, clicks and keystrokes, as MP4 or GIF. A built-in editor trims, splits, changes speed and zooms in on your clicks.
- **Share or get a link.** Send to WhatsApp, Messages, Mail or AirDrop in one click, or upload to your own S3-compatible storage, SFTP or WebDAV server and get the link copied.
- **History you can search.** Every screenshot and recording in one window, searchable by the text inside the images.
- **Feels native.** Lives in the menu bar, takes over Cmd+Shift+3, 4 and 5 with one click (and gives them back with one click), English, Polish and German.

## Screenshots

<table>
  <tr>
    <td width="50%"><img src=".github/media/capture.webp" alt="Area capture with the exact pixel size and the capture toolbar"></td>
    <td width="50%"><img src=".github/media/markup.webp" alt="The markup editor with arrows, a box and numbered steps"></td>
  </tr>
  <tr>
    <td align="center">Capture any part of the screen</td>
    <td align="center">Mark it up</td>
  </tr>
  <tr>
    <td width="50%"><img src=".github/media/video-editor.webp" alt="The video editor with the timeline, trim handles and zoom track"></td>
    <td width="50%"><img src=".github/media/share.webp" alt="The share panel with chat apps and Upload and copy link"></td>
  </tr>
  <tr>
    <td align="center">Record and trim</td>
    <td align="center">Share or get a link</td>
  </tr>
</table>

<p align="center"><img src=".github/media/history.webp" width="620" alt="The history window searching captures by the text inside them"><br>Find any capture by the text inside it</p>

## Requirements

- macOS 14 Sonoma or later
- Apple silicon or Intel Mac

## Install

1. Download [NullShot.dmg](https://github.com/SzymonGesele/NullShot-releases/releases/latest/download/NullShot.dmg).
2. Open it and double-click **NullShot**. It copies itself into Applications and opens from there.
3. In the welcome window, click **Open System Settings** and turn on NullShot under **Privacy & Security > Screen & System Audio Recording**, then click **Relaunch**.
4. Optional: let NullShot take over Cmd+Shift+3, 4 and 5 during setup, so the usual shortcuts open NullShot.

NullShot lives in the menu bar and has no Dock icon.

## Updates

NullShot checks for a new version once a day and asks before installing it. Updates are signed (Sparkle with EdDSA) and come from the `appcast.xml` attached to the latest release here. You can turn the check off in Settings, About.

## Privacy

Your captures stay on your Mac until you choose to share or upload one. Text recognition and the sensitive data check run on your Mac. There is no account, no analytics and no tracking in the app. Read the full [privacy policy](https://nullshot.app/privacy/).

## Verify the download

Every release is signed with a Developer ID and notarized by Apple. Each release lists the SHA-256 checksum of its DMG. To check a downloaded file:

```sh
shasum -a 256 ~/Downloads/NullShot.dmg
spctl -a -t open --context context:primary-signature -vv ~/Downloads/NullShot.dmg
```

The second command should print `accepted` and `source=Notarized Developer ID`.

## Help and feedback

Something not working, or an idea? Write to [szymon@gesel.io](mailto:szymon@gesel.io) with your macOS version and what happened.

## About this repository

This repository hosts NullShot's releases: the notarized disk images, the update feed (`appcast.xml`) and the release notes. The app's source code is not public.

---

<p align="center">Made by <a href="https://gesel.io/">GESEL.IO</a>. Free forever.</p>
