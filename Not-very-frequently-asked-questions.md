# Why doesn't the attacker win by destroying all defender bots (instead of being forced to take down the CPU)?
The reason why you don't win as an attacker as soon as you destroy all enemy bots is because there are still ways for you to *lose*, e.g.:

* Being on fire and dying to the fire damage
* Moving into a landmine and blowing up
* Having artillery that's still in the air that was shot by a defender bot that's now dead
* Running out of execution time on the underlying server
* Bad AI - you killed their bots, but then you never make it to the CPU

I consider those scenarios to be wins for the defender because the defender *did* successfully protect their CPU! In general, if you manage to kill all of the defender's bots, you *should* win, but it's not a guarantee.

# How do Thrusters work in Bot Land?

There's been a lot of confusion around how Thrusters work in the game since their in-game description is "Passively lowers post-movement cooldown". Here's an example of how it works: 

- Imagine that every bot runs its code once every 100 ms (this isn't how it works, but just imagine it).
- That means Bot A gets a turn at time 0 ms, then again at 100 ms, again at 200 ms, etc.
- If Bot A equips Thrusters and does anything *other than* move, it'll still follow that timeline.
- If Bot A equips Thrusters and moves, the next cooldown will be X% faster.

Here's a sample timeline following the above rules and showing how Thrusters affect your cooldown:

- Time 0: fire lasers
- Time 100: move right
- Time 160: fire lasers
- Time 260: move left
- Time 320: fire missiles

# How does "blind firing" work against cloaked units?
"Blind firing" is a property of directional attacks that allows you to hit a cloaked target even if you can't see that target. For example, if you are just above a cloaked bot and you call `fireLasers('down');`, your Lasers will indeed hit that cloaked bot. Likewise, calling `melee('down');` would also hit that bot.

Neither case will *decloak* the target though. The only way to decloak an enemy is to try moving into it. Lighting it on fire will only make it visible (while it's on fire) rather than decloaking the enemy.

For a very unusual edge-case scenario, suppose you have this situation:

![Cloaked bot before CPU](https://i.imgur.com/01XVFUb.png)

Here, we see the bot on the left is punching a cloaked bot even though it called `melee()` with no specific direction provided. What's *really* happening is this:

1. The bot on the left sees the CPU two tiles away from it.
2. Having Melee grants the Charge ability, which lets you move and punch at the same time if the target is two tiles away from you in a single direction. This means that the bot does have a valid target for Melee.
3. When you call the `melee` API, it will resolve to `melee('right');` since it can see the CPU even though it can't see the bot between the two of you.
4. Calling `melee('right');` is blind-firing Melee and will hit whatever is to your right, which in this case is the cloaked bot.

# Have you thought about adding a script market to Bot Land?
(keywords: auction, buy, sell)

To clarify: this would be an idea where you could buy/sell scripts in the game to other players.

I will almost certainly not be adding this for a number of reasons:
1. It doesn't provide any real benefit in my mind, i.e. it's not solving a "problem" in the current design. I imagine that the people proposing this system see some potential benefits, e.g. players have another avenue of gaining money (my response: not sure this is needed), or maybe buyers in this market would have access to scripts that they couldn't write themselves (my response: the "market" could just exist on reddit without involving in-game currency).
2. If we show you the script's code before you buy, then you could copy/paste the script to everyone on the Internet and bypass the market entirely. If we don't show you the code, then the seller could do something as simple as "80% of the time, do the right thing. 20% of the time, idle and do nothing." You may suggest a ratings/reports to counter this, but that requires time investment from a human.
3. A market takes time to code, design UI for, etc. As mentioned earlier, why not use something like [reddit](https://www.reddit.com/r/botlandscripts/)?
4. By putting a market directly into the game, I'd be encouraging players to buy scripts, when I'd rather encourage them to come up with cool strategies on their own. If writing a script is a barrier, then that means that I'd rather spend time on making it more accessible to create them.
5. A market implies that money is involved, which means people will try to exploit this just for their own gain rather than to share scripts, whereas on an external site like reddit, you only have to worry about exploiting it for upvotes (which provide no in-game value).
6. If a new version of the game invalidates a script, then it means that it would have to be removed/updated on the market.

# Will you ever add fog of war to Bot Land?
The reason I don't want fog of war in Bot Land is because it hides information from attackers, meaning phase 1 of every game would end up being exactly the same for all players. I don't want to cut through the strategy of having to inspect enemy bots first.

The one thing I would consider as a sort of compromise is a chip that may do something similar to fog of war, that way the defender has to use one of their limited chip slots for that specific advantage.

# Will there be mods for Bot Land?
First of all, there are a few different kinds of mods for games: gameplay mods, graphical mods (e.g. skinning the game), and UI mods. UI mods will probably eventually be possible in Bot Land, although they're not currently planned. Graphical mods and gameplay mods will not be in Bot Land.

Graphical mods could bypass the monetization model of Bot Land where you can buy cosmetic items for your bots. Barring that, I would still need to curate the list of mods or graphics involved so that Bot Land could remain a family-friendly game.

As for game mods, Bot Land is a game with centralized servers. There are very few games with centralized servers that allow you to mod the gameplay. Here are a few reasons why it doesn't make sense for Bot Land:

 * Mods split the playerbase. X% will want to play Vanilla Bot Land, Y% will want to play Mod Y, Z% will want to play Mod Z, etc.
 * Mods can change the canonical game experience for players. Perhaps there's a mod where only laser-based weapons are allowed. Maybe there's a player who doesn't like lasers in Bot Land and thinks the game isn't fun as a result.
 * Some mods can allow you to bypass the monetization of the game. For example, perhaps there would be a mod where all items are unlocked by default or that otherwise let you bypass having to progress normally.
 * It takes time coding the foundation for mods and then maintaining that foundation between releases. If there's no public API whatsoever, then I can be more agile between releases.

If Bot Land had a monetization model where you bought the game for a one-time fee, then maybe mods would make sense. In that case, players would likely run their own servers and then would be able to customize how the game is played. The closest examples I can think of to this is the Starcraft series or Warcraft III: users pay once for the game, then they can play custom maps.

# Are you planning on having different terrain in Bot Land?

No. I don't think this is interesting for an automated game. In a manually controlled game like [Advance Wars](https://en.wikipedia.org/wiki/Advance_Wars#Battle_system), this increases the complexity of your decision tree because you have to take the cost of traveling over certain terrain types into account. In Bot Land, you would need to perform these decisions up-front in your scripts, and it's not the easiest code to write. Typically, your bots are concerned with a single general task at any given point, e.g. "kill that", "move there", or "shield them". If you had to take terrain types into account, then you'd probably expect me to expose functions like findShortestPath and findFastestPath, otherwise it would be too complex for most people to code around terrain.

Also, for a while, I had planned on having pits and walls in the game (FYI: pits would stop movement of bots, walls would stop movement of bots AND projectiles). I scrapped the idea because I didn't think they'd affect your overall strategy as a defender too much, but also because anything that affects pathfinding is obnoxious as an attacker due to your bots' limited vision range.

One compromise here is to have different *appearances* without having different *functionality* (i.e. skins/tilesets). This is a planned feature.

# Why don't artillery shells land/explode at the end of a phase?
Artillery shells are the only projectile in the game that take time to reach their targets. When you see them hanging in the air at the end of a match, it's because the match ended before they got a chance to land. You may wonder, "Why don't you delay the match's end until the shells land?" The reason is because if we waited for shells to land, then we should give bots a chance to run their code as well. However, by doing that, bots would get a chance to dodge, heal, shield themselves, etc., which would lead to this scenario:

1. Attacker has one bot left and fires an artillery shell at a defender bot. The shell hasn't landed yet.
2. While the shell is in the air, the attacker's single bot dies (which would trigger the end of a phase).
3. The defender bots end up getting an extra turn. Maybe they all use Repair on themselves since they can no longer detect enemy bots. The resulting healing could be worth more life than the artillery shell would deal if it landed.

Note: it may __seem__ like Lasers and Missiles also take time to reach their targets, but they are actually instantaneous projectiles; damage is dealt as soon as you call fireLasers() or fireMissiles(). The projectiles/animation only exist on the client so that players aren't confused about damage sources. 

# Why do you want to make some hardware only available to either attackers or defenders?

Bot Land is set up such that attackers can get an overview of a defender's strategy before choosing their own strategy. For example, if you see a defender whose only weaponry is Lasers, you can equip Reflect to counter them. Likewise, if you saw a defender using Reflect on all of their bots, you would not choose Lasers on your own bots knowing that they'd be countered.

Because of this, hardware that requires you to react should not be given to attackers. The hardware that best exemplifies this is Infinite Shield, which is something I tried adding to the game a while ago. Infinite Shield absorbs very little damage for as long as the bot is alive and has no cooldown. For comparison, "Regular" Shield absorbs a good deal of damage, but *only for a certain number of turns*. You were meant to spam Infinite Shield in your "downtime" to build up an increasingly powerful shield, but it would take tens of turns to get the point where it surpasses Regular Shield. This worked fine for defenders because attackers could see that this strategy was being employed and kill the shielding bots. However, there was no downside to this as an attacker; you could sit in the corner for 200 turns and build up a super shield. Defenders can't "respond" to this without crippling their defense to all other strategies.

# What are unranked matches? Why am I only being entered into unranked matches?
Note: this was written on February 22nd, 2017 and may have changed since then.

In Bot Land, if you've beaten a player's defense, then you'll likely be able to beat it again the second time you play against it with exactly the same strategy. In order to prevent people from abusing that property of Bot Land, we give defenders 24 hours after losing a match to change their defense before they're able to be matched with the same attacker. Stated differently: this means that you can't attack the same person twice in 24 hours and have them both count as ranked matches.

However, while Bot Land is still growing, we don't want players to try attacking and get an error like "you have played against all possible players; please come back later", so I've provided the ability for you to play unranked matches. The only way you should get unranked matches for now is if you've played ranked matches against all possible defenders in the last 24 hours.

Eventually, this shouldn't be a problem because Bot Land should have more than ~500 valid defenders at any given time, so you should always have plenty of people to choose from.

# Why did my rating go up despite losing a game?

I'm using [the Glicko 2 rating system](http://www.glicko.net/glicko/glicko2.pdf). In short, the way that it works is by assigning a rating and a deviation to each player. This means that we're uncertain about any individual player's exact skill level, but we can be roughly sure that they're within a range from (rating - deviation) to (rating + deviation). In order to present a single rating to you in Bot Land, I display what's called the "conservative rating estimate" (CRE), which is (rating - 4 * deviation).

Let's say your rating is 1100 and your deviation is 200. This means that your CRE would be 300. When you lose a match, your rating will drop. However, your deviation may also drop, meaning we're more certain that you're at a lower skill range than you were. Suppose your rating fell to 1050 and your deviation fell to 185. Your CRE would be 1050 - 4 * 185, which is 310, so it appears as though your overall rating went up by 10.

To address this, I either can't show you your rating estimate, or I have to come up with a better way of estimating it (e.g. not letting it drop when you win).

# How do sensors work in Bot Land? What does "activating them" mean?

Every bot has a default vision range of 5 tiles:

![Bot vision range](http://i.imgur.com/UYJLg7k.png)

This means that the red bot can see the blue bot and vice versa. Remember that Bot Land uses [Manhattan distance](https://en.wikipedia.org/wiki/Taxicab_geometry), meaning that a tile diagonally adjacent to you is two tiles away.

When you call `activateSensors()` in your script, you'll extend that range by 2 tiles for a short time (~3 turns at the time of writing). This lets you find enemies from farther away and it also enables you to shoot Artillery up to 7 tiles away. `activateSensors()` does not require any hardware; all bots have access to it. Activating your sensors is a terminator meaning that it does cost a turn to use it.

Keep in mind that bots cannot sense cloaked entities by default. For more information, see [this](https://github.com/Adam13531/BotLand/wiki/Bot-Land-APIs#cloaking).

# How does attack priority work in Bot Land?

There is a Blockly block that looks like this in Bot Land:

![Set attack priority Blockly block](http://i.imgur.com/3izmH0V.png)

This *only* comes into play when you attempt to attack in a generic way and you have multiple possible targets. For example, if you have a target stored in the `enemy` variable and you call `fireLasers(enemy)`, attack priority would **not** be considered because you specified a particular target. However, in this situation:

![Bot, CPU, and chip close by](http://i.imgur.com/lKwZpFk.png)

Imagine if your bot was positioned at the 'X' in the image. There's a CPU to the left, a bot above, and a chip to the right. If you were to call `fireLasers()`, it would consult your attack priority to figure out which to hit.

Now imagine that the bot in the image is too far away to be hit by your lasers. Your attack priority will only consider between CPUs and chips. I.e. it will *not* attempt to move closer to the bot even if you are able; that's the job of your movement code.

Make sure you consider the attack range and properties of each weapon. For example, Artillery has a minimum range of 5 tiles, so nothing in the picture above is a possible target because they're too close. Thus, your attack priority isn't considered at all.

Finally, the `find` functions like `findEntitiesInRange` are not affected by this because they do not attack anything.

# Why isn't there a team-based game mode in Bot Land?
(answer first written on February 3rd, 2017)

Think of some popular team games: Overwatch, League of Legends, even real-world games like football. If you were to try to play any of those games by yourself against a team of players, there's no way you would win; they're all speed- and dexterity-based games.

Bot Land has no speed or dexterity component. As is mentioned elsewhere on this page, copying and pasting strategies is trivially easy. If you were to play Bot Land as a 1v5 with no time limit, then you would actually stand a decent chance at winning the game. *With* a time limit, the game becomes be more about speed-coding than strategizing. That's not a bad thing in general, but it would greatly change the target audience of Bot Land. Thus, the biggest reason why I don't think a team-based mode is worthwhile is because the game design doesn't benefit from having multiple players on the same team. Sure, there's a social aspect (assuming you don't just exploit the system and play on five separate accounts at once!), but I hope to eventually add that in Bot Land in a way that meshes better with the game design.

# Why can't you challenge arbitrary players in Bot Land?
(answer updated on April 8th, 2018)

**UPDATE**: [the public-attack feature](https://goo.gl/eP8xjh) now lets you challenge players, but they're still not *arbitrary* as the question asks (so keep reading to find out more!):

In Bot Land, defenders are essentially puzzle creators. They spend time trying to confound attackers so that they can get rewarded for defending (e.g. experience, a boost in rating, Botcoin earnings). When any single person finds a "solution" to one of these defenders' puzzles, it's trivially easy to replicate their strategy given the automated nature of Bot Land. If anyone were able to challenge another player, then there would almost certainly be people challenging the top-level players of Bot Land to figure out how to win even if they themselves have nothing to gain from it. Once that's been done, the attackers who are naturally paired with these top-level defenses could go on reddit or YouTube to figure out the solution. This prevents the defender from getting rewards. In the case of rating, it actively lowers their rating. In this sense, defenders are punished because they happened to be at the top level of defending.

# What does `this` mean in JavaScript?
`this` refers to a particular instance of an object. Look at the code below:

```js
class Person {
    constructor(name) {
        this.name = name;
    }

    sayName() {
        console.log(`My name is ${this.name}`);
    }
}

const adam = new Person('Adam');
adam.sayName(); // My name is Adam
```

In the above code, we only see `this` on two lines: setting the name of a particular person and saying that person's name. It doesn't refer to _every_ Person object, it just refers to the instance that we called `sayName` on. In JavaScript, `this` can be changed using "advanced" ways of invoking a method like `call` or `bind`.

# Why do you use trailing commas?
First, an example of what I mean by trailing commas:
```js
const colors = [
    red,
    blue,
    green, // this is a trailing comma since there is not an item that follows that would necessitate having this comma
];
```

My reasons for using them are covered by [this blog post](https://medium.com/@nikgraf/why-you-should-enforce-dangling-commas-for-multiline-statements-d034c98e36f8) (not mine).

# Have you ever considered doing more tutorial/educational content?
I end up answering a bunch of questions on-stream and people ask for more formal content, e.g. YouTube videos talking about JavaScript or certain coding/design/organizational techniques. I'm generally opposed to doing this for several reasons:
1. I would want to bring something to the table that hasn't already been done. For example, there are probably tons of React tutorials out there, so I would need to make sure my tutorials would be different. This involves a lot of legwork on my part to do "market research".
2. It takes time. Most video content that I do has a ratio of something like 1 hour of input for 1 minute of output. It also takes time to maintain and update the tutorials, e.g. if React produces a new version that invalidates something that I'd said.
3. I don't really do anything for money right now, but I don't feel like I'd be getting enough "bang for my buck" here. I don't plan on marketing any videos like this, so I may get 100-500 views at best. That may only include a handful of people who are actually helped by what I had to offer, and going back to point #1, who's to say that they couldn't have just found an existing tutorial?
4. I don't naturally have an interest to do this myself. Every once in a while, I'll do something that's more "educational" than my normal content, e.g. [this blog post](https://blog.bot.land/2017/12/organizing-your-notes-with-onenote/), but that's because I *wanted* to do it.