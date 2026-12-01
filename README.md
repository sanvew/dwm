# dwm - dynamic window manager

## Patches and features
- [statuscmd](https://dwm.suckless.org/patches/statuscmd/) - utility to signal pressed button and location in status bar
- [stacker](https://dwm.suckless.org/patches/stacker/) - convenient stack manipulation keybindings
- [hide_vacant_tags](https://dwm.suckless.org/patches/hide_vacant_tags/) - display only tags with clients
- [adjacenttag](https://dwm.suckless.org/patches/adjacenttag/) - view and move client to adjacent tag using arrows
- [cursorwarp](https://dwm.suckless.org/patches/cursorwarp/) - move cursor to focused monitor
- [restartsig](https://dwm.suckless.org/patches/restartsig/) - dwm hot reload
- [preserveonrestart](https://dwm.suckless.org/patches/preserveonrestart/) - restore layout (tag/monitor position) after "hot reload"
- [attachasideandbelow](https://dwm.suckless.org/patches/attachasideandbelow/) - spawn new client on the bottom of the stack
- [fixborders(alpha)](https://dwm.suckless.org/patches/alpha/) - make borders opaque
- [swallow](https://dwm.suckless.org/patches/swallow/) - "swallow" terminal window when gui app launches
- [xresources](https://dwm.suckless.org/patches/xresources/) - load font and colors from .Xresources
- [pertag](https://dwm.suckless.org/patches/pertag/) - set layout per tag
- [status2d](https://dwm.suckless.org/patches/status2d/) - statusbar color
- [xrandrhotplug](./.patches/dwm-xrandrhotplug-20261129-1563572.diff) - disables monitor on unplug and moves windows to
  primary monitor

## Installation
Installed into the `~/.local/bin`

```sh
make clean install
```

## Credits
[project home page](https://dwm.suckless.org/)

