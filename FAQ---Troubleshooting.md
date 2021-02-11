### Table of Contents

- [Table of Contents](#table-of-contents)
- [Firestone doesn't work](#firestone-doesn-t-work)
  * [If you can't launch Firestone on the desktop](#if-you-can-t-launch-firestone-on-the-desktop)
  * [If the Firestone "loading" window doesn't open when launching HS](#if-the-firestone--loading--window-doesn-t-open-when-launching-hs)
  * [If the Firestone loading window opens with HS, but there is no deck tracker](#if-the-firestone-loading-window-opens-with-hs--but-there-is-no-deck-tracker)
  * [The decktracker used to be here, but now it disappeared!](#the-decktracker-used-to-be-here--but-now-it-disappeared-)
  * [One more thing to check](#one-more-thing-to-check)
  * [My mouse cursor disappears](#my-mouse-cursor-disappears)
- [My collection isn't synchronized](#my-collection-isn-t-synchronized)
- [My deck isn't tracked in Dungeon Run adventures (like Tombs of Terror)](#my-deck-isn-t-tracked-in-dungeon-run-adventures--like-tombs-of-terror-)
- [Adventure random decks are not tracked](#adventure-random-decks-are-not-tracked)
- [My decklist isn't tracked in Friendly games](#my-decklist-isn-t-tracked-in-friendly-games)
- [My anti-virus flags Firestone as a malware](#my-anti-virus-flags-firestone-as-a-malware)
- [Hearthstone lags](#hearthstone-lags)

### Firestone doesn't work 

#### If you can't launch Firestone on the desktop

Meaning Hearthstone (HS) is not running, and nothing happens when you double click on the Firestone icon.

In that case, you will have to create a log zip and send it to me manually (on Discord for instance).  
To create the zip, please have a look there: https://support.overwolf.com/en/support/solutions/articles/9000176827-how-to-get-your-overwolf-logs

#### If the Firestone "loading" window doesn't open when launching HS

This usually means the Overwolf overlay is disabled for Hearthstone. The first step is to check (and enable, if it's off) the overlay for Hearthstone in the Game Settings, as described here: https://support.overwolf.com/support/solutions/articles/9000178795-overwolf-game-settings

#### If the Firestone loading window opens with HS, but there is no deck tracker

First, please check if you can bring the main window while in game by using the hotkey (it's Alt + C by default). If this doesn't work, the best way is to manually bring up Firestone (with the icon on the desktop for instance), then use the "Open a bug" button that will send me all the logs (you can also ping me on Discord). Also, please include your email address if you want me to be able to reply to you :)

If you can bring out the main window but there is no deck tracker in ranked/against AI, please check whether you have a `Decks.log` file in your <Hearthstone install folder>/Log directory (by default, HS is installed in C:\Program Files (x86)). If this is missing, try to simply reboot HS, as sometimes the logs need a reboot to activate the first time.

If there is a `Decks.log` file in the logs repo, but you still don't have a decklist, it might be a permission issue. Please try to run Overwolf and Firestone in Admin mode, or make sure that Hearthstone does not run as Admin.

If this doesn't work, try resetting your settings (there is a button in the General tab of the settings panel). Be careful, this will reset ALL your settings, including your Twitch login details, so you might have to go through the various tabs to make sure the app is configured in the way you want it to be.

#### The decktracker used to be here, but now it disappeared!

For some mysterious reasons, the tracker sometimes goes off-screen, and the app fails to detect that it should be brought back in view. You can use the "Reset positions" button on the Decktracker settings to fix this.

#### One more thing to check

Check that your in-game clock indicates the correct time. I've seen a few cases where the game clock would not report the correct time, as in https://eu.forums.blizzard.com/en/hearthstone/t/in-game-clock-bug/3943. This causes the app to not behave properly.  
From what we've seen, this can happen if your system time is not configured properly, typically the "Adjust for daylight saving time automatically" option is deactivated:

![](https://i.imgur.com/VcdSS4h.png)

#### My mouse cursor disappears

This is a rare issue, but it seems to affect several users. I still don't know exactly what the cause could be, so don't hesitate to ping me [on Discord](https://discord.gg/FhEHn8w) if this affects you.

Possible things you can try:
- Change Hearthstone from Windowed mode to Full Screen, or the other way around
- Exit Overwolf, then run Hearthstone, then launch Firestone (just play a game against the AI to make sure it properly detects the game, as launching OW after Hearthstone can sometimes mess things up).

### My collection isn't synchronized

Same as above: run in Admin mode. 
Also, make sure that you've started Hearthstone, as the app needs the game to be running to get the collection.

### My deck isn't tracked in Dungeon Run adventures (like Tombs of Terror)

We read Hearthstone's memory to get the solo adventure decklist and your computer settings may prevent this. The easiest way to fix this is to run Overwolf in Admin mode (quit Overwolf, then right click on it, and select Run as Administrator), or to not run Hearthstone in Admin mode.

### Adventure random decks are not tracked

As far as I've been able to tell, the info about the random decks isn't accessible (either from memory or from the logs), so I can't build a decklist for them.  
I need to take some time to investigate if I could at least make the decklist available for the bosses after the first one, but as of today it is not supported yet.

### My decklist isn't tracked in Friendly games

This usually means that Firestone didn't manage to read the memory, so see the "Collection is not synchronized" paragraph :)

### My anti-virus flags Firestone as a malware

We're aware of one issue with Panda Antivirus, and are waiting to hear back from them: https://twitter.com/ZerotoHeroes_HS/status/1191308612624355330  
If you're not using Panda, please contact us on [Twitter](https://twitter.com/ZerotoHeroes_HS) or [Discord](https://discord.gg/FhEHn8w).   
All the code for Firestone and the parser / memory reading plugins are open source, so you can be sure that nothing fishy is going on :)

### Hearthstone lags

This can be caused by the anti-virus. You could try and add an exception for the Hearthstone folder so that it isn't scanned by the anti-virus.