# Clashes

Spells and arrows that meet in the air **clash**. The system came from the author's earlier duel mod, Crossfire, and now lives inside Arcane Overdrive on its own **Clashes** page.

## How a clash is found

Every frame, the plugin checks each flying projectile along the whole path it travelled that frame, not just where it ended up, so two fast bolts cannot slip through each other between frames. Bolts, balls, lobbed spells, arrows and thrown weapons all take part. Touch spells and spells that fly an invisible carrier have nothing to meet and are left alone. A projectile whose spell harms nobody (a teleport, a marker, a scripted helper) is never touched, so an overhaul's trick spells keep working.

- **Who clashes:** everyone's projectiles, or only when yours are involved.
- **Allies pass through** each other's spells (on by default).

## Who wins

Each spell is given a fighting **element**, and the clash rules decide what happens when two meet:

- The stronger spell flies on, **weakened** by what it beat, if it is strong enough; otherwise both are destroyed.
- **Opposite elements cancel** - fire and frost wipe each other out.
- **Two lightning bolts** that cross both burst between the casters.
- An **arrow** can shoot an incoming spell down.
- A **shout** such as Unrelenting Force swats spells out of the air.

The full table of every element against every other is on the Clashes page (**What meets what**) and in `SpellMasteryHeat Clash Rules.ini`. A mod with elements of its own can be taught to the clashes with a small patch in the `SpellMasteryHeat Clash` folder (see [For Modders](For-Modders)).

When a spell is destroyed it **bursts** where it was hit. A spell with no explosion of its own bursts like its element (a **stand-in burst**); stand-ins that would push, knock down or flash the screen play their model only. Optionally only harmless bursts are shown. Every clash also plays its family's design (see [Clash Designs](Clash-Designs)).

## Auto lock

Two bolts share the air for only a fraction of a second, so most would miss each other. **Auto lock** makes more of them meet:

- **Auto lock your spells** (on) - on its first frame in the air your bolt is turned toward the chest of the enemy you cast it at: the hostile nearest its path inside a 25 degree cone, within 4,000 units. A spell cast elsewhere is never pulled off course.
- **Auto lock enemy spells** (on) - NPC bolts are turned toward whoever they are fighting.
- **Steer into oncoming spells** (on) - a bolt flying nearly head on at an enemy spell nearby bends toward the point where they would pass (up to 120 degrees a second, within 600 units, when both fly within 20 degrees of the line between them), so near misses meet.
- **Arrows too** (off) - arrows keep their own aim unless this is on.

With True Directional Movement's target lock on, TDM aims your bolts at your target itself and auto lock leaves them to it. NPC packages and AI are never changed - only the projectiles.

The way a projectile is turned in flight was learned from True Directional Movement by Ershin (GPL-3.0), credited in the code.

## Head-on catch

**Head-on catch** (a percent slider, 100% by default, 0% = off, up to 300%) widens how far apart two bolts flying head on at each other can be and still meet: at 100% each bolt reaches 40 units further toward the other inside a 25 degree cone. In the game test, a near miss passing 6 degrees apart did not clash at 0% and did at 100%.

## Settings files

The numbers (the lock cone and range, how hard a bolt can turn, the head-on reach) are in `SpellMasteryHeat Clashes.ini`, each line explained. **Reload the files** on the Clashes page reads them again.
