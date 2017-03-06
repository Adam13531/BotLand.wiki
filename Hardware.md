* The slot cost is always equal to the tier (for now)
* All stats are subject to change
* Artillery has a maximum range of 12, however, it is limited by the bot's view distance (5 tiles, or 7 tiles with sensors activated).

Table of Contents
=================

* [Armor](#armor)
* [Artillery](#artillery)
* [Cloaking](#cloaking)
* [EMP](#emp)
* [Inferno Lasers](#inferno-lasers)
* [Inferno Zapper](#inferno-zapper)
* [Landmines](#landmines)
* [Lasers](#lasers)
* [Melee](#melee)
* [Missiles](#missiles)
* [Acceleration Missiles](#acceleration-missiles)
* [Reflect](#reflect)
* [Regen](#regen)
* [Repair](#repair)
* [Area Repair](#area-repair)
* [Shield](#shield)
* [Stunning lasers](#stunning-lasers)
* [Teleport](#teleport)
* [Thrusters](#thrusters)
* [Vampiric Lasers](#vampiric-lasers)
* [Zapper](#zapper)

## Armor
> Makes your bot able to absorb damage

| Tier | Damage Reduction |
| --- | --- |
| 1 | 5% |
| 2 | 10% |
| 3 | 15% |

## Artillery
> Fires a long-range projectile at the target. Artillery has a minimum range of 5 and doesn't land immediately. It also inflicts a small amount of splash damage

| Tier | Min Range | Max Range | Impact Damage | Splash Damage |
| --- |  --- |  --- |  --- |  --- |
| 1 | 5 | 12 | 300 | 10 |
| 2 | 5 | 12 | 400 | 20 |
| 3 | 5 | 12 | 500 | 30 |

## Cloaking
> Temporarily makes your machine invisible. All damage dealt while cloaked is decreased.

| Tier | Duration | Cooldown | Damage dealt reduction |
| --- | --- | --- | --- |
| 1 | 3 | 8 | 40% |
| 2 | 4 | 8 | 40% |
| 3 | 6 | 8 | 40% |

Bots can attack, move, teleport, etc. while cloaked. There are some soft counters to cloaking:
 * Area-of-effect abilities like Zapper or Artillery
 * Fiery weapons like Inferno Zapper and Inferno Lasers. When a cloaked bot is on fire, it is made visible.
 * Blind-firing weapons. All lasers can be fired without specifying a target via the API "fireLasers(DIRECTION)". You as a player can see the cloaked bots, so if you know they're always to the right or left of you, you can say "fireLasers('left');" and still hit cloaked bots.
 * Moving into cloaked bots will decloak them.

## EMP
> Temporarily disables the specified hardware for all enemies within range. If an EMP'd bot attempts to use that hardware, they will lose their turn.

| Tier | Range | Duration | Cooldown |
| --- | --- | --- | --- |
| 1 | N/A | N/A | N/A |
| 2 | N/A | N/A | N/A |
| 3 | 5 | 2 | 8 |

## Inferno Lasers
> Allows you to fire lasers that set the target on fire!

| Tier | Range | Damage | Burn Time |
| --- | --- | --- | --- |
| 1 | 3 | 100 | 1 |
| 2 | 4 | 150 | 2 |
| 3 | 5 | 200 | 3 |

## Inferno Zapper
> Temporarily enables an electric field around your bot, dealing damage to enemies at close range, while setting them on fire. Note: bots diagonally adjacent to yours will only take ½ of the normal damage.

| Tier | Burn Time | Duration | Cooldown | Damage |
| --- | --- | --- | --- | --- |
| 1 | 2 | 3 | 8 | 100 |
| 2 | 2 | 4 | 8 | 150 |
| 3 | 3 | 5 | 8 | 150 |

## Landmines
> Lays landmines that explode on enemy machines

| Tier | Damage | Life Time |
| --- | --- | --- |
| 1 | 500 | 11 |
| 2 | 500 | 14 |
| 3 | 500 | 17 |

## Lasers
> Allows you to fire lasers in cardinal directions

| Tier | Range | Damage |
| --- | --- | --- |
| 1 | 3 | 200 |
| 2 | 4 | 300 |
| 3 | 5 | 400 |

## Melee
> Close-range, heavy-damage weapon that grants the ability to charge. Charging will close a one-tile gap between you and your target, but only if the target is two tiles away in a cardinal direction (i.e. you can't charge right in order to hit an enemy above you).

| Tier | Damage | Charge cooldown |
| --- | --- | --- |
| 1 | 350 | 7 |
| 2 | 450 | 4 |
| 3 | 550 | 4 |

## Missiles
> Fires missiles at bots within a certain range

| Tier | Range | Damage |
| --- | --- | --- |
| 1 | 3 | 200 |
| 2 | 3 | 250 |
| 3 | 4 | 300 |

## Acceleration Missiles
> Consecutively firing these missiles lowers their cooldown. Performing other actions resets their cooldown.

| Tier | Range | Damage | Initial cooldown | Acceleration rate | Minimum cooldown |
| --- | --- | --- | --- | --- | --- |
| 1 | 3 | 200 | 2.0 | 0.3 | 0.6 |
| 2 | 3 | 250 | 2.0 | 0.3 | 0.6 |
| 3 | 4 | 300 | 2.0 | 0.3 | 0.6 |

## Reflect
Temporarily reflects missiles and lasers

| Tier | Chance | Duration | Cooldown |
| --- | --- | --- | --- |
| 1 | 55% | 4 | 9 |
| 2 | 65% | 5 | 9 |
| 3 | 75% | 6 | 9 |

## Regen
> Regenerates life each turn

| Tier | Heals |
| --- | --- |
| 1 | 5 |
| 2 | 15 |
| 3 | 30 |

## Repair
> Repairs an ally bot

| Tier | Heals | Range |
| --- | --- | --- |
| 1 | 50 | 1 |
| 2 | 100 | 1 |
| 3 | 150 | 1 |

## Area Repair
> Repairs all allies within a certain range.

| Tier | Heals | Range | Cooldown |
| --- | --- | --- | --- |
| 1 | 50 | 3 | 8 |
| 2 | 100 | 3 | 8 |
| 3 | 150 | 3 | 8 |

## Shield
> Creates a shield to absorb damage

| Tier | Absorbs | Duration | Cooldown |
| --- | --- | --- | --- |
| 1 | 300 | 10 | 6 |
| 2 | 400 | 12 | 6 |
| 3 | 500 | 12 | 6 |

## Stunning lasers
> Allow you to fire lasers that stun the target. Stunned targets will have an extra turn of cooldown applied as long as they weren't already stunned. You cannot stun-lock a target.

| Tier | Range | Damage |
| --- | --- | --- |
| 1 | 3 | 100 |
| 2 | 4 | 150 |
| 3 | 5 | 200 |

## Teleport
> Teleports you to the target location.

| Tier | Range | Cooldown |
| --- | --- | --- |
| 1 | N/A | N/A |
| 2 | 5 | 10 |
| 3 | N/A | N/A |

## Thrusters
> Passively lowers post-movement cooldown.

| Tier | Cooldown |
| --- | --- |
| 1 | 17% |
| 2 | 34% |
| 3 | 50% |

## Vampiric Lasers
> Allows you to fire lasers that regenerate life upon hit

| Tier | Range | Damage | Life Steal |
| --- | --- | --- | --- |
| 1 | 3 | 140 | 30% |
| 2 | 4 | 225 | 30% |
| 3 | 5 | 300 | 30% |

## Zapper
> Temporarily enables an electric field around your bot, dealing damage to enemies at close range. Note: bots diagonally adjacent to yours will only take ½ of the normal damage.

| Tier | Damage | Duration | Cooldown |
| --- | --- | --- | --- |
| 1 | 250 | 4 | 9 |
| 2 | 300 | 5 | 9 |
| 3 | 350 | 6 | 9 |