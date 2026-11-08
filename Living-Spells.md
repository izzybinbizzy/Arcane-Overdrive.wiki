# Living Spells

Arcane Overdrive changes how your spells look and behave as your bars move: they grow with your charge, misbehave when you run too hot, snap into focus in Overdrive, and leave traces behind.

## Growth with the Overdrive bar

As the Overdrive bar fills, your spells grow from their normal size to **double** at a full bar (the growth limit is a setting), easing in rather than jumping. Overdrive holds them at full size; in the Burnout they return to normal.

| Part of the spell | What happens |
|---|---|
| Casting art in your hands | grows, and its animation runs faster |
| Bolts, balls, sprays in flight | grow and run faster |
| Beams | run fiercer but do not grow - a longer beam would reach past its target |
| Explosions, runes, walls and clouds you cast | grow as they appear; by default each keeps 75% of the growth of the moment it was made |
| The fire, frost or sparks your spell leaves on a target | burn faster |

Only the player's own spells, explosions and hazards are grown.

A plugin can change how big and how fast an effect plays, but not how many particles it throws (the game library exposes no emitter settings), so the extra drama comes from scale, speed and the effects described below.

## The red zone

With Heat past the red line and Overdrive not running, your spells turn **erratic** (**Wild in the red**):

- their size pulses unevenly, mostly small dips with the odd swell;
- their animation races and stalls;
- now and then a spell blinks out for a moment (at most one step in five at the deepest), and your hand lights blink with it.

The deeper into the red, the wilder it gets. **Sparks in the red** makes your hands spit sparks now and then, in the look of the spell you hold: embers for fire, ice glints and cold mist for frost, arcs for shock, glints for everything else.

## Overdrive focus

The moment Overdrive fires, your spells **draw in and swell back** (**Overdrive focus**): they pull small, then grow past full size and settle within about half a second. An **Overdrive flare** plays at your hands as it goes: a vortex spins down into each hand and a white-hot star flares where it meets. For the rest of the burst everything is steady - full size, no jitter.

## Burnout sputter

During the Burnout your spells flicker in and out (**Spells flicker out in burnout**), and a misfire sputters them for a moment the same way.

## Lingering effects

Heavy casting leaves traces, each with its own switch and each lasting longer the hotter you are:

- **Hand embers** - after heavy casting (Hot or hotter), embers keep falling from your hands for a few seconds.
- **Hand afterglow** - your hand's light fades out slowly instead of going off.
- **Hit afterglow** - the spot where your spell hits keeps a fading light (from Warm on), with a strength setting of its own.
- **Smoulder** - whoever your spell hits smoulders for a moment: smoke, frost or sparks.

## Scorch and frost marks

From Overheating on, fire and frost spells leave a burning or frozen patch on the ground for 8 seconds. With **Marks hurt** on, enemies standing in it take damage (5 a second in the game test); never you, your followers, your summons or anyone not fighting you. The marks are gameplay, so the Visual preset never turns them off.

## Hand lights

Arcane Overdrive does not light your hands itself when another mod already does. With **Light growth** on, the casting-hand lights made by spell-lighting mods (Illuminated, RELight or any other) grow brighter and wider with your Heat, dip when the Burnout starts and come back as it ends. They are scaled from a remembered base value, so they never fight that mod's own brightness sliders.

With **Hand glow** on, a hand that no other mod lights gets a soft glow of its own from Warm on, in the color of the spell's element.
