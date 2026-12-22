## A place for user submitted hacks

### File Managers
`tether-gtk --send FILE...` sends straight to the connected device, or asks which one when several are connected. 
- **Dolphin** "Send with Tether" installed in right-click entry out of the box.
- **Nautilus:** save `#!/bin/sh` + `exec tether-gtk --send "$@"` as `~/.local/share/nautilus/scripts/Send with Tether` and `chmod +x` it.
- **Thunar:** Edit -> "Configure custom actions", command `tether-gtk --send %F`.
- **Luciole:** save `#!/bin/sh` + `exec tether-gtk --send "$@"` as `~/.local/share/luciole/scripts/Send with Tether` and `chmod +x` it. It appears under right-click > Scripts.
- From scripts: `tether send FILE --to "My iPhone"`.
- [Dolphin integration](https://github.com/zackb/tether/issues/82) by @orychalk

### Non-Wayland
- [Ringboard clipboard integration](https://gist.github.com/cfurter/f1b8b0e6c702a26f2c512fce1b1667a1) by @cfurter