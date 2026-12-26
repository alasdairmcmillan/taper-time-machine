# Taper Time Machine

Stream the Grateful Dead and other free live music from the [Internet Archive](https://archive.org) to your Chromecast, or cast whatever your Windows PC is playing.

**[Download the latest version](https://github.com/alasdairmcmillan/taper-time-machine/releases/latest)** (Windows)

![Taper Time Machine](screenshot.png)

## Getting started

1. Download `chromecast-streamer.exe` and run it. There's nothing to install.
2. Windows may show a SmartScreen warning because the app isn't code-signed. Choose **More info**, then **Run anyway**.
3. If Windows Firewall asks, allow access on private networks so your Chromecast can reach the stream.

Your PC and Chromecast need to be on the same network. Expect a few seconds of delay when casting.

The music comes from archive.org. If you like it, [donate to them](https://archive.org/donate).

## About this repository

This repository holds downloads only. The app's source code isn't published here.

The app bundles FFmpeg 8.1.2 ([gyan.dev](https://www.gyan.dev/ffmpeg/builds/) essentials build), run as a separate program and licensed under the [GPL v3](licenses/FFmpeg-GPLv3.txt). Its source is at [ffmpeg.org](https://ffmpeg.org/releases/ffmpeg-8.1.2.tar.xz).
