# OneLibraryCompanion 0.6.0

> **0.6.0 preview** · These guides describe the upcoming release. [Check available downloads](https://github.com/hdelplan/OneLibraryCompanion/releases) before installing.

OLC 0.6.0 puts both decks, your rekordbox library and your set history on one screen. The main changes are smoother scrolling and more precise USB position tracking on the original **CDJ-2000nexus**. The Beat Jump panel shows status only on a fresh install.

## Follow the jog wheel on either deck

Connect each player to the computer with a USB cable and keep Pro DJ Link connected. With firmware **1.30 or 1.44**, the waveform follows small jog adjustments and loops even when the other deck is tempo master. If the cable disconnects, OLC falls back to Pro DJ Link. You can keep your music on the same drive you normally use.

[Set up USB tracking](usb-position.md) · [See the deck layouts](screenshots.md)

## Beat Jump availability

**A fresh Mac or Raspberry Pi installation does not enable Beat Jump.** The SEARCH buttons keep their normal function. MENU → Beat Jump shows the status of each connected deck.

Beat Jump was tested separately on a specially configured Raspberry Pi with CDJ-2000nexus firmware 1.44. Rapid repeated jumps can trigger an emergency loop in that setup. USB tracking works independently of Beat Jump and still needs testing with physical players on Mac.

## What else is included in 0.6.0?

- **CDJ STATUS** shows both scrolling waveforms, beat grids, hot cues and phrase changes when available in your export. Stack the decks or compare them side by side on a wide screen.
- **BROWSE** lets you filter by BPM, key and My Tags, preview a track through your browser and load it onto a stopped deck.
- **USB library sharing** lets both players use one OneLibrary drive on the Mac or Pi. OLC can convert supported files for older decks. This works independently of USB position tracking.
- **SET HISTORY** remembers what you played. Trim the tracklist, export it as text, CSV or PDF, or use it as a playlist next time.
- **MENU** lets you tailor the display and save player settings for the CDJ-2000nexus. If a load fails, OLC saves a report to help you troubleshoot.

## Before updating

Stop both decks if they’re playing music from the computer’s USB drive. Restarting OLC interrupts that connection and you may need to reload the tracks.

- **Mac** — Choose Apple Silicon or Intel for macOS 13 or later. The app is ad-hoc signed and isn’t notarized. Reinstall **Local USB Support** after updating if you play from a drive connected to the Mac.
- **Raspberry Pi** — Use 64-bit Raspberry Pi OS Bookworm or later. Install both packages for the desktop app, or just the host package if you use a browser on another screen.

[Installation guide](distribution.md) · [Supported gear and limitations](compatibility.md)
