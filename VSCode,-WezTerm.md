### VSCode

There seems to be a bug in VSCode's Wayland backend which causes the window to not show up when using server-side decorations. So, to run VSCode:

1. Make sure `prefer-no-csd` is **not set** in the niri config
2. Run `code --ozone-platform-hint=auto --enable-features=WaylandWindowDecorations`

### WezTerm

There's [a bug](https://github.com/wez/wezterm/issues/4708) in WezTerm that it waits for a zero-sized Wayland configure event. So, to run it, set this in niri config:

```
layout {
    default-column-width { }
}
```

This empty default column width lets windows pick their own initial width and works around the WezTerm bug.