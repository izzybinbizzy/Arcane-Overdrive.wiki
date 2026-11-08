# Compatibility

## Spells and overhauls

Spells from any mod fill the bars, grow, burn fiercer, clash and lock like the game's own. There is no patch per mod because nothing is patched:

- No plugin file and no record edits, so nothing for an overhaul to conflict with, and load order does not matter.
- Everything is read off a spell's own data, never its name alone: its school, how it is delivered (aimed, held or touch), its projectile, whether it harms, and its cost.
- The bonus is one multiplication after every perk, so perk overhauls stack cleanly. Perk overhauls that replace the game's effects with scripted ones are handled the same way.
- A projectile whose spell harms nobody is never touched, so an overhaul's trick spells (teleports, markers, scripted helpers) keep working.

**Tested in game beside** the perk overhauls Ordinator, Path of Sorcery and Paths of Empyrean, and the spell mods Lost Grimoire, Shadow Spell Package, Gods and Worship, Darenii's spells and Odin: both bars rise, the bonus lands, bolts clash.

### How a spell's element is read

1. The game's own fire, frost and shock keywords.
2. What the target resists.
3. An element word in the overhaul's own keywords - Natura's water, wind and stone, Mysticism's and Odin's sun, Shadow Spell Package's shadow.
4. The color of the spell's own light.
5. Its school; Arcane for everything else.

Few spells carry the game's element keywords, so the later steps matter. Counted off the plugins in 2026 (harmful effects that fire a projectile / those with a game element keyword): the base game 347 / 125, Arcanum 501 / 194, Requiem 341 / 110, Mysticism 204 / 43, Paths of Empyrean 183 / 71, Apocalypse 181 / 60, Odin 108 / 24, Lost Grimoire 102 / 37, Ordinator 93 / 13, Thunderchild 93 / 18, Natura 71 / 1 (all 46 caught by its element words, step 3), Triumvirate 71 / 11, Stormcrown 49 / 18, Shadow Spell Package 47 / 0, Path of Sorcery 25 / 2. Many spells with no element tag really have none - paralysis, fear and drains - and fall to Arcane by design.

### What can clash

Read across 47 spell plugins (3,240 harmful effects that fire something): 1,384 spells with 612 projectile looks can cross another - bolts and balls, lobbed spells, arrows and thrown bound weapons, beams, sprays and streams, and the dragon breaths. Left out: 20 mist looks (clouds, gusts, vapour waves and shout pushes), 255 touch and aura spells flying an invisible carrier, and 4 whose mesh is missing from their own mod.

A mod with elements of its own can be taught to the clashes with a small patch in the `SpellMasteryHeat Clash` folder ([For Modders](For-Modders)).

## VFX replacers

The growth, the red zone and the clashes work on whatever spell art your game loads, so a replacer's look carries through. The clash designs use textures of their own under their own folder, so a mod that replaces the game's shared glow textures cannot make them vanish.

## Spell lighting

- **Illuminated - Spell Lighting NG** and **RELight - Spell Lighting NG** - the hand lights they make are the ones Arcane Overdrive grows with your Heat, scaled from a remembered base so it never fights their sliders. Neither is needed.
- **Any lighting setup** - the clash light shines on ENB, Community Shaders (Open Shaders, Bottled Shaders) and Vanilla alike; the particle lights shine where ENB's or Community Shaders' particle lights are on.

## Interface and aiming

- **TrueHUD** - optional; see [The Bars](The-Bars). One mod at a time can hold its special bar.
- **Reticle Arcs** - optional; see [The Bars](The-Bars).
- **True Directional Movement** - optional; with its target lock on, TDM aims your bolts and auto lock leaves them to it.
- **powerofthree's Tweaks** - optional; other mods' spells are named more surely for the clash designs.
- **DevBench** - optional; the bars and every setting can be read and changed through it.

## Mods that touch nearby ground

- **Accurate Projectile Collision** and **Precision** change how spells hit bodies; clashes happen between spells before they hit anything.
- **Magic Duel - Reborn** is a scripted duel minigame where you alternate attack keys - a different idea; running both, both may start on the same cast.
- **Shalidor's Mirror Redux** reflects spells; a reflected spell stays a fair target for a clash.
- No other mod makes spells collide with each other in the air.

## Skyrim VR

A separate **Arcane Overdrive - VR** download goes over the main one. SKSE Menu Framework, TrueHUD and Reticle Arcs have no VR versions, so on VR there is no menu and no bar: the settings are in the settings files, Overdrive is automatic, and your hand lights show your Heat. The VR build is compiled and checked from outside but has not been played.

A build on the wrong game (the SE / AE file on VR or the VR file on SE / AE) switches itself off and shows a box at game start naming the download to install instead.
