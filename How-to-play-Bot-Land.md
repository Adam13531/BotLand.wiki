# URL

[http://play.bot.land](http://play.bot.land)

# What gives? It's not online!

During Alpha, Bot Land will probably only be online while [I'm streaming](https://www.twitch.tv/Adam13531). [Find out more here](./FAQ#where-do-i-play-bot-land).

# Changelog

To get details about what's new in each version of Bot Land, just check the [changelog](https://github.com/Adam13531/Bot-Land-Wiki/wiki/What's-new-(changelog)).

# Setting expectations

Bot Land is by no means complete! It is currently in [Alpha][alpha], so please keep in mind that you’ll find bugs, a lack of explanation inside the game, and missing features. Read more about [Alpha][alpha] here.

# Ad-blockers

Please disable your ad-blockers (uBlock, AdBlock, uMatrix, etc.) on [Bot Land](play.bot.land) so that Adam can collect anonymous Google Analytics data. Thanks!

# Video intro
[Watch here](https://www.youtube.com/watch?v=ZH2zoDOjIwE) - this doesn't cover everything, but it can act as a basic tutorial for now.

# News screen (main page)
![News screen](http://i.imgur.com/8zQaTO3.png)

From here, you can:
 - Edit your defense (lower left)
 - Attack someone (lower right)
 - Enter the store (upper right)
 - Watch replays (left side)
 - Toggle some debug functions (right side)

# Defending

To create or edit your defense, press the **Edit Defense** button at the bottom left of the News page. You'll need to create blueprints by clicking the **+** button at the left side (see [this section](#blueprints)).

![Defending a player](http://i.imgur.com/xIMv6bx.png)

**Placing bots:** to place bots, select a blueprint (either by clicking it or pressing the corresponding number key on your keyboard) and then left-click somewhere in the Arena. Left-clicking a placed bot will unplace or overwrite the existing one depending on what you have selected.

**Placing chips:** click the "Chips" button at the bottom left to see which chips are available to be placed. Chips can only be placed in sockets. They provide a buff to all of your bots regardless of where they're located, but they can be destroyed.

You can relocate already-placed bots and chips by dragging them around the Arena.

**Testing/saving your defense**: test your defense using the button at the bottom right (and you can end the test early by pressing the cancel button). When you’re happy with the defense, make sure to save it!

**Upgrading your computer**: when you've earned enough experience points, you can [upgrade your computer](https://docs.google.com/document/d/1mrd49PH4w2mRt_v87N1sUZL5_RFzcI31H_Qn44ypQHk/edit#heading=h.i95ewjjag103). This lets you place more bots and chips so that you can make more complex strategies. However, your opponents will also be able to place more bots. Make sure to save your defense after upgrading your computer.

# Attacking

To attack another player, press the **Attack** button at the bottom right of the News page.

![Attacking another player](http://i.imgur.com/HfkIzZy.png)

**Goal:** as an attacker, your goal is to destroy the enemy CPU. You have 3 phases in which to accomplish this goal.

**Inspecting enemy bots**: the first thing to do when attacking is to try to figure out the enemy's weaknesses. You can do this by clicking the enemy bots to see their blueprints. You can also inspect their chips by clicking them.

**Placing bots**: placing bots while attacking works almost identically to placing them while defending. However, you cannot place bots too close to the enemy CPU. Also, you're limited in how many bots you can place both in the current phase and in the overall game.

**Commencing**: when you're happy with how you've placed your bots, press **Commence** to see how your bots will do.

# Speed controls

If the game is playing out too slowly, press **+**/**-** on your keyboard to change the replay speed. As of January 29th, 2017, there is a single speed that affects every game mode (defense, attack, and replay), so this can be done anywhere.

# Buying items

Click the **Store** button from the News page to purchase items.

![Store page](http://i.imgur.com/EeBucAL.png)

Here, you can toggle between **Hardware** and **Cosmetics**. Your money is shown at the top (39755 in the image I've linked). Click items to find out more about them.

# Blueprints

When editing your defense or attacking someone else, you can create or edit blueprints at the left side.

![Editing a blueprint](http://i.imgur.com/gfnDsAG.png)

**Editing cosmetics**: click the **Edit** button on the left side to modify the appearance of your bot. You can only use items that you've already purchased from the store.
**Editing hardware**: click the **Edit** button on the right side to modify the functional components of your bot. From here, drag items from your inventory to your first empty slot. The level is chosen depending on where you drop the hardware as shown in this image:

![Dragging Missiles level 2 onto my bot](http://i.imgur.com/8lKBkKg.png)

**Setting up a script**: use the section at the bottom left to customize the behavior of your bot (you should see a **Create new script** button there).

![Creating a simple Blockly script](http://i.imgur.com/37zpnTa.png)

Blockly is selected by default. This is a visual way of editing scripts. I suggest sticking to the **Snippets** menu as much as possible to simplify things.

For more information about writing scripts, see [this section of the wiki](./Bot-Land-APIs).

# Progression

Progression in Bot Land involves:
 - Earning experience points. This allows you to upgrade your computer so that you can place more bots and chips.
 - Unlocking more hardware. This gives you access to more weaponry/armor that you can use in the game.
 - Buying cosmetic items. This makes your bots look pretty.
 - Increasing your attack/defense ratings. These affect your overall ranking in Bot Land.

To read more detail about all of this, check out [the design document](https://docs.google.com/document/d/1mrd49PH4w2mRt_v87N1sUZL5_RFzcI31H_Qn44ypQHk). Progression has been sped up for the sake of testing Alpha though:

 - Botcoin
   - You earn 1 Botcoin every time you win an attack against someone else. You can get up to 25 Botcoin/day this way.
   - You earn X Botcoin every time you win as a defender (where X starts at 1 every day). Every time you win, X increases by 1. Every time you lose, X decreases by 1 (but can go no lower than 1). The amount you can earn in a day is capped based on your computer level. For more information, read [this section in the design document](https://docs.google.com/document/d/1mrd49PH4w2mRt_v87N1sUZL5_RFzcI31H_Qn44ypQHk/edit#).
   - Hardware items cost 50 Botcoin.
   - Cosmetic items cost 20 Botcoin.
 - Experience
   - Everyone starts at a computer level of 2.
   - You earn 100 experience by beat another player's defense.
   - You earn 400 experience by successfully defending.
   - You cannot earn more than 4000 experience per day.

   [alpha]: <https://docs.google.com/document/d/1b4JXG0hTMB2fKiUtiBoRK11dQoe0L26S24JXuhnAJJQ/edit#>