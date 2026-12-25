# MouseHighlightCircle

MouseHighlightCircle draws a ring around your mouse cursor, so you keep track of it in combat. Built for the 1.12.1 and 3.3.5 clients.

## Changes in this fork

- Your settings save between logins. The addon used to read them before the game loaded them.
- The slash command works on the 1.12.1 client as well as 3.3.5.

## What it does

- Draws a pixelated ring with a transparent centre. You set the size, color and transparency.
- Hides the ring out of combat, while you hold right-click, or while mounted. Each option has its own switch.

## Commands

| Command | What it does |
|---|---|
| `/mhc` | List all commands |
| `/mhc show`, `hide` or `toggle` | Show or hide the ring |
| `/mhc size <8-128>` | Ring size, default 32 |
| `/mhc color <r> <g> <b>` | Color, each from 0 to 1, default 1 1 1 |
| `/mhc alpha <0-1>` | Opacity, default 0.7 |
| `/mhc combat` | Only show the ring in combat, on or off |
| `/mhc rightclick` | Hide the ring while you hold right-click, on or off |
| `/mhc mount` | Hide the ring while mounted, on or off |
| `/mhc status` | Show your settings |

## Good to know

- Set a key under Key Bindings, MouseHighlightCircle, Toggle Circle.

## 1.14.2 support is experimental

The addon loads on the 1.14.2 client. The author has not tested it in game there yet, so expect bugs. Type `/console scriptErrors 1` to show errors. Report them on GitHub or Discord with the error text or a screenshot.

## Credits

- Original addon by [goamania](https://github.com/goamania/MouseHighlightCircle). Donations to goamania (BTC): bc1qlaurnxw4uxslr35jyxl9uzp3m7z02krwxzt9ef
- MIT License, see [LICENSE](LICENSE)
