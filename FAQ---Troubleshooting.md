### Table of Contents

- [I can't see my lifetime packs / my collection is not synchronized](#i-can-t-see-my-lifetime-packs---my-collection-is-not-synchronized)
- [The decktracker doesn't appear](#the-decktracker-doesn-t-appear---firestone)
- [Nothing happens when I launch the app / I have a blank screen / the "loading the goods" message never disappears](#nothing-happens-when-i-launch-the-app---i-have-a-blank-screen---the--loading-the-goods--message-never-disappears)
- [The decktracker doesn't recognize my deck](#the-decktracker-doesn-t-recognize-my-deck)
- [If you can't launch Firestone on the desktop](#if-you-can-t-launch-firestone-on-the-desktop)
- [The decktracker used to be here, but now it disappeared!](#the-decktracker-used-to-be-here--but-now-it-disappeared-)
- [One more thing to check](#one-more-thing-to-check)
- [My deck isn't tracked in Dungeon Run adventures (like Tombs of Terror)](#my-deck-isn-t-tracked-in-dungeon-run-adventures--like-tombs-of-terror-)
- [Adventure random decks are not tracked](#adventure-random-decks-are-not-tracked)
- [My decklist isn't tracked in Friendly games](#my-decklist-isn-t-tracked-in-friendly-games)
- [My anti-virus flags Firestone as a malware](#my-anti-virus-flags-firestone-as-a-malware)
- [Hearthstone lags](#hearthstone-lags)

### I can't see my lifetime packs / my collection is not synchronized

This usually happens when the app can't access the game's memory. Running Firestone as admin usually solves the issue (you might have to restart Overwolf and/or HS).

### The decktracker doesn't appear

This usually means the Overwolf overlay is disabled for Hearthstone. The first step is to check (and enable, if it's off) the overlay for Hearthstone in the Game Settings, as described here: https://support.overwolf.com/support/solutions/articles/9000178795-overwolf-game-settings

Another possibiliy: for some mysterious reasons, the tracker sometimes goes off-screen, and the app fails to detect that it should be brought back in view. You can use the "Reset positions" button on the Decktracker settings to fix this.

### Nothing happens when I launch the app / I have a blank screen / the "loading the goods" message never disappears

Some ISP / routers / countries (!) seem to block requests to Amazon's storage. Please see if you can access the document at https://static.zerotoheroes.com/hearthstone/jsoncards/cards.json.

If you get an error, this means that there is an issue with your router / ISP / VPN that blocks access to AWS.

One thing you can try is check whether parental control is active at any level, as it's a known cause for this issue.

### The decktracker doesn't recognize my deck

Please check whether you have a `Decks.log` file in your <Hearthstone install folder>/Log directory (by default, HS is installed in C:\Program Files (x86)). If this is missing, try to simply reboot HS, as sometimes the logs need a reboot to activate the first time.

If the issue still persists, running the app as admin might help as well.

### If you can't launch Firestone on the desktop

Meaning Hearthstone (HS) is not running, and nothing happens when you double click on the Firestone icon.

In that case, you will have to create a log zip and send it to me manually (on Discord for instance).  
To create the zip, please have a look there: https://support.overwolf.com/en/support/solutions/articles/9000176827-how-to-get-your-overwolf-logs

### One more thing to check

Check that your in-game clock indicates the correct time. I've seen a few cases where the game clock would not report the correct time, as in https://eu.forums.blizzard.com/en/hearthstone/t/in-game-clock-bug/3943. This causes the app to not behave properly.  
From what we've seen, this can happen if your system time is not configured properly, typically the "Adjust for daylight saving time automatically" option is deactivated:

![](https://i.imgur.com/VcdSS4h.png)

### My deck isn't tracked in Dungeon Run adventures (like Tombs of Terror)

Run app as admin (see above)

### Adventure random decks are not tracked

As far as I've been able to tell, the info about the random decks isn't accessible (either from memory or from the logs), so I can't build a decklist for them.  
I need to take some time to investigate if I could at least make the decklist available for the bosses after the first one, but as of today it is not supported yet.

### My decklist isn't tracked in Friendly games

Run app as admin (see above)

### My anti-virus flags Firestone as a malware

We're aware of one issue with Panda Antivirus, and are waiting to hear back from them: https://twitter.com/ZerotoHeroes_HS/status/1191308612624355330  
If you're not using Panda, please contact us on [Twitter](https://twitter.com/ZerotoHeroes_HS) or [Discord](https://discord.gg/FhEHn8w).   
All the code for Firestone and the parser / memory reading plugins are open source, so you can be sure that nothing fishy is going on :)

### Hearthstone lags

This can be caused by the anti-virus. You could try and add an exception for the Hearthstone folder so that it isn't scanned by the anti-virus.