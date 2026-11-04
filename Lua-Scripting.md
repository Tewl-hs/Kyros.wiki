# Lua Scripting

The portable release includes `xvaliant-theme.lua` and registers it as the default active transcript theme when the release initializes or migrates its script registry. Other bundled examples remain opt-in, and provider development scripts are excluded from the public package.

The bundled `bad-word-moderation.lua` example uses fixed-size dialogs and isolated table files to maintain a per-channel phrase list. Load it and enter `//badwords <channel>`, or use `//badwords` from a channel window. It demonstrates checkboxes, list selection, enabled buttons, whole-word matching on control-stripped text, rank checks, warn-first moderation, temporary bans, and action rate limiting.

Use `input(line)` or `input(target, line)` when a script needs to process text as though it were entered in a Kyros input box. This can invoke client commands and Lua aliases/macros with normal `${variables}`, `{identifiers}`, command functions, positional macro arguments, and window context. Lua input cannot execute `/lua` directly or through an expansion, and nested execution is limited to eight levels.

The sandboxed `file` API gives each script a separate identity-hashed directory under `Scripts/Data`. Scripts can create nested directories and UTF-8 text files, list and delete files, and persist JSON-compatible hash tables or arrays with `file.write_table`/`file.read_table`. Absolute/traversal paths, reparse points, executable or script extensions, and excessive storage are rejected.

Kyros runs Lua scripts in a restricted host. Scripts can react to chat events, add commands and menus, store data, create controlled network connections, and register chat providers.

## Managing scripts

Open **Lua Scripts** from the toolbar.

- **Load** registers and starts a script. The picker begins in the portable `Scripts` folder but may select an external file.
- **Unload** stops the script, closes its resources, revokes network access, and removes its registration without deleting the file.
- Saving a loaded script reloads it. If the new version fails, Kyros keeps the previous working runtime.

Only one registered script may use a given filename, regardless of folder. The script list shows filenames; hover for the full path.

Equivalent commands are `/lua load|l`, `/lua unload|u`, and `/lua reload|r`.

## Safety

Only load scripts you trust. Scripts are sandboxed, but they may send messages or commands on your behalf and may request network access. Network approval is tied to the script's identity, content fingerprint, transport, host, and port.

Continue with [[Lua API Reference]] or [[Creating Providers]]. The complete authoritative reference is the [Lua Scripting Guide](https://github.com/Tewl-hs/Kyros/blob/main/docs/LUA_SCRIPTING.md).
