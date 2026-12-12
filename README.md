# OneLibraryCompanion 0.6.0

> **0.6.0 preview** · These guides describe the upcoming release. [Check available downloads](https://github.com/hdelplan/OneLibraryCompanion/releases) before installing.

**See both CDJs on one screen.** Follow the mix with more precise USB tracking on the original CDJ-2000nexus, browse your rekordbox playlists and save your tracklist as you play. The **Beat Jump** panel shows each deck’s status, but you can’t enable jumps from a standard 0.6.0 installation.

OLC runs on a Mac or Raspberry Pi. You still cue, jog and play on the CDJs.

[0.6.0 release notes](docs/release-notes.md) · [Set up your booth](docs/distribution.md) · [Tour every screen](docs/screenshots.md) · [Check your gear](docs/compatibility.md)

![Two stacked waveforms with beat grids, hot cues and an overview of each track](docs/screenshots/cdj-status.png)

## Follow the jog wheel on either deck

**New in 0.6.0** · Smoother scrolling makes it easier to follow both waveforms. On the original **CDJ-2000nexus**, connect each deck to the computer by USB as well as Pro DJ Link for more precise tracking. The waveform follows small jog adjustments and loops even when the other deck is tempo master.

USB tracking supports firmware **1.30 and 1.44**. It has been tested on Raspberry Pi and still needs physical player testing on Mac. [Set up USB tracking](docs/usb-position.md).

## Beat Jump availability

The SEARCH buttons retain their normal function on a fresh installation. Beat Jump has been tested separately on a specially configured Raspberry Pi with firmware 1.44. The Mac and Pi downloads include the status panel, but the Enable button is unavailable.

## See the next change coming

Watch the outgoing track approach a breakdown while you cue the next intro. The full track overviews show where the energy changes. Zoom in on the scrolling waveforms to compare beats, or tap the time on either deck to see how long you have left.

Using a wide display above the mixer? Put the decks side by side and switch between a beat phase meter and a small waveform from the other deck.

![Side-by-side decks with a reference waveform from the opposite player above each main waveform](docs/screenshots/reference.png)

## Find the next tune without losing your place

Open **BROWSE** and narrow a playlist by BPM, key, genre or My Tags. Green titles show what’s playing and what you’ve already played. Hold a title to listen on the device running your browser. When you switch back from **CDJ STATUS**, your place in the list is saved.

![Browse with playlists, filters, track keys, tempos and buttons for loading each deck](docs/screenshots/browse.png)

## Play from one USB drive on both decks

Leave your rekordbox USB in a linked CDJ, or plug a OneLibrary drive into the Mac or Pi and [share it with both players](docs/local-usb.md). For older CDJs, OLC can prepare a WAV or AIFF copy of supported FLAC and ALAC tracks from a drive connected to the computer. Your originals stay on the drive unchanged. You can share music without connecting USB tracking cables.

## Recall your player settings

Save your preferred jog mode, Auto Cue and tempo range in a [CDJ profile](docs/cdj-configurations.md). Apply it to a stopped CDJ-2000nexus and check the settings on the player before you start.

## Take your tracklist home

**SET HISTORY** keeps a list of tracks played on the decks. Split the set at a DJ changeover, remove a soundcheck track and export the running order as text, CSV or PDF. You can also [open a past set as a playlist](docs/set-history.md).

![A saved set with venue, notes, track order and export options](docs/screenshots/set-history.png)

## Set up your booth

1. [Install OLC](docs/distribution.md) on an Apple Silicon or Intel Mac running macOS 13 or later, or a Raspberry Pi 4 or 5 running 64-bit Raspberry Pi OS Bookworm or later.
2. Connect the computer and CDJs to the same DJ network. Use player numbers **1** and **2**. Leave **4** free if you share a drive from the computer. On Mac, install **Local USB Support** for that setup.
3. Open **BROWSE**, choose your USB and select a track. Stop the destination deck, then tap **CDJ1** or **CDJ2**. On extra-wide screens, use **LOAD1** or **LOAD2**. Check the cue on the player before pressing PLAY.
4. Keep OLC running and the drive connected. For a second screen, open the address shown in **MENU** on a tablet or laptop on the same trusted network. A [Pi can run without a monitor](docs/distribution.md#raspberry-pi-headless).

[Customize the display and filters](docs/configuration.md) · [Save your CDJ settings](docs/cdj-configurations.md) · [Set up USB tracking](docs/usb-position.md)

## Development and license

[Build and checks](docs/development.md) · [Architecture](docs/architecture.md) · [Hardware verification](docs/hardware-testing.md)

OLC is licensed under [GPL-3.0-only](LICENSE) and is independent of Pioneer DJ, AlphaTheta and rekordbox. See [acknowledgments](THIRD_PARTY_NOTICES.md) and [source credits](third-party-licenses/SOURCE-CREDITS.md).
