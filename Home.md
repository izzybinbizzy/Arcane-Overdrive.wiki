# Arcane Overdrive

**Arcane Overdrive** is an SKSE plugin for Skyrim Special Edition and Anniversary Edition by izzydoingit. Casting builds two bars: **Heat**, the strain of casting fast, and **Overdrive**, the charge you build toward a burst of raw power. Spells grow fiercer as the charge fills, turn erratic when you run too hot, and fuse or cancel when they meet another spell in the air.

The plugin adds no plugin file, no scripts and nothing to your save. Every spell, perk and magic overhaul works with it out of the box, because it reads each spell's own data instead of patching records.

> This wiki describes the mod as it is being built. Numbers given here are the defaults; nearly all of them can be changed in game or in the advanced settings file.

## Pages

| Page | What it covers |
|---|---|
| [Heat and Overdrive](Heat-and-Overdrive) | The two bars, the stages, the Heat gate, misfires, Overdrive and Burnout, the damage bonus |
| [Presets](Presets) | Milk Drinker, Dragonborn and Aedra, and the Visual preset |
| [Living Spells](Living-Spells) | Spells that grow with the charge, the red zone, the Overdrive focus, lingering effects, scorch and frost marks, hand lights |
| [Clashes](Clashes) | Spells colliding in the air, who wins, auto lock and the head-on catch |
| [Clash Designs](Clash-Designs) | The sixteen clash families, the special pairs, the clash light and where the art comes from |
| [Spell Struggles](Spell-Struggles) | Locked streams and beams, Overdrive Breakpoint and the struggle bar |
| [The Bars](The-Bars) | TrueHUD's special bar and Reticle Arcs |
| [Settings](Settings) | The in-game menu, the settings files and what lives where |
| [Compatibility](Compatibility) | Overhauls, how a spell's element is read, mods that touch the same ground, VR |
| [For Modders](For-Modders) | Mod events, SKSE messages, rules files and DevBench |
| [Credits](Credits) | Authors whose work, tools and art the mod builds on |

## At a glance

- **Requirements:** SKSE and Address Library for SKSE Plugins. SKSE Menu Framework gives the in-game menu (without it the mod runs on its settings files). For a bar on screen: TrueHUD or Reticle Arcs; without either, the lights on your hands still show your Heat.
- **Optional:** True Directional Movement (its target lock aims your bolts), powerofthree's Tweaks (surer spell names for the clash designs), DevBench (read and change everything for testing).
- **Game versions:** Skyrim SE / AE. A separate VR build exists (see [Compatibility](Compatibility#skyrim-vr)).
- **Source:** this repository, GPL-3.0-or-later.
