Starting with 4.3, Firestone supports showing the decklists for some AI opponents. As of the writing of this page (30/01/2020), the following decklists are supported:  
* Tombs of Terror, Normal and Heroic
* Galakrond's Awakening
* Innkeeper, Normal and Expert

## Caveats

There are two main caveats with the AI decklists:

1. We have no single source as to what is in an AI's deck. The decklists are reconstructed by parsing all the matches that Firestone players have played against the AI, and guessing what the possible decklist could be. As a result, the fewer encounters there has been against an AI (like Pyramad), the less reliable the decklist is. That said, I will try to update the decklists whenever I can with more data
2. The Dungeon Run-like encounters like Tombs of Terror often seem to run pseudo-randomized decks. This means that there is a known pool of cards from which the AI deck is built, but the exact composition of the deck is unknown. The tracker thus shows the cards that *might be* in the deck, rather than the definite content.

## Data

The contents of all the decklist is publicly available for you to play with. To get the data:

1. Download the file at https://s3-us-west-2.amazonaws.com/static.zerotoheroes.com/hearthstone/data/ai_decks/all_files.json. It lists all the files that contain AI deck data
2. Download each separate file, e.g. https://s3-us-west-2.amazonaws.com/static.zerotoheroes.com/hearthstone/data/ai_decks/innkeeper_expert.json

The format of each file is not fixed (meaning I don't guarantee any kind of backward compatibility), but it roughly looks like this:

```
[
    {
        "comment": "Tombs of Terror Vesh, Plague Lord of Murlocs deck (Normal) (120 games)", // A description of the deck, usually also an indication of how many games were parsed to build the list
        "opponentCardId": "ULDA_BOSS_39h", // The ID of the opponent's hero cardID
        "scenarioIds": [ // The scenario in which this deck is valid. Mostly for normal vs heroic distinction
            3428
        ],
        "deckstring": "AAEBAfC2AwjgBdoP0hatvALzvQLjvgKcmwObqQMKpwjmf5GtAvmzAuO7ApHBAobEAoyUA6+nA8qrAwHhpQMD", // The deckstring of the AI starting deck
        "totalCardsInDeck": 31,
        "cards": { // The list of cards with the number of copies
            "EX1_507": 2,
            "EX1_062": 1,
             ...
        },
        "totalCardsSeen": { // The number of times each card has been seen
            "EX1_507": 142,
            "EX1_062": 66,
            ...
        },
        "cardNames": { // Card names, for debugging purposes mostly
            "Murloc Warleader": 2,
            "Old Murk-Eye": 1,
            ...
        },
        "decks": { // Some bosses can change forms and gain new decks. This is indicated by a HERO_DECK_ID tag, and you can fetch the deck information from this ID in the following structures
            "2238": "AAEBAfC2AwjgBdoP0hatvALzvQLjvgKcmwObqQMKpwjmf5GtAvmzAuO7ApHBAobEAoyUA6+nA8qrAwHhpQMD",
            "2239": "AAEBAfC2AwPjvgKRwQKcmwMN4AX4B8ET3xTSFr8Xka0C2q0Cib8CutIC4okD4aUDr6cDAZrEAgM=",
            "2240": "AAEBAfC2AwTgBdoPuhTjvgIO+AfSFr8X2q0Ct68ChsQCmsQC4okDjJQDnJsD4aUDr6cDm6kDyqsDAA=="
        },
        "deckTotalCardsInDeck": {
            "2238": 31,
            "2239": 32,
            "2240": 32
        },
        "deckCards": {
            "2238": {
                ...
            },
            ...
        },
        "deckTotalCardsSeen": {
            "2238": {
                ...
            },
            ...
        },
        "deckCardNames": {
            "2238": {
                ...
            },
            ...
        }
    }
]
```
