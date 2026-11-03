# Themes and Palettes

## Application themes

Choose the application theme under **Options → Appearance**. Each theme can retain separate font family and size overrides for input, channels, Server, direct messages, and the nick list. **Reset fonts** removes only that theme's typography override.

Lua receives `theme_changed` after the application theme changes.

## IRC palette

The 32-color IRC formatting palette is global and independent of application themes. Open it with the palette button beside Lua Scripts.

- **Default** is built in and cannot be edited, removed, or reused as a saved name.
- **Save as** creates and selects a named palette.
- **Save** updates the selected named palette.
- **Remove** deletes the selected named palette.
- **Apply** activates the selected palette.

Saved palettes live under `%LocalAppData%\ColorPalettes`.

Use `/color <0-31> <hexvalue>` to change one color or `/palette load <name>` to apply a saved palette.
