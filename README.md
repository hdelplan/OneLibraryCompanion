# OneLibraryCompanion (OLC)

> **0.6.0 documentation preview** · The [current downloads](https://github.com/hdelplan/OneLibraryCompanion/releases) are still 0.5.0. This branch previews the new guides and screenshots only.

**See both CDJs on one screen.** Line up the next mix, dig through your rekordbox playlists and leave the booth with a tracklist. OLC runs on a Mac or Raspberry Pi alongside your decks. You still cue, jog and play on the CDJs.

[Download OLC](https://github.com/hdelplan/OneLibraryCompanion/releases) · [Set up your booth](docs/distribution.md) · [Tour every screen](docs/screenshots.md) · [Check your gear](docs/compatibility.md)

![Two stacked waveforms with beat grids, hot cues and an overview of each track](docs/screenshots/cdj-status.png)

## See the next change coming

Watch the outgoing track approach a breakdown while you cue the next intro. The full track overviews show where the energy changes. Zoom in on the scrolling waveforms to compare beats, or tap the time on either deck to see how long you have left.

Using a wide display above the mixer? Put the decks side by side and switch between a beat phase meter and a small waveform from the other deck.

![Side-by-side decks with a reference waveform from the opposite player above each main waveform](docs/screenshots/reference.png)

## Find the next tune without losing your place

Open **BROWSE** and narrow a playlist by BPM, key, genre or My Tags. Green titles show what’s playing and what you’ve already played. Hold a title to listen on the device running your browser. When you switch back from **CDJ STATUS**, your place in the list is saved.

![Browse with playlists, filters, track keys, tempos and buttons for loading each deck](docs/screenshots/browse.png)

## Bring one USB for both decks

Leave your rekordbox USB in a linked CDJ, or plug a OneLibrary drive into the Mac or Pi and [share it with both players](docs/local-usb.md). For older CDJs, OLC can prepare a WAV or AIFF copy of supported FLAC and ALAC tracks from a drive connected to the computer. Your originals stay on the drive unchanged.

## Take your tracklist home

**SET HISTORY** keeps a list of tracks played on the decks. Split the set at a DJ changeover, remove a soundcheck track and export the running order as text, CSV or PDF. You can also [open a past set as a playlist](docs/set-history.md).

![A saved set with venue, notes, track order and export options](docs/screenshots/set-history.png)

## What’s in the 0.6.0 preview?

This is an early look at USB tracking and Beat Jump, previously announced for **1.0 beta**. The 0.5.0 downloads don’t include either feature.

- **USB tracking** follows jog movements and loops on either CDJ-2000nexus with firmware 1.30 or 1.44. Connect each deck by USB as well as Pro DJ Link.
- **Beat Jump** lets you skip forward or back with the SEARCH buttons. It’s been tested on Raspberry Pi with CDJ-2000nexus firmware 1.44. Rapid jumps can trigger an emergency loop.

Both features still need testing with physical players on Mac. Read the [preview notes](docs/release-notes.md) before trying them in a set.

## Set up your booth

1. [Install OLC](docs/distribution.md) on an Apple Silicon or Intel Mac running macOS 13 or later, or a Raspberry Pi 4 or 5 running 64-bit Raspberry Pi OS Bookworm or later.
2. Connect the computer and CDJs to the same DJ network. Use player numbers **1** and **2**. Leave **4** free if you share a drive from the computer. On Mac, install **Local USB Support** for that setup.
3. Open **BROWSE**, choose your USB and select a track. Stop the destination deck, then tap **CDJ1** or **CDJ2**. On extra-wide screens, use **LOAD1** or **LOAD2**. Check the cue on the player before pressing PLAY.
4. Keep OLC running and the drive connected. For a second screen, open the address shown in **MENU** on a tablet or laptop on the same trusted network. A [Pi can run without a monitor](docs/distribution.md#raspberry-pi-headless).

[Customize the display and filters](docs/configuration.md) · [Save your CDJ settings](docs/cdj-configurations.md) · [Set up USB tracking](docs/usb-position.md)

## Development and license

[Build and checks](docs/development.md) · [Architecture](docs/architecture.md) · [Hardware verification](docs/hardware-testing.md)

OLC is licensed under [GPL-3.0-only](LICENSE) and is independent of Pioneer DJ, AlphaTheta and rekordbox. See [acknowledgments](THIRD_PARTY_NOTICES.md) and [source credits](third-party-licenses/SOURCE-CREDITS.md).
