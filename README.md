# ElvUI HoldToCastFix (Forever)

Fixes **Press and Hold Casting** for ElvUI action bar buttons on **World of Warcraft: Forever** by routing keybinds to Blizzard's native ActionButton frames.

This is the WoW: Forever build of [ElvUI HoldToCastFix](https://github.com/danielbehrens/ElvUI-HoldToCastFix). Use that one for retail.

## The Problem

ElvUI uses `SetOverrideBindingClick()` to redirect keybinds to its LibActionButton frames. This creates synthetic clicks which bypass Blizzard's `TryUseActionButton()` engine function — meaning the Press and Hold Casting feature doesn't work on ElvUI action bars.

## The Fix

HoldToCastFix uses `SetOverrideBinding()` with high priority to route keybinds back to Blizzard's native binding commands (e.g. `ACTIONBUTTON1`). This restores the engine's native press-and-hold re-trigger loop while keeping ElvUI's visual action bars intact.

## Supported Bars

| ElvUI Bar | Blizzard Equivalent |
|-----------|-------------------|
| Bar 1 | ActionButton 1-12 |
| Bar 3 | MultiBarBottomRight 1-12 |
| Bar 4 | MultiBarRight 1-12 |
| Bar 5 | MultiBarBottomLeft 1-12 |
| Bar 6 | MultiBarLeft 1-12 |
| Bar 13 | MultiBar5 1-12 |
| Bar 14 | MultiBar6 1-12 |
| Bar 15 | MultiBar7 1-12 |

## Bar 1 paging

Bar 1 changes page with stances and forms. Hold-to-cast stays active while the game itself pages the bar (Warrior stances, Druid forms, Rogue stealth — anything ElvUI pages with `[bonusbar:N]`).

It is paused, and ElvUI's own keybind handling takes over, while bar 1 is on a page only ElvUI knows about:

- modifier paging such as `[mod:shift] 2`
- paging on `[form:N]`, `[stance:N]`, `[combat]` and similar conditions. ElvUI's Forever default for Priest pages bar 1 on Shadowform this way, so hold-to-cast on bar 1 is paused in Shadowform. The other bars are not affected.

The spell you see on the button is always the spell that fires.

## Installation

1. Install into `World of Warcraft\_forever_\Interface\AddOns\HoldToCastFix`.
2. Ensure ElvUI is installed.
3. Turn on **Press and Hold Casting** in the game's Combat options.
4. Reload your UI (`/reload`).

## Usage

- `/holdtocast` or `/htcf` — Open the configuration panel.
- Select which ElvUI bars to fix, toggle enabled/disabled, and click Apply.

## Requirements

- World of Warcraft: Forever (1.60.x)
- ElvUI

## License

MIT License — see [LICENSE](LICENSE) for details.
