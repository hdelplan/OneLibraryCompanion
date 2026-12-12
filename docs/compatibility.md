# Will OLC work with my setup?

OLC shows two decks over Pro DJ Link. For track loading, set the players to **1** and **2**. Check the model printed on the player before relying on USB tracking or Beat Jump. The original CDJ-2000nexus and the CDJ-2000NXS2 are different models.

| What you want to do | What you need |
| --- | --- |
| Follow the mix | Two linked players and a Mac or Raspberry Pi on the same network. Waveforms, phrases and cues depend on the rekordbox export. |
| Follow the jog wheel on either deck | CDJ-2000nexus firmware 1.30 or 1.44, with a USB cable per player alongside Pro DJ Link. |
| Use Beat Jump | Unavailable on a fresh Mac or Pi install. Only tested on a separately configured Pi with CDJ-2000nexus firmware 1.44. [Release notes](release-notes.md) |
| Share a drive from the computer | A OneLibrary export. Leave player number 4 free. On Mac, install Local USB Support. |

USB tracking still needs physical player testing on Mac.

## Cueing on a paused deck

Without USB tracking, the waveform can move in steps or miss a small jog adjustment when the paused deck isn’t tempo master. Use the CDJ display and your headphones to set the cue. Temporarily making that deck tempo master can help. Switch back when you’re ready to mix.

## Platforms

| Platform | Package baseline | Validation status |
| --- | --- | --- |
| Apple Silicon Mac | macOS 13+, ARM64 | Application startup, native window and host smoke checks exercised on a development Mac; minimum-OS coverage incomplete |
| Intel Mac | macOS 13+, x86-64 | Native CI build and host smoke checks; physical Intel/minimum-OS coverage incomplete |
| Raspberry Pi 4 / 5 | Raspberry Pi OS Bookworm 64-bit; Desktop for native UI, Lite for host-only use | ARM64 Bookworm build, headless runtime, local USB loading, browser/kiosk operation and CDJ-2000nexus sessions exercised on one Pi; broader hardware coverage incomplete |
| LAN clients | A current Safari, Chrome, Firefox or Edge browser | Automatic sizing and resolution presets; browser/device coverage incomplete |

A successful build does not certify USB discovery, network operation, touch performance or sustained playback on every device. The release workflow runs application checks and host smoke tests before publishing installers; its logs are available in [GitHub Actions](https://github.com/hdelplan/OneLibraryCompanion/actions).

Mac packages are ad-hoc signed and not notarized. Windows, 32-bit Pi OS and operating systems older than these baselines do not have installers in this repository.

## Players and media

OLC displays two decks and exposes load controls for players numbered 1 and 2. The player model and firmware determine available status and audio-format support. Known format checks cover CDJ-2000, CDJ-2000nexus, CDJ-2000NXS2 and CDJ-3000; they are not a certification of all files or models.

Three-band waveforms require the corresponding exported analysis. Missing analysis is shown as unavailable. Beat-grid time and some loop positions are estimates, particularly on older players; precise sub-beat scratching is not guaranteed. Phrase sections and cues require those records in the export.

Linked CDJ libraries read legacy Rekordbox exports. Host-attached libraries read OneLibrary databases. Both packages support local USB loading using automatic discovery or Manual IP connections and virtual source number 4. Mac local audio serving requires the included Local USB Support component, installed with administrator approval; see [local USB usage](local-usb.md). One local USB library is served per connection session, retaining its original track IDs and compatible audio paths.

Built-in transcoding prepares eligible unsupported local audio as 16-/24-bit PCM WAV or AIFF at 44.1/48 kHz. Conversion destinations are CDJ-2000, CDJ-2000nexus, CDJ-2000NXS2 and CDJ-3000. Unsupported decoders and unknown destination models remain unavailable for conversion. Linked CDJ USBs are not transcoded. Compatible files are served unchanged.

Loading requires fresh telemetry and a stopped target. Playing, looping, busy, stale and disconnected states block requests. A load confirmation reflects the player's reported selection, not proof of audible playback. There is no automatic retry or remote play command.

CDJ configuration push is enabled for the original CDJ-2000nexus. Native push and
reconnect application have hardware evidence for brightness; the integrated
workflow and remaining settings need acceptance testing. Other player models
are not enabled for settings push.

## Network, storage and history

Any device that can reach the OLC HTTP port has access to its controls and history. Local-network access has no accounts, password or pairing. Keep it on a trusted LAN; internet-facing deployment is not supported. Client isolation, a firewall or VPN routing may prevent connections.

The host must stay awake and running while serving local audio or recording a set. One host process owns the CDJ network session and data directory. USBs must be mounted and readable by that host user; OLC does not mount drives or write changes back to them.

Set history records reported CDJ playback, not mixer audibility. Tracks qualify after more than 45 seconds of continuous normal playback or active looping. Import requires dated, complete exported histories. Local OneLibrary history decoding is not available. PDF exports use rendered text and are printable, but their text is not selectable. Browser file sharing depends on browser support; downloading remains available.
