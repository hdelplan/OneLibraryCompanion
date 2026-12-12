# OneLibraryCompanion 0.6.0

> **0.6.0 documentation preview** · The [current downloads](https://github.com/hdelplan/OneLibraryCompanion/releases) are still 0.5.0. This branch previews the new guides and screenshots only.

**Preview** · This release brings two features announced for 1.0 beta to the original **CDJ-2000nexus**. USB tracking helps you follow either deck while you work the jog wheel. Beat Jump lets you move through a track in time with the beat.

## Follow the deck you’re cueing

Connect each player to your Mac or Pi with a USB cable and keep Pro DJ Link connected. With firmware **1.30 or 1.44**, the scrolling waveform can follow small jog adjustments and loops even when the other deck is tempo master. If USB tracking drops out, the display switches back to Pro DJ Link.

[Check your USB setup](usb-position.md) · [See the deck layouts](screenshots.md)

## Move through a phrase with Beat Jump

On the tested **Raspberry Pi and CDJ-2000nexus 1.44** setup, tap SEARCH in either direction to jump. Hold SEARCH and turn the rotary selector to choose 1 to 32 beats. In 4/4, 16 beats moves you four bars and 32 beats moves you eight.

**Try it in rehearsal first.** Rapid repeated jumps can trigger an emergency loop. When jumping backwards on a paused deck, the playhead can briefly pass the target before settling. Mac USB tracking and Beat Jump still need testing with physical players.

## Before updating

Stop both decks if they’re playing music from the computer’s USB drive. Restarting OLC interrupts that connection and you may need to reload the tracks.

- **Mac** — Choose Apple Silicon or Intel for macOS 13 or later. The app is ad-hoc signed and isn’t notarized. Reinstall **Local USB Support** after updating if you play from a drive connected to the Mac.
- **Raspberry Pi** — Use 64-bit Raspberry Pi OS Bookworm or later. Install both packages for the desktop app, or just the host package if you use a browser on another screen.

[Installation guide](distribution.md) · [Supported gear and limitations](compatibility.md)
