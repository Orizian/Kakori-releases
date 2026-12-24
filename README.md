# Kakori

Small, fast Windows programs, and a dashboard for a second monitor. Each program is a single .exe, with no account
and nothing about you collected.

## Download

**[Download Kakori Setup](https://github.com/Orizian/Kakori-releases/releases/latest/download/Kakori-Setup.exe)** (the newest
release), open it, and choose:

- **Everything**: the dashboard and every app
- **Dashboard only**
- **Apps only**
- **Let me choose**: any mix of programs

Setup installs into your own user folder, so it needs no administrator rights. It adds Start menu entries (and, if you
like, a Desktop shortcut and starting the dashboard with Windows), and puts Kakori in Settings > Apps > Installed apps.
From there, Modify adds or removes programs and Uninstall removes exactly what Setup put there. Your settings stay
unless you tick "Also delete my settings and data".

To update, open any Kakori Setup from 2026.12.13 on, however old: it looks for the newest release and installs that one.
Offline, it installs the release it carries. In an app from 2026.12.13 on, Update does the same.

Rather not use an installer? Every program is also a zip of its own on the
**[Releases](https://github.com/Orizian/Kakori-releases/releases/latest)** page, and the "everything" zip has the dashboard with
every app. Unpack it anywhere and double-click the program.

Needs Windows 10 (version 1809 or newer) or Windows 11, 64-bit. The programs use the .NET Framework that is part of
Windows. They aren't code-signed yet, so Windows may say the publisher is unknown: on the "Windows protected your PC"
screen, choose More info, then Run anyway.

| Program | What it is |
|---|---|
| Kakori | A dashboard for a second monitor: clock and planner, CPU, GPU and memory, volume mixer, now playing, quick apps, games, files, clipboard history and search. |
| Kakori Disk | What's filling a drive: every folder sized, sorted and drawn as a map. |
| Kakori Paint | A layered picture editor: brushes, selections, text, adjustments and filters. |
| Kakori Sprite | Pixel art and sprite animation, with layers, frames, onion skin and GIF export. |
| Kakori Media | Pictures, videos and music: a fast viewer, a player with subtitles, quick edits, convert and batch resize. |
| Kakori Capture | Screenshots with arrows, text, blur and numbered steps, and GIF and MP4 recording, in the right colours on HDR screens too. |
| Kakori Text | A tabbed text editor with find and replace, line tools, encodings and version history. |
| Kakori Audio | A waveform editor: trim, cut, fade, normalise, record and convert. |
| Kakori Memory Map | What's in your RAM and which programs use it, live, with a safe quick clean-up. |
| Kakori Clock | Timers, a stopwatch, alarms that ring even with it closed (when installed with Kakori Setup) and can wake your PC while it is open, world time and focus sessions. |

## Privacy

- Kakori collects nothing: no account, no tracking, no usage statistics.
- **The apps** go online only to check for updates, and only if you say yes when one first asks. Then, once a day for
  every Kakori program on the PC together, they fetch one small file (`updates.txt`) from this repository's newest
  release. No version number, ID or cookie is sent; GitHub sees your IP address, as any website would. When you click
  Update, the app also downloads that release's Kakori Setup, the same way. The switch is in each app's Help > About >
  Internet.
- **The dashboard** goes online for the features that need it: the weather once you pick a place, Spotify once you
  connect it, web searches you choose, winget when you install a program from its Apps page, and a ping to 1.1.1.1
  every 5 seconds while Home shows the PING row (off on a new Home; an update keeps it on if your Home already showed it).
- **Kakori Setup** (from 2026.12.13) looks for a newer release when you open it to install or update. It fetches the same
  `updates.txt`, and that release's Kakori Setup if it is newer, sending no version number, ID or cookie. Start it with
  `--offline` to turn that off.
- Folders you hide in Kakori are never listed, scanned or opened, and are taken out of problem reports.

## Updates

- Every release carries `updates.txt`: the newest version of each program, with the SHA-256 of each download and of
  `Kakori-Setup.exe`.
- It is signed (ECDSA P-256). Every program carries Kakori's public keys and refuses a file that isn't signed by one
  of them, was changed after signing, or is older than one it has already seen.
- When a newer version is out, a quiet line appears at the top of the program, with Update, Later (quiet for 3
  days) and Skip this version. There are no pop-ups, and nothing is downloaded or installed by itself.
- **Update** (from 2026.12.13) downloads Kakori Setup from that release, checks its size and SHA-256 against the signed
  `updates.txt`, and opens it. Setup shows which apps it will update and asks before closing any; nothing changes until
  you click Update there. Older versions offer Download, which opens the release page.
- The keys programs trust:

  - `be77aeb9`: main key, made 2026-12-17
  - `8bc6ee8d`: backup key, made 2026-12-17

- To check a download by hand, compare its SHA-256 (in PowerShell: `Get-FileHash <zip>`) with `SHA256SUMS.txt` from
  the same release.

## Reporting a problem

In any app, choose Help > **Report a problem**. It shows a short report (the program and version, Windows, and the
last few errors) with your user folder, user name, PC name and hidden folders already taken out. Read it and change
anything you like; it is copied, and this repository's [new issue](https://github.com/Orizian/Kakori-releases/issues/new) page
opens for you to paste it. Posting an issue needs a GitHub account. Nothing is ever sent by itself.

## Source

The source code is kept private; this repository holds only the releases.

Copyright (c) 2026 Kakori. All rights reserved.
