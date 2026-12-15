# RRNeoCut

A fast, native macOS video editor that does the basics well. It uses only Apple frameworks, makes no network
calls and needs no account.

**[Download the latest version](https://github.com/ramyakn14/RRNeoCut-releases/releases/latest)**: get
`RRNeoCut-<version>.zip` under **Assets**.

## Requirements

- macOS 26 or later
- Tested on Apple silicon (MacBook, 8 GB). The app is a universal build, but it hasn't been tested on Intel Macs.

## Install

1. Download the zip and double-click it to unzip. You get **RRNeoCut.app**.
2. Drag RRNeoCut.app into your **Applications** folder.
3. Double-click RRNeoCut. The first time, macOS says it can't verify the developer, because RRNeoCut isn't
   notarized by Apple. Click **Done** (not Move to Trash).
4. Open **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to RRNeoCut, then
   confirm with your password or Touch ID.

From then on it opens normally with a double-click. You only need steps 3 and 4 once per version.

## What it does

- **Projects:** a Welcome window with recent projects; 1080p, 4K, vertical and square projects at 24–60 fps,
  saved as `.neocut` packages, with autosave and crash recovery.
- **Media:** import videos (MP4, MOV, M4V in H.264, HEVC, ProRes), audio (WAV, MP3, AAC, AIFF) and photos by
  drag and drop or ⌘I. Moved or deleted files show as offline.
- **Timeline:** video and audio tracks, snapping, zoom, J/K/L shuttle, frame stepping and scrubbing.
- **Editing:** select, move, trim, split (⌘B), delete and ripple delete, cut, copy, paste, duplicate and nudge,
  all with unlimited undo.
- **Audio:** clip volume from −60 to +12 dB, fade-in and fade-out handles, and stereo level meters.
- **Export (⌘E):** MP4 as 1080p H.264, 1080p HEVC, 4K HEVC, or vertical 9:16 for Reels, TikTok and Shorts,
  with hardware encoding, progress and Cancel. Movies go to `~/Movies` unless you pick another folder.

RRNeoCut never changes or deletes your media files. It writes only inside your project, its own caches and the
export folder you choose.

## Known limitations

- The first launch after installing or restarting the Mac can take about 3 seconds; later launches take about 1.
- There is no relink for moved media yet: move the file back to where it was and reopen the project.
- No titles, transitions, effects or color tools in this version.

## Uninstall

1. Quit RRNeoCut and drag RRNeoCut.app from Applications to the Trash.
2. To remove its caches and settings too, delete `~/Library/Containers/com.local.neocut`.

Your `.neocut` projects, media files and exported movies are left untouched.

## Feedback

Found a bug or have a suggestion? [Open an issue](https://github.com/ramyakn14/RRNeoCut-releases/issues).

## License

Free to download and use. See [LICENSE](LICENSE). The source code is not published.
