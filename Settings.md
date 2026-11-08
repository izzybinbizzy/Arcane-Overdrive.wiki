# Settings

Every part of Arcane Overdrive can be switched off and tuned. The switches a player reaches for live in the in-game menu; every number lives in a settings file with an explanation beside it.

## The in-game menu

Open SKSE Menu Framework (F1 by default) and pick **Arcane Overdrive**. A change is saved the moment you make it and carries over to every save. Without SKSE Menu Framework the mod still runs on its settings files.

| Page | What it holds |
|---|---|
| **Settings** | Enabled; the difficulty preset and the Visual preset; Overdrive (Automatic / Key press / Off), the key, Heat decides when it goes, Misfires, Backlash, the Burnout penalties, one shared bar or one per school; the Bonus and what it boosts; who counts (healing and wards, staves and scrolls, enemies); Display (every visual effect, the bars); "Read the advanced file again" |
| **Clashes** | Clashes on / off, who clashes, allies pass through, the clash rules, auto lock and steering, Head-on catch, the bursts, clash designs, the clash light and particle lights, "What meets what", "Reload the files" |
| **Spell struggles** | Struggles on / off, what locks, who wins, surges, Overdrive Breakpoint, the struggle bar with its preview and labels, breakthrough and finishers |
| **Debug** | your bars and stage right now, what the mod is doing this frame, TrueHUD and Reticle Arcs status, the mod's cost a frame, buttons to set the bars by hand, "Debug log" (each cast written to the log) |

A choice that belongs to a setting sits on the same row, to its right.

## The settings files

All in `Data\SKSE\Plugins\`:

| File | What it holds |
|---|---|
| `SpellMasteryHeat.dll` | the plugin |
| `SpellMasteryHeat.ini` | the menu's switches |
| `SpellMasteryHeat Advanced.ini` | every number, each line explained: how fast the bars fill and cool, the sweet spot's edges, the timings, the bonuses, how big spells grow, how wild the red zone gets, the marks, gate C, and the `[Performance]` list |
| `SpellMasteryHeat Clashes.ini` | the clashes' and struggles' switches and numbers (auto lock, head-on catch, the `[Power]` struggle tuning, effects, `[Debug] Log`) |
| `SpellMasteryHeat Clash Rules.ini` | what meets what: every element against every other |
| `SpellMasteryHeat Clash\` | rules patches for other mods' elements, and the pages' `Translation.json` |

The advanced file is written only when one of its own values changes in game or a key is missing, so a hand edit survives. Edit it while the game runs and press **Read the advanced file again**. Keep your settings files when you update.

Ini, not JSON: a player can edit an ini in Notepad, every line can carry its own explanation, and one stray character does not throw the whole file away.

## Nothing in the save

The mod has no plugin file, no scripts and writes nothing into your save. Both bars start empty after every load, and the mod can be added or removed at any time.
