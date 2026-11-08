# For Modders

## Papyrus mod events

Arcane Overdrive sends two mod events any script can register for:

| Event | When |
|---|---|
| `ArcaneOverdrive_Clash` | two projectiles clashed |
| `ArcaneOverdrive_Struggle` | a spell struggle started, changed or ended |

The same news goes out as SKSE messages from the sender `SpellMasteryHeat`.

## Teaching the clashes a new element

The clash rules are plain text. `SpellMasteryHeat Clash Rules.ini` holds what meets what; a mod with elements of its own ships a small rules patch in `Data\SKSE\Plugins\SpellMasteryHeat Clash\`, read after the main rules. **Reload the files** on the Clashes page reads them again while the game runs. A patch can also leave out any spell an overhaul uses oddly.

## DevBench

With [DevBench](https://www.nexusmods.com/skyrimspecialedition/mods/181326) installed, everything can be read and set for testing:

| Key | What it does |
|---|---|
| `inspect kind=spellmasteryheat` | both bars, the stage, the gate, the state and time left, the multipliers, enemies with heat, the hand lights, the visual preset, the cost per frame and per pass, the spells' overcharge, TrueHUD's status, the settings |
| `menu invoke name=spellmasteryheat` | `set=charge`, `set=heat`, `set=stage`, `set=overdrive`, `set=key`, `set=hold`, `set=preset`, `set=visuals`, `set=reload`, `set=setting key=<key> value=<number>` (never saved) |
| `inspect kind=arcaneclash` | clash and struggle counters, designs shown, tinted, spray hits off the main thread |
| `arcaneclash.control` | `counters`, `reload`, `settings`, `show` (play any design in front of the player as a clash would), `bar` (the struggle bar's sample) |
| events `arcaneclash.clash`, `arcaneclash.struggle` | each clash and each struggle change |

## Source

The plugin is built with CommonLibSSE NG and xmake; its off-game tests (`test_heat`, `test_clash`) cover the bars, the gate, the presets, the growth curves and the clash and struggle maths, including an independent double-precision reference for the collision test and a fuzz pass over hostile settings files. GPL-3.0-or-later.
