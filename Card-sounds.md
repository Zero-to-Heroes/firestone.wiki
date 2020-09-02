# Overview

* You can get a JSON file with all the cards and their associated sounds from https://static.zerotoheroes.com/hearthstone/jsoncards/cards.json
* The files can be fetched from https://static.zerotoheroes.com/hearthstone/audio/*, e.g. https://static.zerotoheroes.com/hearthstone/audio/1H_Staff_Underlay_Attack.ogg
* You can hotlink if you are building a small personal project, otherwise please host the files yourself to limit the bandwidth consumption on my side :)

# Extracting the sound files

If you want to extract the sound files yourself from the game assets, I highly recommend using the excellent open-source [UnityPack](https://github.com/HearthSim/UnityPack). You can extract all the sound files by running that command from the UnityPack root folder (where /d/... is your hearthstone install folder):

```
./bin/unityextract --audio -o out/audio /d/Games/Hearthstone/Data/**/*.unity3d
```

# Building the cardId / sound file mapping

I have built a script that produces a json file with the mapping. You can get it from [this HearthstoneJSON fork](https://github.com/Zero-to-Heroes/HearthstoneJSON/blob/master/generate_audio.py) (HearthstoneJSON is now closed source, so my own script has been clunckily hacked to still work with the latest versions of Hearthstone). You can use the following command to build the mapping:

```
./generate_audio.py /d/Games/Hearthstone/Data/**/*.unity3d
```

The output is a mapping file like this: https://raw.githubusercontent.com/Zero-to-Heroes/hs-reference-data-parser/master/src/main/resources/hearthstoneparser/sound_effects.json

Once you have the sound files and the mapping, you can do whatever you want :)

# Notes

* Not all sounds are mapped. I'm currently focusing on the sounds for collectible cards, so things like hero voice lines are missing
* When you have several sounds for a single step (for instance, a sound and a music for the Play step), they are meant to be played together
* Spell sounds are a random collection of sound effects. The game engine chains these effects together when you actually play the spell, but this is out of my depth to recreate for now.
* Don't hesitate to propose improvements to the scripts via pull requests :)