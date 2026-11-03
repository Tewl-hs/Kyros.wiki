# Client Commands

Commands begin with one slash. Lua aliases and macros begin with two slashes.

| Command | Purpose |
| --- | --- |
| `/connect` | Connect using the current profile. |
| `/disconnect` | Disconnect or cancel a pending connection. |
| `/join #channel` | Join one or more channels. |
| `/list` | Open and refresh the channel list. |
| `/part [message]` | Leave the current channel. |
| `/rejoin` | Leave and rejoin the current channel. |
| `/msg target message` | Open or send a private/channel message. |
| `/me action` | Send an action. |
| `/whois nickname` | Request user information. |
| `/time nickname` | Request a user's client time. |
| `/version nickname` | Request a user's client version. |
| `/kick nickname [reason]` | Kick a user when permitted. |
| `/raw [on\|off]` | Show, hide, or toggle the Raw window. |
| `/clear` | Clear the current transcript. |
| `/quit [message]` | Quit the connection. |
| `/set name value` | Save a shared scripting variable. |
| `/unset name` | Remove a shared scripting variable. |
| `/lua load\|l script` | Register and load a Lua script. |
| `/lua unload\|u script` | Unload and unregister a script. |
| `/lua reload\|r script` | Reload a script. Connected providers cannot be reloaded. |
| `/color 0-31 hexvalue` | Set an IRC palette color. |
| `/palette load name` | Apply a saved IRC palette. |

Unknown single-slash commands are sent to the IRC server. Never paste commands from an untrusted person, especially commands containing credentials or tokens.

See the authoritative [command reference](https://github.com/Tewl-hs/Kyros/blob/main/docs/USER_GUIDE.md#commands) for additional details.
