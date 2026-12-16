# hyprland pimp-module

[PimpMyRice](https://github.com/daddodev/pimpmyrice) module for [Hyprland](https://hypr.land). It needs Hyprland 0.55 or newer with a Lua config (`hyprland.lua`).

## Set up

```bash
pimp module install hyprland
```

On every theme apply the module writes `pimp.lua` to `$XDG_CONFIG_HOME/hypr`, which defaults to `~/.config/hypr`. It sets gaps, borders, opacity, rounding, blur, shadow, animations and the cursor. When the [hyprbars](https://github.com/hyprwm/hyprland-plugins/tree/main/hyprbars) plugin is loaded, it also themes the title bars and adds close, fullscreen and float buttons.

Remove those settings from `hyprland.lua`, then load the file near its end:

```lua
require("pimp")
```

Hyprland reloads the config when the file changes.

## Options

The module reads these base style keys: `gaps`, `border`, `opacity`, `blur`, `shadow`, `animations`, `titlebar`, `padding`, `font.normal` and `cursor`. `animations.style` names a bezier curve: Hyprland's `default`, or `overshot`, which the module defines. Title bars show when `titlebar.enabled` is true.
