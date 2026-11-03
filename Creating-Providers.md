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

For a protocol adapter, `handle:irc(line)` injects one normalized incoming IRC line into Kyros's native parser. The standard IRC pipeline then owns windows, nicklists, topics, numerics, Lua IRC events, and transcript themes. Lines must not contain CR, LF, or NUL and are limited to 32 KiB.

## Cleanup

The disconnect callback should stop provider work and close resources. Kyros still forcibly closes script-owned sockets when a script unloads, so a missing or empty callback cannot leave those resources running.

Provider scripts cannot be reloaded while their provider is connected or connecting. Disconnect first, or unload the script to perform normal cleanup and unregister it.

See the authoritative [provider documentation and examples](https://github.com/Tewl-hs/Kyros/blob/main/docs/LUA_SCRIPTING.md#chat-providers).
