# Follow the jog wheel on either deck

If the waveform on your cue deck moves in steps while you turn the jog wheel, USB tracking can help. It follows the playhead and loop boundaries on either deck, even when the other player is tempo master.

## Connect the players

1. Check that each player is an original **CDJ-2000nexus** running firmware **1.30 or 1.44**. USB tracking has been tested on Raspberry Pi. Mac testing with physical players is still pending.
2. Keep **Pro DJ Link** connected. OLC uses it to identify the tracks and read the tempo, beat grids and library details.
3. Run a USB cable from each player to the Mac or Pi running OLC. If you use a tablet as a second screen, the cables still go to the computer.
4. Open OLC. Tracking starts automatically for supported players. Check the indicator next to **i** on each waveform to see whether that deck is using USB or Pro DJ Link.

The USB cables carry position information. Your music can stay on the player’s drive. **Local USB Support** on Mac is for a separate job, [sharing music from a drive connected to the computer](local-usb.md).

## If a deck stays on Pro DJ Link

Open **MENU → Host, local USB & Network**. If tracking is paused, select **Resume USB tracking**. If OLC needs help matching cables to decks, open **Cable setup and diagnostics** and follow the prompts. You can also choose **Pause USB tracking** to return to network tracking.

When USB position data drops out, Pro DJ Link keeps the display running. Use the CDJ display and headphones for fine cue adjustments. If you need to restart OLC, first stop any deck playing music from the computer’s drive.

[Check the network connection](distribution.md#network-access) · [Beat Jump and firmware support](release-notes.md)
