This page details what's new in each version of Bot Land.

# 0.0.38 (first uploaded November 4th, 2016)
In general: bug fixes and feedback items.
 - Show atk/def ratings on News page.
 - Allow client to watch any replay even if you're not the defender in it. Also, all users are authorized to watch any replay for now.
 - Change deploy location to play.bot.land instead of a crazy S3 URL.
 - Disallow placing attacker bots close to CPU. There's also a red highlight over invalid tiles.
 - Change default bot attack priority from towers --> CPU --> bots to bots --> towers --> CPU.
 - Fix bugs with Interact.js. You should no longer see the setEventXY bug. There was also a bug where if you started dragging the mouse OUTSIDE of a draggable element and then moved the mouse over the draggable element that it would start dragging that element.
 - Increase max password length from 64 chars to 128.
 - Show selected blueprint name in in-game UI.
 - Make BlueprintSelector scrollable.
 - Allow users to set colors via REST API by POSTing to http://acct.bot.land:8080/colors/:userId/:primaryColor/:secondaryColor - this is just a debug feature, that's why you have to POST to it yourself (and that means figuring out your user ID). Also, the colors are just integers, so 0x00ffaa would be inputted as 65450. Finally, this is free for now, but it will eventually cost Botcoin.
 - Disable Create button for blueprints when at max.
 - Remove 'L' hotkey to fetch users with defenses.


# 0.0.37 (first uploaded November 2nd, 2016)
In general: very minor fixes.
 - Updated [interact.js](http://interactjs.io/). This should prevent breaks due to drag-and-drop, but there will probably still be some bugs around it because I'm using an unstable version. Please report any drag-and-drop bugs.
 - Fix bug: canceling out of a replay should no longer break the game.
 - Underscores are now allowed in usernames.
 - The maximum amount of time that code can run for has been decreased from 75 ms to 10 ms. When you hit this timeout, your bot will wait for ~10 turns (up from ~4 turns) before trying to run code again. This should punish infinite loops and bad code much more than it did.

# 0.0.36 (first uploaded November 1st, 2016)
In general: fixed a bunch of bugs.

 - Hopefully fixed a bug where placing/unplacing bots rapidly didn't feel natural. This was because dragging the mouse slightly while tapping was not considered as a click.
 - Removed several sliding panels from the in-game UI that weren't functional and only served to confuse users.
 - You can no longer edit your blueprints from outside of a game (via the "Blueprints" page). You now have to do so through the context of defending or attacking. This was to address confusion around trying to create attack blueprints outside of a game (which was impossible).
 - Fix bug: the Commence button is disabled after clicking it so that you can no longer press it while an attack is playing out.
 - Fix bug: attacker positions are now reset after a stalemate.
 - Fix bug: the controls for editing your defense no longer show when you're playing a replay.

# 0.0.35 (first uploaded October 31st, 2016)
 - Defenders and attackers are now limited as to how many bots they can place.
 - Everyone starts with a computer level of 4. This means that defenders can have 10 bots and attackers can have 11 bots (in groups of up to 4 per phase).