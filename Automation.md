# Automation

Automation profiles may match an address, port, TLS setting, and optional network name. A matching profile can run startup commands and join saved channels after registration.

## Auto Join

Open the Auto Join dialog, select the profile to edit, and add its channels. Standard IRC prefixes and IRCX `%#` and `%&` channels are supported. Each saved profile keeps its own list.

## Protected placeholders

- `{nickserv_password}`
- `{oper_password}`
- `{nick}`

Passwords are protected for the current Windows user. Do not place passwords directly in scripts, screenshots, logs, or bug reports.

For scripting context values and placeholders, see [[Lua API Reference]].
