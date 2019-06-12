# UPDATE (READ THIS)
Almost all of this information is directly in the game as of about May, 2019, and it should be improving as time goes on.

To get to this page, click the ❔ from the script editor: https://imgur.com/VQO6NYR.png


To see the original documentation, expand this:

<details>

# Coding

## Table of Contents

- [Coding](#coding)
  * [Terminology](#terminology)
  * [APIs](#apis)
  * [Miscellaneous](#miscellaneous)
  * [Terminators](#terminators)
    + [Movement](#movement)
    + [Offense](#offense)
    + [Support](#support)
  * [Built-in Functions](#built-in-functions)
  * [Built-in Util Functions](#built-in-util-functions)
  * [Built-in Math Functions](#built-in-math-functions)
  * [Built-in Variables](#built-in-variables)
  * [Built-in Aliases](#built-in-aliases)

## Terminology

* **Terminator**: An action that will stop execution of your code (like a `return` in JavaScript).

In the following example, nothing past `move('right');` will be executed:

    move('right');

    // This code never runs because "move" is a terminator, so the
    // above "move" statement will exit your update function.
    move('left');

## APIs

### update()

Every script **must** include a top-level `update` function. This function will be called every time your bot gets a turn.

    update = function () {
      // Your code executed every turn goes here...
    };

### init()

You may optionally define a top-level `init` function which will only be called once when the phase starts.

*Note: This function will not run any [terminators](#Terminology).*

    init = function () {
      // Your initialization code goes here...
    };

## Miscellaneous

### Directions

When the API requires a `direction`, the possible directions are : `up`, `right`, `down`, `left`, `forward`, and `backward`. `forward` and `backward` are different based on whether you're an attacker or a defender. At the time of writing this, `forward` is the same as `right` for an attacker and `left` for a defender.

### Hardware categories

Hardware is separated into categories. For example, Lasers and Inferno Lasers are both of type "lasers" (obviously). This means that you don't need to change your code if you switch which kind of hardware you're using within a category.

The following code will simply shoot whichever kind of laser you have:

    if (willLasersHit()) {
      fireLasers();
    }

### Missing hardware

If you attempt to use an API that requires hardware that you don’t have, it will be skipped (even [terminators](#Terminology)). For example, if you have this code:

    // This would normally terminate, but if you don't have Lasers
    // equipped, then it will be skipped.
    fireLasers('right');

    // This will always be hit if you don't have Lasers.
    move('left');

### Vision range

Any API that takes in an entity will first check to see if you can sense that entity, meaning they are in your vision range (**5 tiles**) and they are not cloaked.

### Cloaking

Cloaked enemies cannot be sensed unless they're affected by a damage-over-time effect like being on fire.

If there is a cloaked enemy to your right and you call `canMove('right')`, it will return `true` even though you actually can’t move right, because as far as your bot is concerned, there is no bot to the right (because it’s cloaked).

*Note: Attempting to move into a cloaked enemy will uncloak it.*

## Terminators

_To find out_ what _terminators are, read [this](#terminology)._

### Movement

---

##### `move(direction | undefined)`

If a direction is specified, this will attempt to move in that direction. If no direction is specified, this will pick a random valid direction to move in.

---

##### `moveTo(x, y)` OR `moveTo(entity)`

Attempts to find a path to the target location or entity, taking into account revealed enemy mines if they are in the way.

*Note: Remember that your vision range is only 5 tiles, so doing `moveTo(farAwayX, farAwayY)` may not be effective. Try using `canMoveTo` before calling this function.*

---

##### `teleport(x, y)` OR `teleport(entity)`

Teleports your bot to the target location or entity.

*Note: This requires Teleport hardware.*

---

##### `pursue(item|entity)` or `moveTo(item)` or `pursueBot(entity)`

// TODO

---

### Offense

---

##### `fireLasers(direction | entity | undefined)`

If a direction is specified, this will attempt to fire lasers in that direction. This can be used to hit cloaked entities.

If an entity is specified, this will attempt to fire the laser at that entity.

*Note: This requires Lasers hardware.*

---

##### `fireMissiles(entity | undefined)`

If an entity is specified, this will try to fire a missile at that entity. Otherwise, it finds the closest enemy bot and shoots at them.

*Note: This requires Missiles hardware.*

---

##### `fireArtillery(entity | undefined)`

// TODO

*Note: This requires Artillery hardware.*

---

##### `melee(direction | entity | undefined)`

// TODO

*Note: This requires Melee hardware.*

---

##### `zap()`

Enables Zapper for X turns, then Zapper is on cooldown for Y turns.

Zapper is a close-range electrical field that deals damage to enemies at the end of your turn.

*Note: This requires Zapper hardware.*

---

##### `layMine()`

Lays a mine at the current location. Mines can only blow up on enemies. You are capped at a certain number of mines across all bots you own. All mines do the same amount of damage.

*Note: You need Landmine hardware in order to use mines.*

---

### Support

---

##### `cloak()`

Cloaks your bot for X turns, then cloaking is on cooldown for Y turns.

*Note: This requires Cloaking hardware.*

---

##### `reflect()`

Enables reflect shield for X turns, then reflect shield is on cooldown for Y turns. Reflect has a chance to reflect incoming lasers and shields.

*Note: This requires Reflect hardware.*

---

##### `EMP(hardware)`

When using EMP it affects an area. Any bot trying to use the selected hardware in the EMP will be stunned for 2 turns, this only affect enemy bots.

*Note: This requires EMP hardware.*

---

##### `activateSensors()`

// TODO

---

##### `shield()`

// TODO

*Note: This requires Shield hardware.*

---

##### `repair()`

// TODO

*Note: This requires Repair hardware.*

---

## Built-in Functions

_Note: These functions will **NOT** terminate your turn._

---

##### `getX(entity)`

Gets the X coordinate of the specified entity.

---

##### `getY(entity)`

Gets the Y coordinate of the specified entity.

---

##### `canMove(direction | undefined)`

If a direction is specified, this will return `true` if you can move in that direction. If no direction is specified, this will return `true` if you can move in any direction.

---

##### `canMoveTo(x, y)` OR `canMoveTo(entity)`

Returns `true` if you can sense a path to the target coordinates or entity.

*Note: This means if entity is, say, 10 tiles away, this will always return `false` because you can’t sense that far.*

---

##### `canCloak()`

Returns `true` if you can cloak (which means you have the Cloaking hardware and it’s not on cooldown).

---

##### `canZap()`

Returns `true` if you can zap (which means you have the Zapper hardware and it’s not on cooldown).

---

##### `canEMP()`

Returns `true` if you can EMP (which means you have the EMP hardware and it’s not on cooldown).

---

##### `canReflect()`

Returns `true` if you can reflect (which means you have the Reflect hardware and it’s not on cooldown).

---

##### `canLayMine()`

Returns `true` if you can lay a mine (which means you’re not standing on a mine (that you can sense) and you have the Landmines hardware).

---

##### `isCloaked()`

Returns `true` if you’re currently cloaked.

---

##### `isZapping()`

Returns true if you’re currently zapping.

---

##### `isReflecting()`

Returns `true` if you’re currently reflecting.

---

##### `getDistanceTo(x, y)` OR `getDistanceTo(entity)`

Returns the Manhattan distance to the specified target. If you specified an entity that you can’t sense, this will return Infinity.

---

##### `getEntityAt(x, y)`

Returns the `entity` at the given coordinates (if you can sense that entity).

---

##### `isEnemyMineAt(x, y)`

Returns `true` if there’s a mine that you can sense at the given coordinates. You can reveal mines with `revealMines()`.

---

##### `willMissilesHit(entity | undefined)`

If you pass an entity, this will return `true` if you can sense the target entity and it’s within missile range.

If you pass nothing, this will return `true` if there is any enemy entity that you can hit with a missile.

---

##### `willLasersHit(direction | entity | undefined)`

If you pass a direction, this will return `true` if a laser will hit an entity in that direction.

If you pass an entity, this will return `true` if you can hit that specific entity with a laser (which means that if a visible enemy is in between you and the specified entity, this will return `false`).

If nothing is specified, then this will return `true` if firing a laser in any direction will cause the laser to hit.

---

##### `findClosestEnemyBot()`

This returns an `entity` representing the closest enemy bot, or `null` if you cannot sense one.

---

##### `canSense(entity)` or `canSenseEntity(entity)`

Returns `true` if you can sense the target entity (meaning they’re within vision range and they’re not cloaked).

---

##### `exists(anyValue)`

Returns `true` if the value is not `null` and is not `undefined`. This is useful for checking return values of APIs like `findClosestEnemyBot()` to make sure they exist.

---

##### `reduceEntities(entities, REDUCE_BY_MISSING_LIFE)`

Takes in an array of entities and reduces them to the total amount of missing life that they have.

---

##### `getLife(entity)`

Returns the life value of a bot, enemies or allies. You can also use `.life` to get the same values.

---

##### `findEntities(friendlyOrEnemy, type, allowReturningSelf)`

Returns all friendly or enemy entities of a specified type. `allowReturningSelf` says whether the bot finding the entities can be returned if it matches the search parameters or not.

---

##### `findEntitiesInRange(friendlyOrEnemy, type, allowReturningSelf, range)`

Returns all friendly or enemy entities of a specified type within a specific range. `allowReturningSelf` says whether the bot finding the entities can be returned if it matches the search parameters or not.

---

##### `filterEntities(entities, filter1, [filter2])`

Filters a list of entities and returns a single entity based on up to two filters, e.g. "lowest distance" and then "lowest life".

---

## Built-in Util Functions

_Note: These functions will **NOT** terminate your turn._

---

##### `percentChance(number)`

Returns `true “number%”` of the time. For example, if you pass in 50, this will return true half the time. If you pass 100, this will always return true.

---

##### `randInt(inclusiveMin, exclusiveMax)`

Generates a random integer between `inclusiveMin` and `exclusiveMax`.

---

##### `clampNumber(number, lower, upper)`

Clamps `number` within the `lower` and `upper` bounds.

---

##### `size(Array|string)`

Returns the size of an Array or a string.

---

## Built-in Math Functions

_Note: These functions will **NOT** terminate your turn._

---

##### `abs(number)`

Returns the absolute value of `number`.

---

##### `floor(number)`

Returns the largest integer less than or equal to `number`.

---

##### `ceil(number)`

Returns the smallest integer greater than or equal to `number`.

---

##### `round(number)`

Returns the value of `number` rounded to the nearest integer.

---

##### `min(value1[, value2[, ...]])`

Returns the smallest between multiple numbers.

---

##### `max(value1[, value2[, ...]])`

Returns the largest between multiple numbers.

---

## Built-in Variables

| Variables | Description | Type |
| ----------|-------------| -----|
| `sharedA` ... `sharedE` | Variable that is global amongst all your bots. | `undefined` |
| `life` | The Bot's current life. | `integer` |
| `x` | The Bot's coordinate on the X-Axis. | `integer` |
| `y` | The Bot's coordinate on the Y-Axis. | `integer` |
| `arenaWidth` | The width of the Arena. | `integer` |
| `arenaHeight` | The height of the Arena. | `integer` |
| `array1`, `array2` | Special variables that can mutate arrays | `Array` |

## Built-in Aliases

| Alias name | Alias of |
|:----------:|:-----------:|
| `willMoveWork()` | `canMove()` |
| `randomInteger()` | `randInt()` |
| `isDefined()` | `exists()` |
| `distanceTo()` | `getDistanceTo()` |
| `pursueBot()` | `moveTo()` |
| `pursue()` | `moveTo()` |
| `canSense()` | `canSenseEntity()` |
| `EMP()` | `emp()` |
| `canEmp()` | `canEMP()` |
| `count()` | `size()` |

</details>