# Tokyo Night Transparent

![Preview](./Preview.png)

A [Zed](https://zed.dev) theme: the **Tokyo Night** palette with a
transparent / blurred UI.

Editor, panels, tabs, and terminal are translucent so the window blurs your wallpaper
behind a deep Tokyo-night glass; menus and popovers stay solid for legibility.

## Install

Once published: open the Zed extension store (`zed: extensions`), search
**Tokyo Night Transparent**, install.

Manual / local:

```
cp themes/tokyo-night-transparent.json ~/.config/zed/themes/
```

then pick **Tokyo Night Transparent** in the theme selector (`ctrl-k ctrl-t`), or pin it:

```jsonc
// settings.json
"theme": "Tokyo Night Transparent"
```

## ⚠️ Transparency is platform-dependent

The blur/transparency is driven by the theme key `"background.appearance": "blurred"`.
This relies on Zed's window-transparency support, which is **most reliable on macOS**
and may not render on some Linux/Windows setups or older Zed builds — this is a Zed
limitation, not a theme bug. See
[zed-industries/zed#38995](https://github.com/zed-industries/zed/issues/38995).

If the window stays opaque, the colors still work; you just lose the see-through effect.

## Tuning the tint

The window tint is `#1a1b2699` (Tokyo Night `bg` at ~60% alpha). To make it
darker/lighter, change the alpha on these keys together so they stay in sync:

- `background`
- `status_bar.background`
- `title_bar.background`
- `title_bar.inactive_background`

Menus / popovers / pickers are solid `#1a1b26` (`surface.background`,
`elevated_surface.background`). The editor, panels, and tab bar are fully transparent
(`#00000000`) and inherit the window tint.

## Syntax colors

Mapped to the original Tokyo Night theme values. See [PALETTE.md](./PALETTE.md).

## Credits

Syntax palette from [Tokyo Night](https://github.com/enkia/tokyo-night-vscode-theme) by Enkia (MIT).
Transparent UI structuring by Ciugiu.

## License

[MIT](./LICENSE)
