WARNING: modding Hearthstone is against the game's Terms of Services and could get you banned. So use these at your own risk.  
WARNING: Firestone Mod Manager is for now only available on the beta version of the app. See https://github.com/Zero-to-Heroes/firestone/blob/master/beta-test.md

# Installing mods

First, you will need to enable mods support inside Firestone from the Settings > General > Mods section (the game needs to be closed for this).

You should follow each mod's specific instructions, but the gist is:  
* Copy the mod main file to the `Hearthstone/BepInEx/plugins` folder
* Copy the mod dependencies to the `Hearthstone/BepInEx/plugins` folder (same folder)

Then restart the game. 

# Known mods

WARNING: these mods are created and maintained by the community, so I can't offer any support. Please open Github issues on the mods' respective repositories instead.  
And as mentioned above, modding HS is against the game's ToS, so I am not endorsing any of them. However, I have personally reviewed them, and think that what they do is "safe" and shouldn't risk you a ban (but, see the warning at the top of the page).

* [AutoSquelch](https://github.com/Zero-to-Heroes/firestone-bepinex-auto-squelch). Never see your opponent's emotes.

## Old Mods

These are unmaintained mods that don't work anymore. If any of them is of interest to you, please post an issue on the mod's repository to ask the maintainer to update it for the new mod manager in Firestone.

* [Hide Mercenary Emote](https://github.com/sebastientromp/hs-melon-hide-mercenary-emotes). Remove the lines / bubbles said by some mercs (e.g. Diamond portraits)
* [Random Mercenary Skin](https://github.com/sebastientromp/hs-melon-random-mercenary-skin). Picks a random skin (from the ones you have unlocked in game) for your mercs
* [Random Battlegrounds Bob Skin](https://github.com/sebastientromp/hs-melon-random-battlegrounds-bob-skin). Picks a random skin (from the ones you have unlocked in game) for your Battlegrounds bartender
* [Random Battlegrounds Hero Skin](https://github.com/sebastientromp/hs-melon-random-battlegrounds-skin). Picks a random skin (from the ones you have unlocked in game) for your Battlegrounds hero
* [Random Battlegrounds Strike](https://github.com/sebastientromp/hs-melon-random-battlegrounds-strike). Picks a random strike (from the ones you have unlocked in game) at the start of each BG game
* [Random Battlegrounds Board](https://github.com/sebastientromp/hs-melon-random-battlegrounds-board). Picks a random board (from the ones you have unlocked in game) at the start of each BG game
* [Show Collection Exact Card Count](https://github.com/sebastientromp/hs-melon-show-collection-exact-card-count). Replace the "9+" in your collection with the exact card count
* [Remove Collection Ghost Overlay](https://github.com/sebastientromp/hs-melon-remove-ghost-overlay). Remove the "ghost" overlay when examining cards you don't own in your collection, thus letting you see all the card details.
* [Increase Animation Speed vs AI](https://github.com/sebastientromp/hs-melon-increase-game-speed-vs-ai). Makes the animation at 4x speed when playing against the AI. WARNING: caution when using this mod, as increasing the game speed (even against the AI) might be frowned upon by Blizzard

# Developing mods

Firestone ships with an integrated version of [BepInEx](https://docs.bepinex.dev/articles/dev_guide/plugin_tutorial/index.html). It is a pretty easy way to install Mods to add features to the game.  
You can also install BepInEx yourself. 

See the BepInEx documentation for developing BepInEx plugins, or look at existing mods. Or ping me on [Discord](https://discord.gg/vKeB3gnKTy)

Hearthstone- and Firestone-specific capabilities (like knowing the deck state of both players) will be available later on for you to use in your mods. So you could in theory build a fully integrated tracker :)

## Requirements

In order to be recognized by Firestone's Mod Manager, your mod should expose a Config with a Name, Version, Guid and DownloadLink

## Mods that are definitely not OK

* Mods that give you an unfair advantage / cheating
* Mods that give you access to cosmetics that you haven't unlocked
* More generally, any mod that gives you access to some things which you should otherwise buy with in-game resources or real currency, or that go against the dev intents
