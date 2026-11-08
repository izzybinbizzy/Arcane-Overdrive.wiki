# Clash Designs

Every clash bursts in a **design** of its own family, in the colors of the spells that made it. A black-red Coldharbour flame bursts black-red; an orange lightning bolt crackles orange. Designs work on spells from any mod: the family is read off a spell's keywords, name and light color, and each design is tinted with the spell's own light.

## The sixteen families

| Family | Design | What you see |
|---|---|---|
| Fire | Flame burst | a ball of flame bursts and rolls upward, tongues of fire lick out, embers spray and fall, black smoke rises after |
| Frost | Ice shatter | a star of ice cracks, shards tumble out and skitter on the ground, frost wisps spin, cold mist sinks and snow drifts |
| Shock | Discharge | forked lightning cracks out every way, bolts strike the ground, small arcs crawl over the spot, sparks streak off - no ring of light |
| Poison | Toxic splash | a green splash, drops that arc and fall, sickly wisps and a rising cloud of gas |
| Water | Splash | a crown of water bursts up, droplets fall hard, a ripple of light runs out, a fine mist hangs |
| Blood | Blood burst | dark streams whip out and fall, heavy drops spatter, a red mist - nothing glows but a dull red core |
| Sun | Radiant flare | a white-gold star flares with long spikes, rays turn, a halo opens, motes of light rise |
| Astral | Starburst | stars burst out and twinkle, two rings ripple, star dust drifts |
| Shadow | Void collapse | ink-black smoke is dragged into a spinning point, a purple rim burns, then it winks out |
| Necrotic | Spirit scatter | spirits of smoke tear loose and rise, pale wisps unfurl, ash flakes drift down |
| Wind | Gust | a spiral of air spins out, long streaks tear past, dust and grit are thrown up |
| Earth | Rubble | stones burst out and bounce, pebbles scatter, a clod of dirt and one small puff of dust |
| Arcane | Unravel | a rune circle flares and spins down, threads of magic unwind and are pulled in, a star snaps shut |
| Absorb | Drain unravel | the drained life streams back toward both casters as glowing threads around a small turning rune |
| Physical | Splinter | an arrow or thrown blade bursts into spinning wooden splinters, metal sparks and dust |
| Force | Swat | a shout knocks the spell aside: gusts tear outward and a wave throws up a ring of dust |

### How a spell's family is chosen

The family is a look only; who wins is still decided by the fighting element (see [Clashes](Clashes)). In order: an arrow is Physical, a shout's force is Force; then the game's fire, frost and shock keywords and the overhauls' own (water, wind, stone, sun, shadow, poison); an absorb spell is Absorb; then words in the spell's name (Physical, Absorb, Blood, Shock, Necrotic, Shadow, Sun, Astral, Poison, Water, Wind, Earth, Fire, Frost; "storm" counts as Shock), then its element, then what the target resists, then the hue of its light; Arcane catches the rest. With powerofthree's Tweaks installed, other mods' spells are named more surely.

## Special pairs

When two particular kinds meet, both bursts play smaller and the pair's own effect plays on top:

| Pair | Effect | What you see |
|---|---|---|
| Fire + Frost | Steam | a roaring white column of steam with hissing droplets, the last embers quenched |
| Fire + Shock | Plasma | a violet fireball crawling with lightning that pops into sparks |
| Frost + Shock | Shatter storm | ice shards blasted out with arcs jumping between them |
| Sun + Shadow | Eclipse | a black heart swallows a burning gold corona, then snaps shut in a flash of gold |
| The same spell meeting itself | Resonance | the two fuse in a white-hot surge, rings ripple out (none for lightning) and the spell's own burst blooms half again as big |

Resonance is the same **spell** meeting itself (Fireball and Fireball), not merely the same element. A spell struggle shows at most one design a second while its sparks grind, so a long lock does not flood the screen.

## The clash light

Each design hangs one **real light** where the spells met, in the spell's color: up in a few hundredths of a second, flaring and fading out over about a second and a quarter. It lights the ground, the smoke and the casters on every setup - Vanilla, ENB and Community Shaders. A spell with no light of its own (an arrow) takes its design's color. **Clash light** sets how strong it is.

**Particle lights:** the meshes carry invisible light-carrier layers at the burst and on the flying pieces. ENB's complex particle lights and Community Shaders' particle lights turn them into small lights; they are hidden when the switch is off.

## How the effects are built

- Every design is a game effect mesh with layers of particle systems, built from the game's own one-shot impact effects (which play from the moment they spawn).
- They follow the techniques of the best particle mods (studied on 1,231 effect meshes of the game, Embers XD, Kittytail's VFX Edits, Inferno and Arctic): distance thinning, a bound update and the game's cheap color fade on every system; soft edges sized to the particle; no depth writes and no double-sided cards; glows, sparks and flames drawn as added light, smoke, dust, stone and blood blended and lit by the scene. Each mesh holds 24 to 135 particles; the builder refuses any mesh over 160.
- Every texture is the mod's own (reworked from the sources below) under its own folder, put through Cathedral Assets Optimizer to BC7 with full mipmaps.

## Where the art comes from

- **Brackeys VFX Bundle** (CC0 - Kenney, Picster, Thomas Iche, CodeManu): glows, sparks, a flash, a swirl, a splatter.
- **Unity Labs' free VFX flipbooks** (CC0, Thomas Iche at Unity): fireballs, flames, smoke, mist and dust.
- **Skyrim's own effect art**, reworked: fire, ice crystals, frost wisps, splashes, blood streams, necromantic smoke, magic wisps, the rune circle, lens flares.
- **Rendered in Blender** where nothing free fitted: forked lightning and crawling arcs, ice shards, stones and wood splinters.

Checked and not used: CGHEVEN's flipbooks (their licence forbids shipping the files inside a mod), Kronbits' 1000 Particles and PVFX Foundry Thirteen (too low resolution for Skyrim), and packs whose licence forbids redistribution or states none.
