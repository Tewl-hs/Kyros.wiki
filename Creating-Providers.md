# Creating Providers

Lua providers let a connection profile use a chat service other than ordinary IRC. A provider registers an ID, display name, profile fields, and lifecycle callbacks.

## Required definition members

- `id`
- `name`
- `connect(profile)`
- `disconnect()`
- `send(target, text)`

Optional callbacks include action, join, part, MOTD, channel list, and OAuth support.

## Provider handle

The handle returned by `provider.register(...)` reports connection state, status, sanitized Raw traffic, conversations, topics, users, messages, MOTD, channel-list entries, and protected-secret updates.

Use `handle:presence(conversation, nickname, away[, message])` to update one member’s away state in a specific conversation. Pass `false` for `away` to clear the away state and message.

For a protocol adapter, `handle:irc(line)` injects one normalized incoming IRC line into Kyros's native parser. The standard IRC pipeline then owns windows, nicklists, topics, numerics, Lua IRC events, and transcript themes. Lines must not contain CR, LF, or NUL and are limited to 32 KiB.

`handle:irc(line)` accepts both ordinary IRC and IRCv3-tagged lines. Injected IRCv3 lines use the same tag parser, channel processing, enriched member state, Lua events, and theme handling as the built-in IRC provider. Kyros does not require an InspIRCd-specific namespace and preserves unknown standard, draft, client-only, and vendor tags.

Providers own their sockets and therefore remain responsible for any `CAP LS`, `CAP REQ`, `CAP ACK`/`NAK`, and `CAP END` exchange required by their upstream service. The built-in IRC provider performs that negotiation automatically; Kyros does not send capability commands through a custom provider on its behalf.

## Cleanup

The disconnect callback should stop provider work and close resources. Kyros still forcibly closes script-owned sockets when a script unloads, so a missing or empty callback cannot leave those resources running.

Provider scripts cannot be reloaded while their provider is connected or connecting. Disconnect first, or unload the script to perform normal cleanup and unregister it.

See the authoritative [provider documentation and examples](https://github.com/Tewl-hs/Kyros/blob/main/docs/LUA_SCRIPTING.md#chat-providers).
