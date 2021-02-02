
Based on [World of Dungeons][wod], a vastly simplified version of Dungeon
World. The idea if Dungeon World is 5e, then World of Dungons is 1st Edition
and this would be the gold box version.

[wod]: https://johnharper.itch.io/world-of-dungeons

## Character Generation

### Stats

    roll 2d6 ->
        12    => 3,
        10|11 => 2,
        7-9   => 1,
        6-    => 0,

2 attributes + 1 skill chosen randomly

### HP

    1 + CON + int(LEVEL / 2) -> keep highest LEVEL number of dice
    examples:

* 1st Level PC with CON 1 would roll 2 (1 + CON) d6, let's say they get 4, and 6 i
  they would then keeps highest 1 (their level) and have a HP of 6
* Same PC at Level 2, Rolls 3 (1 + 1 + int(2/2)) d6, they get 3,4,6, they
  keep the higest 2, 4 + 6 for a total HP of 10
* Level 3 PC with CON 0, rolls 2 (1 + 0 + int(3/2)), gets 1,6, they keep the
  highest 3 but there are only 2 dice so 1 + 6, total  HP of 7

### Combat

    roll =  2d6
        12 => PC deals damage + 1d6 damage
        10|11 => PC deals damage
        7-9 => PC deals damage, NPC deals damage
        6- => NPC deals damage

    Melee => roll + STR
    Volly => roll + DEX
    Defend => roll + CON (enemy attacks you)


### Magic System

Tempted to leave magic unimplemented (rip out the existing system) until this
becomes better defined. There is a lot of flavor that can be had here but a ton
of exploration.

Need to figure out how to handle additction and withdrawl on top of the affects
of magic. The more you use magic the more you need quicksilver in your system,
the more you suffer when it's removed.

