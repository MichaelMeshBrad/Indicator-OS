# Everyday help

[Installation](install.md) · [Printable guide](v1.2/HELP.pdf) · [Plain text](v1.2/HELP.txt)

## Follow the channel Feed

After setup, Chats opens the Feed. Tap the top bar to enter or leave full screen. Swipe to read older messages. Scroll to the top to resume live updates. Tap a card to see its route. Zero hops means no repeater was recorded.

The Feed holds up to 32 received channel messages per session. Saved history can restore up to 16 channel messages, including sent messages. Use Inbox to send or read direct messages. Replies such as `@[Node] text` appear individually.

## Set up a desk display

| Goal | Setting |
| --- | --- |
| Change each brightness level | **Chats → Display → Day** or **Night**. Tap repeatedly to cycle the available levels. Night stays below Day. |
| Dim overnight | Choose **Auto** for 22:00–07:00 local time. Until the clock is set, Auto uses Day. **On** forces night brightness and **Off** uses Day. |
| Change the current brightness | **Settings → Device → Display & clock → Brightness** changes the active profile. |
| Keep the display lit | Set **Timeout** to **Off**. Presentation mode also keeps the screen awake. |
| Wake on incoming messages | Choose a timeout, then enable **Wake on RX** in either display menu. Check this after upgrading because an existing Off setting is retained. |
| Leave a message on screen | Turn off **Return after 60s idle** under **Chats → Display**. |
| Show or hide a channel | In **Chats → Channels**, cycle through Show, Pin and Hide. **Edit sounds → Mute** suppresses wake for that channel. |

### Try a 30-second timeout

1. Turn off Presentation mode. Set Timeout to 30 seconds and enable Wake on RX.
2. Close any dialogs, return to Feed and wait for the screen to go dark.
3. Send a message from another node on a visible, unmuted channel. The Feed should light up at the active brightness. Further eligible arrivals restart the timeout.
4. Switch Wake on RX off and repeat. Tap once to wake the screen without selecting a card.

An unmuted direct message can also wake the Feed. DM previews are controlled separately. Wake works with general notifications off. Quiet Hours, manual Lock, setup and open dialogs suppress automatic wake.

> [!NOTE]
> A timed-out screen can reveal the Feed to anyone nearby. Use manual Lock for privacy.

## Wi-Fi, time and storage

The live Feed works without Wi-Fi or a microSD card. Connect to a 2.4 GHz network under **Settings → Connections → Wi-Fi** for network time. Wi-Fi and Bluetooth companion mode are mutually exclusive. For UK time, select UTC as standard time and Europe / UK for daylight saving. If automatic dimming is late, check the local clock first.

Maps and extended history need compatible storage. For help with boot issues, see [Recovery and help](install.md#recovery-and-help).
