# Using Kyros

## Conversations

The sidebar contains the Server window, Raw window when enabled, joined channels, and direct messages. Kyros remembers the order in which views were used and restores the previous view when one closes. Incoming private messages open in the background and request attention; private messages opened manually become active.

Channel windows always use a supported channel prefix. This keeps channels distinct from direct-message windows with similar names.

## Channel list and MOTD

Use the toolbar actions or `/list` to request the channel list. These actions are available for IRC and for providers that implement the corresponding capability. Double-click a listed channel to join it.

## Raw traffic

Use `/raw`, `/raw on`, or `/raw off`. Incoming traffic uses `→`; outgoing traffic uses `←`. Never share Raw-window output containing credentials or private messages.

## Transcript logging

Use `/log on`, `/log off`, or `/log` to toggle the current window. Logs are written beside Kyros under `Log`, with one file per window per day.

## Appearance

Use **Options → Appearance** for the application theme and per-theme typography. The IRC palette is global and independent of application themes. See [[Themes and Palettes]].

For the full guide, see the authoritative [User Guide](https://github.com/Tewl-hs/Kyros/blob/main/docs/USER_GUIDE.md).
