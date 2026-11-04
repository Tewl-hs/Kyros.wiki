# Lua API Reference

This page is a map of the Lua API. The authoritative details and examples are in the [Lua Scripting Guide](https://github.com/Tewl-hs/Kyros/blob/main/docs/LUA_SCRIPTING.md).

## Communication and state

- `echo(...)` routes formatted output to Server, Raw, channels, direct messages, or `@active`.
- `input(line)` and `input(target, line)` process client commands, aliases, and macros through the normal input pipeline with variables, identifiers, and window context. Lua-originated input cannot execute `/lua`, even indirectly through expansion.
- Context values expose client, provider, profile, identity, connection, endpoint, uptime, active-window, and selected-nickname state.
- IRC snapshots expose channels and their users without exposing WPF controls. On capable IRCv3 servers, member snapshots can also include username, hostname, account, account identifier, real name, away state and message, bot status, and all membership modes.

## Events

Scripts register handlers with `on(event, callback)`. Events cover connection state, raw lines, messages, actions, joins, parts, quits, kicks, nick changes, topics, modes, notices, CTCP, numerics, errors, and application-theme changes. IRCv3 adds lossless parsed `irc` events plus `away`, `unaway`, `extended_join`, `account`, `chghost`, and `setname`; unknown commands use the `unsupported` event. Most display events are cancelable with `e.prevent_default()`.

The parsed `irc` event preserves the original line, command, ordered parameters, prefix fields, trailing parameter, server time, and every standard, draft, client-only, or vendor-specific message tag. Existing event fields and `e:get(...)` token positions remain compatible when tags are present.

Lua always receives complete channel identifiers rather than sidebar display labels. Names made from repeated prefix characters—such as `##` and `###channel`—remain unchanged in snapshots, event `channel`/`target` fields, active-window context, and message routing.

## Networking and data

- `net.tcp()` and `net.tls()` create outbound clients.
- `net.udp()` supports local UDP binding and datagrams.
- `net.websocket()` creates outbound WebSocket clients.
- HTTP response parsing, JSON, and secure XML helpers are included.
- `file.write`, `append`, `read`, `exists`, `mkdir`, `list`, and `delete` provide identity-isolated UTF-8 text storage under `Scripts/Data`; `file.write_table` and `file.read_table` persist JSON-compatible Lua hash tables and arrays.

## Utilities

The API includes timers, persistent storage, shared variables, regular expressions, exact decimal and 64-bit integer helpers, ISO-8601 date/time calculations, Base64, URL encoding, UUIDs, SHA-256, HMAC-SHA256, legacy MD5, semantic-version comparison, token helpers, and mIRC formatting helpers.

## User interface extensions

Scripts may add aliases, macros, command functions, themed fixed-size dialogs, context-menu entries, and audio playback from user-approved folders. Dialogs support labels, status text, text boxes, lists, checkboxes, buttons, aligned rows, enabled state, explicit widths and margins, and change/click/selection events. Lua dialogs intentionally cannot be resized, minimized, or maximized.

See also [[Creating Providers]].
