# Heat and Overdrive

Arcane Overdrive tracks two bars for the player (and, if you turn it on, for enemy mages). They work together: one is the reward you build, the other is the price of building it too fast.

## The Overdrive bar

The Overdrive bar is the charge toward a burst of power.

- Every spell fills it by its magicka cost (the cost after your perks). A held spell such as Flames or Sparks fills it for as long as you hold it.
- Staying in one school fills it 50% faster; switching school costs a quarter of it.
- It starts to drain a few seconds after your last cast (by default 5 a second after a 3 second grace).
- How full it is decides how big and fierce your spells look (see [Living Spells](Living-Spells)).
- You can keep one shared bar for every school, or one bar per school. Heat is always shared.

When the bar is full, Overdrive is **ready** - but it only goes when your Heat allows it.

## Heat

Heat is the strain of casting.

- It climbs with every cast: more for the same element again, more for a dual cast, and steadily while you hold a spell.
- It cools as soon as you ease off - by default a quarter of itself every second.

| Heat | Stage | Damage bonus |
|---|---|---|
| 0 - 24 | Cold | none |
| 25 - 49 | Warm | +4% |
| 50 - 74 | Hot | +8% |
| 75 and up | Overheating | +12% |
| past 85 | the **red zone** | +12%, and your spells turn erratic |
| Overdrive | - | +25% |

Measured off the game with a 50-magicka fire spell: one cast a second settles around 53-68 (the sweet spot), one every half second climbs to 88-100 (the red zone), one every two seconds stays under 45.

By default the bonus applies to damage only. It can be widened to **every harmful effect** - drains, slows, paralysis and the like. The highest level a fear, calm or frenzy spell works on stays the spell's own (measured: the bonus does not lift it). The bonus is applied once, after every perk of yours or of a perk overhaul, so it stacks cleanly.

## The Heat gate

How Heat decides when Overdrive may go is the **gate**. Each preset uses one of these (see [Presets](Presets)):

| Gate | Rule | Used by |
|---|---|---|
| **A - The sweet spot** | Overdrive goes only while Heat sits in a band, by default 50 to the red line at 85. Too cold: nothing happens. Too hot: it misfires. | Dragonborn (50-85), Aedra (60-80) |
| **B - Vent** | Overdrive goes any time Heat is below the red line; in the red it simply waits until you cool. It never misfires. | Milk Drinker |
| **C - Focus** | Heat at Hot or above, and either the Overdrive key held or both hands holding a charged spell for about a second. | none - the advanced file only |

**Heat decides when it goes** (on by default) can be turned off: Overdrive then goes the moment the bar is full.

### Releasing Overdrive

- **Automatic** - it goes by itself when the bar is full and the gate allows it.
- **Key press** - the full bar waits for your key. Any key, mouse button or gamepad button can be set; if tapping a key does not register, pick one from the short list beside it.
- **Off** - no Overdrive.

### Misfires

With the key, pressing it past the red line **misfires**: your spells sputter for about half a second and your Heat drops a stage (by 25). With **Backlash** on, a misfire also staggers you and takes 15% of your magicka pool. A misfire never staggers you while mounted, in a kill move or ragdolled.

## Overdrive and Burnout

**Overdrive** lasts 6 seconds at the top bonus. Your Heat is spent as power: it drains away, the erratic red-zone behaviour stops at once, and your spells burn steady at full size.

**Burnout** follows: a 10 second cooldown in which both bars are locked at zero, your spells sputter in and out, and the hand lights dip and come back.

- **Burnout: slow magicka** (on) - magicka regenerates at 40% during the burnout.
- **Burnout: weaker spells** (off) - spells are weaker during the burnout.

## Enemy mages

With **Enemies build heat** on, hostile casters fill bars of their own and take the same bonus. Their Overdrive is always automatic. With TrueHUD, their bar shows on their floating health bars. Only actors hostile to you get a meter.

## What counts

- The spells you cast, from the game or any mod.
- **Healing and ward spells** - off by default.
- **Staves and scrolls** - off by default.
- Shouts and powers never count.
