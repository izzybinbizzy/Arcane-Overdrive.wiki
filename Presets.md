# Presets

## Difficulty presets

Three presets set how hard the Heat system is to ride. They change the rules, not the reward: the damage bonuses (+4 / +8 / +12%, +25% in Overdrive) are the same in all three. Change any single value and the preset reads **Custom**.

| | Milk Drinker (easy) | Dragonborn (default) | Aedra (hard) |
|---|---|---|---|
| Heat gate | B: Overdrive whenever Heat is below the red line | A: the sweet spot, 50 to 85 | A, a narrow band, 60 to 80 |
| Releasing too hot | cannot misfire | misfire: sputter, Heat drops a stage | misfire, plus a stagger and a bite out of your magicka |
| Heat climbs / cools | 70% / 130% | 100% / 100% | 130% / 80% |
| Overdrive charge builds | 130% | 100% | 80% |
| Overdrive burst / Burnout | 8 s / 6 s | 6 s / 10 s | 5 s / 14 s |
| Burnout penalties | none | magicka regenerates at 40% | magicka at 25%, spells 15% weaker |
| Enemy mages build heat | no | no | yes |

Gate C (focus) is in no preset; it can be chosen in the advanced settings file.

## Visual preset

Beside the difficulty, a **Visual preset** decides how much the mod puts on screen:

- **Full** - every effect on.
- **Performance** - the costliest effects off. By default: your explosions growing, the Overdrive flare, the red-zone sparks, the lingering embers, afterglows and smoulders, and the clashes' own designs, their light and their particle lights.
- **Custom** - shown when you change one of those effects yourself.

Which effects Performance turns off is yours to pick: one line each in the `[Performance]` section of `SpellMasteryHeat Advanced.ini`. Scorch and frost marks are never in it - they are gameplay, not decoration.

Measured in game, the whole mod costs about 0.04 ms of the main thread a frame (a 60 fps frame is 16.7 ms). What costs frames in a big fight is screen coverage - large effects and doubled explosions - which is what Performance trims.
