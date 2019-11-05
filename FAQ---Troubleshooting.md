### My deck isn't tracked in Dungeon Run adventures (like Tombs of Terror)

We read Hearthstone's memory to get the solo adventure decklist and your computer settings may prevent this. The easiest way to fix this is to run Overwolf in Admin mode (quit Overwolf, then right click on it, and select Run as Administrator), or to not run Hearthstone in Admin mode.

### Adventure random decks are not tracked

As far as I've been able to tell, the info about the random decks isn't accessible (either from memory or from the logs), so I can't build a decklist for them.  
I need to take some time to investigate if I could at least make the decklist available for the bosses after the first one, but as of today it is not supported yet.

### My collection isn't synchronized

Same as above: run in Admin mode. 
Also, make sure that you've started Hearthstone, as the app needs the game to be running to get the collection.

### My decklist isn't tracked in Friendly games

This feature is in the pipe, but it's not implemented yet (we also need to implement some memory reading here)

### My anti-virus flags Firestone as a malware

We're aware of one issue with Panda Antivirus, and are waiting to hear back from them: https://twitter.com/ZerotoHeroes_HS/status/1191308612624355330  
If you're not using Panda, please contact us on [Twitter](https://twitter.com/ZerotoHeroes_HS) or [Discord](https://discord.gg/FhEHn8w).   
All the code for Firestone and the parser / memory reading plugins are open source, so you can be sure that nothing fishy is going on :)

### Hearthstone lags

This can be caused by the anti-virus. You could try and add an exception for the Hearthstone folder so that it isn't scanned by the anti-virus.