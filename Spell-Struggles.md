# Spell Struggles

Sprays, held beams and breaths that meet head on **lock together and push**. Whoever has the higher magic skill drives the meeting point back toward the other caster and breaks through.

## How a struggle works

- **What locks:** sprays (Flames, Frostbite, Sparks and their kin, poison and blood sprays included), held beams and dragon breaths. Fire and frost lock too. Two casters who are not you can lock as well.
- A spray or breath holds a struggle only while it is aimed at the other stream.
- While locked, each stream stops at the meeting point: what lies past it takes no damage. A locked beam keeps its full reach, so its front can move again.
- Two held streams that do not lock pass through each other - a held stream is one beam the game will not let collide.

## Who wins

- **The higher magic skill always wins** (on by default).
- **Surges** (off) let a side that has been pushed far back surge once.
- **Breakthrough:** the loser's cast breaks and they stagger (never a dragon). **Finishers** (off, experimental) throw the loser's body away from the winner. Messages say who overwhelmed whom.

## Overdrive Breakpoint

Release Overdrive while you are locked and your stream **shoves the meeting point** a quarter of the way toward your foe's hands - and harder (1.6 times) if you time it within 0.15 seconds of the meeting point's pulse, which beats every 1.2 seconds. For the rest of your Overdrive your stream pushes **twice as hard**.

This ties both bars into the duel: build your charge before the lock, then spend it at the right moment. Breakpoint was picked from five struggle-bar ideas drawn for the update (the others - the Crucible, Resonance Lock, Steam Gauge and Reticle Ring - were not built). Its four numbers (`Breakpoint`, `BreakpointShove`, `BreakpointBeat`, `BreakpointPower`) are in the `[Power]` section of `SpellMasteryHeat Clashes.ini`, with an on / off switch on the Spell struggles page.

## The struggle bar

While you are locked, a **struggle bar** (on by default) shows the fight:

- the two streams in their spells' light colors, meeting at a knot that moves toward the weaker caster;
- a compass diamond at the meeting point, pulsing on the beat you time Breakpoint to;
- your Overdrive charge as a ring at your end of the bar, in your Heat's colors;
- a flash and a wave when Breakpoint is released.

**Preview the bar** on the Spell struggles page plays a six second sample. The casters' **names** over the bar and their **skills** under it are each a separate switch, both off by default.

The bar is drawn through SKSE Menu Framework's HUD layer, starting from Crossfire's struggle-bar drawing.
