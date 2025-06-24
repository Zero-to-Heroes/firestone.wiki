(last updated on 2025-05-28)

Firestone is an in-game companion app for Hearthstone, that includes everything you need while playing. 
Its main components are:
- an in-game decktracker and overlays for all Constructed modes
- an in-game overlay and live info window for batt
- an in-game overlay for Mercenaries
- a hub to collect and view all kind of stats, both personal and about the general meta, for the main game modes

Most of the features are available for free. Some more advanced features require you to be Premium, but almost all of them can be used for a few times a day for free. See [here](https://github.com/Zero-to-Heroes/firestone/blob/3143df8b6c5d77d59b284a8d96b2203e7e96971b/libs/shared/common/service/src/lib/services/free-quotas.ts) for more details about the free usage.


# In-game deck tracker and overlays

This includes information that is common to all deck-based modes (Ladder, Arena, Tavern Brawl)

![decktracker overlays overview](https://github.com/Zero-to-Heroes/firestone/assets/7889624/a21e9ac1-8284-435d-97ac-76bf8bdb2c0e)

* Player decklist tracking
    * Know what is in your deck / hand / board / graveyard thanks to collapsible zones ([picture 1](https://github.com/Zero-to-Heroes/firestone/assets/7889624/0a2820f4-4607-43a7-8159-6980172a7b46), [picture 2](https://github.com/Zero-to-Heroes/firestone/assets/7889624/54f356ee-fc22-4946-813b-1080f83922a3), [picture 3](https://github.com/Zero-to-Heroes/firestone/assets/7889624/347e02bb-25da-4739-9b8c-a4fb56308037))
    * Dynamically track the effects some cards will have when played (e.g. [Tess](https://github.com/Zero-to-Heroes/firestone/assets/7889624/02426056-57f1-4053-924a-51b774a4b428), [Fizzle](https://github.com/Zero-to-Heroes/firestone/assets/7889624/9efff4c1-0cef-45a3-b84a-6474b990c4f5), [Mixtape](https://github.com/Zero-to-Heroes/firestone/assets/7889624/f729f5b7-df48-4e4f-9dfc-7eedbe97c651), etc.)
* Opponent card tracking
    * Shows all the cards they have played
    * You can also import a decklist to populate the contents of their deck if you know what you're playing against
* Opponent hand card tracking
    * Turn at which the card was drawn
    * Shows an icon with the card image if the card in hand is known. It also supports flagging Unknown Mixed Concoctions ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/0f8fca39-460a-4d42-a53e-a6d9b3958020))
    * Shows buffs that the card received
    * Also indicates other statuses, like whether the card has been forged ([forged example](https://github.com/Zero-to-Heroes/firestone/assets/7889624/208187bf-a4f9-43fe-adc5-49ee0d1f06e1))
    * Mousing over on cards in hand created from a specific pool (e.g. "forged", "random 2-cost demon") shows all the possibilities
* Secrets helper
  * When the opponent plays a secret, shows the list of all the possible options
  * Secrets list is restricted based on the game mode
  * Some cards also narrow down the possibilities (e.g. a secret generaty by Fyrrak will always be a Fire secret)
* Counters to recap some critical information
    * Know your total attack on board, next fatigue damage you'll take, how many corpses you have spent this game, etc.
    * A non-exhaustive list can be found on [this screenshot](https://github.com/Zero-to-Heroes/firestone/assets/7889624/bd237aa7-59ac-4fe8-8595-53b08770fb43)
        * Noteworthy mentions: Excavate ([picture (missing)]()), Spellschool ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/9eea9bfb-f47a-4798-94a2-582ac5292856))
    * You can also decide to regroup all counters into a single compact widget ([picture](https://github.com/user-attachments/assets/e32f2946-8271-4020-852a-5817d906c9ef))
* Max resources widget ([picture](https://github.com/user-attachments/assets/2295c754-4d38-44c2-943b-dcaea9ab8bdf))
  * Tracks the current max mana / health / gold (for BG) for you or your opponent
* Tracks the order in which each minion came into play (which is especially useful to know the order in which your Deathrattles will trigger) ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/fb6bc22d-14a8-43b4-9783-3cda94dcdb56))
* Highlights synergies in your deck ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/9e0b912a-bfaf-4ddb-864b-ef47d979eee3))
  * Also works while mousing over cards in hand directly in Hearthstone
* Quickly see all related cards when mousing over a card in your deck ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/836b0514-0054-4dc4-b754-e2b34bcfbc9e))
* Recaps the game-changing cards that were played, like Luna's Pocket Galaxy or the Passive buffs in Duels ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/a18afdd3-3799-4eb5-b53d-000bcab4fb35))
* Turn timer ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/c64c9d95-f48b-4be7-8355-0c8e9afc6166))
* The app can automatically import the opponent decklists when playing against the AI (Dungeon Run-like modes like Tombs of Terror, Book of Heroes, etc.)
* View the drawn/discovered stats of cards during a discover ([see picture](https://github.com/user-attachments/assets/bd2f0a6c-00b2-44f8-9b7c-2f011ec1cf65)).
    * Free users can use this for a few games per day, and it is unlimited for premium users


- You can mouse over the cards in your hand (in Hearthstone itself) to highlight related cards in your decklist ([picture](https://private-user-images.githubusercontent.com/7889624/307887052-0cb1b11c-b270-4ee9-97d1-31f44cba15c8.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDg5Njg3NzgsIm5iZiI6MTcwODk2ODQ3OCwicGF0aCI6Ii83ODg5NjI0LzMwNzg4NzA1Mi0wY2IxYjExYy1iMjcwLTRlZTktOTdkMS0zMWY0NGNiYTE1YzgucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI0MDIyNiUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNDAyMjZUMTcyNzU4WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9MDgzMWY1NDYxYTQ1Y2QwM2ZkMTU4YmM1MWM3MTllY2M1YWUwMzJiZDk3MTdkMTljYzQ4ODQ3NTc1ZWI3OWIzZCZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmYWN0b3JfaWQ9MCZrZXlfaWQ9MCZyZXBvX2lkPTAifQ.ANbWAJDA30adCxkknsSfTUhE1FNBHgqwakPHo3NrMpY))

# Constructed

Premium features are listed [here](https://github.com/Zero-to-Heroes/firestone/wiki/Premium-features#constructed)

## App window

* View an overview of all your decks ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/f21e0e8b-b300-4d13-895c-67d97d3b6da0))
    * You can merge two different decks together if you consider they are simply new versions of each other
* View a clean, colorful recap of your deck and its performance and highlight card synergies with a simple mouse-over ([picture 1](https://github.com/Zero-to-Heroes/firestone/assets/7889624/9b822dab-c823-41a9-a160-c49fc1f43f72), [picture 2](https://github.com/Zero-to-Heroes/firestone/assets/7889624/e9aa1923-bade-491e-991a-3e30e86d6c37))
* View all the best performing decklists of the meta. All filters are available for free, so you can explore the meta that best matches your rank, or instead look at what the top players are playing ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/56a12578-37e0-4a3a-9bf3-fa9e22257701))
    * You will also see how much dust you need to craft a specific list
* View more detailed info on each deck ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/b4e44bc6-5feb-4601-bf88-50534b982661))
    * Includes mulligan stats, and various stats about cards and matchups, all for free
* View aggregated play stats for you and your opponents ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/826e02b7-cd62-4653-99e6-ee6225d8a533)), as a recap of all your matchups ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/cbc58ffc-aa8a-4e66-b2b5-ac2665327e31))
    * This can be filtered by deck, format, time frame and rank
* View your ranking evolution across the different seasons ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/65ffd13a-1384-42c1-8c96-d65222855dc3))
    * There are two different graphs for the "leagues" and for the "legend" ranks
* In-app deckbuilder. It highlights synergies, and is more reactive than the in-game deckbuilder ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/95b07770-fb6c-461b-84c7-da172636a5ce))
    * You can save your deck for later, or directly copy its code to import into Hearthstone

## Overlay

* See mulligan information directly in the overlay. It tells you, for the archetype you're playing, which cards have the biggest impact when kept during mulligan, and how much others keep this card during mulligan ([video](https://github.com/Zero-to-Heroes/firestone/assets/7889624/fa776751-ec63-4b3d-9372-5374b34635c8)). Details about where this data comes from (ranks, sample size) is  also visible, and can be changed
    * Free users can have access to the mulligan overlay info a few times per day, and it is unlimited for premium users
* Preview your list and personal stats when selecting a deck in the lobby ([picture](https://github.com/user-attachments/assets/facb728d-b69e-4b94-89fc-5139b1cca5f6))
* See Drawn Winrate stat of cards when Discovering a card ([picture](https://github.com/user-attachments/assets/38134c2f-afe5-4a80-ab27-b14c59fb22a9))
  * Limited for free users, unlimited for Premium subscribers




# Battlegrounds

Premium features are listed [here](https://github.com/Zero-to-Heroes/firestone/wiki/Premium-features#battlegrounds)

## App window

* View overview of the meta ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/5b5ab7bc-99dc-4657-8bf9-120ed1a268ae))
    * Inspect the impact of each tribe on each hero ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/b00a7c6f-565e-41d1-9938-8036033fcb3c))
* View detailed stats for each hero, including your own stats ([picture 1](https://github.com/Zero-to-Heroes/firestone/assets/7889624/fc120339-d1bd-4a9a-a129-961166a1eb7f), [picture 2](https://github.com/Zero-to-Heroes/firestone/assets/7889624/7a6d3bf0-c6ed-49a7-84d7-af03651fb969), [picture 3](https://github.com/Zero-to-Heroes/firestone/assets/7889624/a9750f38-3af5-4d0b-850a-dc69171ae45c))
* View overview of the meta stats for Quests and Rewards (when available) ([quests](https://github.com/Zero-to-Heroes/firestone/assets/7889624/d61e1a34-5637-4d60-9016-fef38006837a), [rewards](https://github.com/Zero-to-Heroes/firestone/assets/7889624/e6fd252d-2f6f-4485-95c2-a3882093a44d))
* View Impact value per turn for all cards ([picture]https://github.com/user-attachments/assets/91d3cf51-ea0d-4b03-bca6-f53add1431a7))

* View your stats with each hero, also including global stats like total time played and highest MMR ([picture](https://github.com/user-attachments/assets/7e2778cb-92d1-49ae-a765-456e2da345f4))

* Graph your MMR evolution over time ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/dde70ac4-3426-4f34-827d-117526f34340))
* View a list of recent perfect games (WARNING: currently broken) ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/87016cda-2416-4fc2-b6e4-66a78ca49dc1))
* Battle simulator!
    * Simulate any board positions ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/e8d8e63e-6f38-4168-a019-893cff9364a6))
    * You can customize more or less everything. The only thing missing at the moment is the players' hands, which will come later
    * Let the app find the best positioning for you (See [RDU using this feature](https://youtu.be/PIfGFG9wnZg?si=Ultk_tINjnQTc0X1&t=1651))
    * Export your board to share with friends (and of course import the code in the app)

## Overlays

### Battle odds

* View the odds to win each battle ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/59457e2c-4336-4a55-b758-14b057bd50b9))
  * You can configure this to only show up once the battle is over
  * You can also see play-by-play examples of how the simulation went for a specific battle ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/23ec0552-a881-43af-ab70-50dc35fdceb1))

### Cards list

* Browse all the cards available in the lobby, including their golden versions. They can be grouped by tier, mechanics or tribe ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/24b257e9-44eb-44fe-81e0-69f92d73cd3e))
  * Also includes a current turn counter
* The cards shown update dynamically based on what tribes are in the lobby, what hero or hero power you currently have  
  * For instance, show the Zerg cards when you have Kerrigan's hero power
* Browse the compositions that you can build, along with how strong each one is ([picture](https://github.com/user-attachments/assets/ff1a7757-a5c4-4c9a-a23d-e0721d4f08ef))


### Others

* Mouse over the leaderboard to view information about your last opponent, like their last board, when they leveled up or if they had new triples since the last time you fought them ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/6f1124a7-b38d-448c-812e-a30a1c4736ca))
  * Also quickly see who your last opponent was
* See a recap of your current play session - number of games played, placements, last warbands and MMR changes since your last reset ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/8f409fed-c6bf-485f-a80c-d2623442cbfc))
  * You can view the board you ended up with each hero simply by mousing over them ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/cb43877d-46f1-4ba9-afb0-2ab5a81ca0ce))
* Get various counter widgets that keep track of useful information, for you and your viewers if you're streaming, like the current Blood Gem values ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/b9734514-6cb9-441c-892d-d3af03b3fae7)), how much more gold you'll get next turn ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/76c96495-a424-48ad-9592-b898315d1f5e)), and more.
* Highlight specific minions in the shop so you don't accidentally miss one you're interested in ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/55b6c785-2d0f-4991-a289-669e47df1724))
* Show the list of available / banned tribes as a widget. A bit redundant now that you can show the tribes in the minions list itself, but still very visual ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/9a561564-8e61-4a4d-8326-6546b92ca875))
* See achievements completed for each hero during hero selection ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/4f81711e-60fa-4c1d-a7bf-8166b9bb1a1a))
* View the MMR of your opponents ([picture 1](https://github.com/Zero-to-Heroes/firestone/assets/7889624/a461e075-6b49-4bb3-8ce0-15bbec8059b3), [picture 2](https://github.com/Zero-to-Heroes/firestone/assets/7889624/f3ce062a-658c-4648-93cb-5584077403af)). NOTE: this uses the official leaderboards to do a name lookup; as such, it is not totally reliable, and won't work for low- or medium-MMR players.


## BG window

The BG window is another window, ideally used on a second screen, but that can also be displayed as an overlay if you're in a single-monitor setup. 

* View stats for each hero when selecting which one to pick ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/47aa5484-38dc-4b68-85f8-ee015d4c36f9))
* View live info on all your opponents (last boards, tavern update timings, buddy upgrades, quests) ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/cc54fac4-f73b-4a4b-96bd-b45eff0c21fe))
* Get live stats on your game: all players HP graph, warband composition, total warband stats ([picture 1](https://github.com/Zero-to-Heroes/firestone/assets/7889624/08aa3069-c7a3-4107-99f0-247fed0216fa), [picture 2](https://github.com/Zero-to-Heroes/firestone/assets/7889624/e47f05a8-47ef-4a2b-8b24-3ad746cd15aa), [picture 3](https://github.com/Zero-to-Heroes/firestone/assets/7889624/b4024057-2026-4dbf-afd9-a833a555959c))
* View all your battles from this game ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/ba5b6a37-423c-469b-99bb-4988ff8f698e))
  * Easily change the minion positioning in any one of them and resimulate it. You can also export it into the app's simulator if you want more control




# Arena

Premium features are listed [here](https://github.com/Zero-to-Heroes/firestone/wiki/Premium-features#arena)

## App window

* View the list of all your runs, along with your final rewards (TODO: replace the [picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/7bd31d69-b5eb-4972-8fdd-9b461a545f4d) with something that has more details once I get to play some Arena)
    * Also see your deck score ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/b372c240-d4f8-4c8a-9ed2-5cac1575b6b0))
    * See your current in-progress run ([picture](https://github.com/user-attachments/assets/0cca02a9-cf95-4158-8db7-f49e774f9f73))
* Class Tier List ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/a1c60808-5e4a-49cf-8a10-d4bea8beddd8))
* Card stats ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/49d7ba99-998a-4719-b7bb-22f77d2906dc))
* View a list of recent decks that went to 10+ wins ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/7148da4f-d779-4792-b0ce-23649e5eb20c)) and view details about their draft ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/7dbb6c91-d9c7-4086-b1f9-814db1daeda0))
* View a recap of your personal stats ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/8912950a-740b-4894-9168-d442949c9d33))

## Overlays

* View stats for each of your options / picks ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/022c33e7-0b62-42ec-8312-cba61872c84e)). 
    * One free draft per week, and unlimited with Premium
    * Stats also show up during redraft ([image](https://github.com/user-attachments/assets/cf6818c4-dc27-4cf7-9999-d4bff653553a)) and when inspecting the entourage cards for legendaries ([image](https://github.com/user-attachments/assets/dfe9173d-451b-4c16-bb04-f951cd1eb0f8))
* When removing cards from your deck, you can see the stats for all the cards in your deck ([image](https://github.com/user-attachments/assets/6b1e0d1b-78d2-4336-8cc1-1a463ef38129))
* Highlight synergies with your deck when mousing over a card while drafting ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/765b2c10-86fe-48e8-94d7-a48c46a69bfc))
* See mulligan information directly in the overlay. It tells you, for the archetype you're playing, which cards have the biggest impact when kept during mulligan, and how much others keep this card during mulligan ([video](https://github.com/Zero-to-Heroes/firestone/assets/7889624/fa776751-ec63-4b3d-9372-5374b34635c8)). Details about where this data comes from (ranks, sample size) is also visible, and can be changed    
    * Free users can have access to the mulligan overlay info a few times per day, and it is unlimited for premium users
* Current season recap widget ([picture 1](https://github.com/user-attachments/assets/e9f36253-e4d3-4d23-a3fe-028a903ede8a), [picture 2](https://github.com/user-attachments/assets/e16dc95d-d57e-467c-988c-69bca57d5a71))




# Tavern Brawl

## App window

* View a recap of each class' winrate for this week's brawl, and quickly copy a deck code to play the brawl with ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/693feb9f-4508-4037-9b7e-aa9c24e9cbc7))

# Mercenaries

Premium features are listed [here](https://github.com/Zero-to-Heroes/firestone/wiki/Premium-features#mercenaries)

## App Window

* View a detailed recap of your mercs progression (see the [picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/aee325fd-c01a-4509-aa06-d29105c9d6f1)). Most notably, it tells you how many Coins are needed to max each one.
* Get a quick overview of your PvP teams ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/6099d563-1c0e-48a0-aa28-e8812fed9827))

## Overlay

* While in battle, view a recap of your team, their abilities, equipment and the number of time each skill has been used ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/b1d2881f-14bb-4ad4-afe4-c4a4536367c1))
  * Same for your opponent
  * When mousing over an ability, all its synergies are highlighted ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/47c16bd1-5489-4204-a26b-6c6b229f919c))
  * Update the speed of the abilities as buffs / debuffs are applied, and lists the current active buffs ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/451bbd3d-1dda-432d-9179-48ae64c938fe))
  * Includes the current turn in the battle, as well as the total number of turns since starting the map ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/46a2d790-f6a0-4837-ab94-d82e56f9d710))
* While playing in PvE, see a recap of the action queue ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/884f8206-044d-43ab-8e67-1bf1101fecb5))
* View the list of Tasks tailored to your current team, as well as their current progress ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/4dda2bdc-8fce-4d87-9e93-3b5c864d27b8)). 
* You can also automatically create a team for the daily tasks, that will include the favorites you set up in the settings ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/cb083752-e4eb-42d4-aa82-699841bb1fe1))
* Mousing over a loot when picking a treasure highlights the synergies your team have with this treasure ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/8113df68-d71b-4e7a-bf35-90d159292cda))

# Replays

* View a list of all your past games ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/27d643a4-14f5-41fd-ab4c-773889336ad7))
  * You can filter by game mode, then each game mode has a set of specific filters
  * You can notably filter by hero for the BG replays, or by hero/deck for constructed
  * You can also search for specific opponents
* You can view a play-by-play replay of all your games (including BG!), either directly in the app or online in your browser ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/af0a2f59-8849-4ad2-96c5-9a0cfdb265f7))
* For BG games, you can view the recap of the live stats of the game, including the full battle history and the odds for each battle ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/51917aac-c0ea-4d1a-8c82-5fc28b033f1b))
  * You can directly import any battle in the simulator and see how you could have positioned your minions differently to improve your odds

# Achievements

* View a recap of all the Hearthstone native achievements in an easy-to-browse, reactive view ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/0763a12e-5894-40c2-a0db-d92b17fb8678))
* Pin any number of the HS native achievements to view their progress in real-time while in game ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/905e6586-c569-46b1-bd58-cce4a9fa7f70))
* Try to complete a number of unique achievements that are exclusive to Firestone ([picture overview](https://github.com/Zero-to-Heroes/firestone/assets/7889624/45310b00-0d76-4ce2-addc-3c35db18320f), [picture amazing plays](https://github.com/Zero-to-Heroes/firestone/assets/7889624/6a680ca4-bbb9-4553-9f0c-7798298c4aaa), [picture bosses](https://github.com/Zero-to-Heroes/firestone/assets/7889624/6a05e537-2928-43b3-8e4d-33f56a3130fa))

# Collection

Premium features are listed [here](https://github.com/Zero-to-Heroes/firestone/wiki/Premium-features#collection)

* Track your packs opened since you started playing Hearthstone (so including times before Firestone, or the packs you opened on other platforms like mobile) ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/89f4d30c-37f3-45ff-9905-fde1b73c9097))
  * Also see your five best packs ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/e0a63737-7bfc-4c5a-99d1-09a09627845d)). This however only tracks the packs opened while Firestone was running.
* Track the pity timer for each pack ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/a7b1b2f0-1058-4590-9e1e-5845bd8e0787)).
  * This only includes the packs opened while Firestone was running, so be careful if you also open packs on mobile
* See an overview of your full collection with highlights of your complete sets ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/60998337-ae27-45e3-8b9f-efab73b0bcc4))
  * Includes the details on each of your cards, with the total number of copies you have (not limited to x9) ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/21430342-1986-42d9-87af-1cfd3b849334))
* Listen to all the sound effects for cards, in any of the Hearthstone-supported languages ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/8084eaa2-e164-4424-9961-723ea138dfe2))
* See an overview all the card backs, and see at a glance how far along you are to having them all ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/2c6e73c9-0c4d-4cd5-9288-94a4bff3c355))
* Same for the hero skins ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/9a8f2d52-f49a-4b95-bbf4-6fb534f40cfc)) and the list of Coins ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/c1924608-384b-46d5-a29f-fdc43062c3b3))
  * The skins are available as well for Battlegrounds ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/ae92ac64-6222-41ad-b995-c101e7d000f1)) and Mercenaries
* Get notifications when you open new cards / second copies ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/82bb8810-b5d4-4f78-95de-d8746c6ab973))

# Profile

* View a recap of your ALL-TIME stats for the various game modes. This includes all platforms (PC, mobile) and the time when you didn't have Firestone running:
  * Ranked ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/9c3c735d-cb68-4984-bbd4-fdd6d53bbf95))
  * Arena ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/c37c1f41-7795-48ac-901a-0cc85f61228c))
  * Battlegrounds ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/d45ed405-4800-4a14-b382-af3dd9a92018))
  * Duels ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/59308d46-efa1-44b0-93ea-3c1f17828ff7))

# Streams

* View a list of all streamers currently playing with the Firestone Twitch extension enabled ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/e4a17c23-c97f-4f8e-9845-9b0dd0f145bf))

# General

Premium features are listed [here](https://github.com/Zero-to-Heroes/firestone/wiki/Premium-features#general)

* Broadcast your current status on Discord ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/b0b110ca-5fe3-40e0-9367-1a13985b6083))
* Get notified when it's your turn to play (taskbar icon blinks)
* The app is highly customizable, and almost every feature can be enabled or disabled separately. 
  * Also size, opacity can be changed for almost everything
  * Redefine some of the colors used in the app to better suit your tastes / needs ([picture](https://github.com/user-attachments/assets/f162cab8-0871-49ba-9ba2-437a7cd27230), [video](https://github.com/Zero-to-Heroes/firestone/assets/7889624/b26a51de-386d-4b6f-a545-8d0c887ccee1)). 
      * The things you can tweak are for now very limited, but let me know (here or on Discord) if there are other things you want to change!




# Twitch

Firestone comes with an extension for Twitch (you can set it up from the Settings of the app). It gives your Twitch viewers a lot of cool capabilities, listed below.

## Constructed

* Interactive decklist, with all the in-app features (related cards, synergies, modern tracker layout that can be enabled) ([picture 1](https://github.com/Zero-to-Heroes/firestone/assets/7889624/caa7ccc4-49eb-4652-9294-300f65e4f454), [picture 2](https://github.com/Zero-to-Heroes/firestone/assets/7889624/ca61fbf8-0e69-4be2-bef1-b73da6e8620d))
* Mouse over any element of the game area (cards on board, in hand, hero power, weapon) to see a tooltip with the details of the card

## Battlegrounds

* Mouse over the opponents on the leaderboard to view the last known information (last known board, tavern update timings, etc.) ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/564efb67-1034-405d-a4cf-bc4e8950dc3a))
* Quickly see an overview of the status of all players in the lobby ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/bf3c39c2-f44f-49ab-9f96-7c1f4e31a6f2))
* Show battle odds ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/bfa656f3-2650-4139-92e2-4a05a1b494e7))
* Interactive minions list ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/f518f3d7-bf94-4b13-8d06-f6561fa6d038))
* Mouse over any element of the game area (cards on board, in hand, hero power, quests, anomalies) to see a tooltip with the details of the card ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/0a9ce938-9014-46d1-b54b-bb3b99188881))

## App

* Appear in the Streams tab inside the app to increase your visibility. You only need to play with the Firestone Twitch extension running ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/e4a17c23-c97f-4f8e-9845-9b0dd0f145bf))


# Duels

Premium features are listed [here](https://github.com/Zero-to-Heroes/firestone/wiki/Premium-features#duels)

## App window

* Get an overview of all your runs ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/e181c05a-0418-416a-8bf5-65d9651a89ef))
* See an overview of all your decks ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/60bf741b-d0ac-4645-80ae-49fb364c8cbd))
* View details of the deck for each run ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/64c5c663-f5c9-44d9-8d06-f3f9fdcac52b))
* Browse meta stats for heroes, hero powers and signature treasures for Heroic Duels ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/1fc20515-c985-47b9-ae05-f8e4dec68e1a))
* Browse meta stats for active and passive treasures for Heroic Duels ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/01d43d71-b2f1-4afe-b7d2-bf1921207da0))
  * Both these sections have a lot of filters to filter the data further
* View a list of decks played by the community that reached 10+ wins in Heroic Duels ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/15d5ee62-622a-4ecc-ac6a-30e97a3d130c))
  * View the details of a run, including all loot and treasures picked, as well as the starting and final decklists ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/f2c3934b-44dc-42da-aed1-a4fb17a08285))
  * Here as well, there are tons of filters available
* View a global Duels leaderboard, both for Casual and Heroic ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/7f6dc716-b55f-4452-bb2c-62eda0f6cb79)). Please note that they only include data of people using Firestone when playing.
* Browse all current card Buckets ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/4c435c66-c6d4-4416-8ef5-90d967ea2f38)).
  * You can filter by class
  * Show the offering rate for each card
* The Deckbuilder is similar to the Constructed one, except that it also shows you all the buckets you can be offered later in the run based on the cards you already have in your deck ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/56bc4ef1-40ca-4976-837a-3ec421abcd25))

## Overlays

Note: I'm planning a global revamp of some how the overlay features work, and it's possible (even likely) that most of these will become premium-only. The info will still be available inside the app itself (but you'll need to click a couple of times)

* When selecting a hero / hero power / signature treasure, view their average win-rate, popularity, and how many high-wins decks the app has in store ([hero picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/a8206696-6084-4cb6-a3d4-10ab39fa5fdf), [hero power picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/60016d66-9009-42af-a20d-45ba57ae5cde), [signature treasure picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/4c145c98-82ab-47dd-a16c-dbf1e5fc9e57))
* When building a deck, you can quickly copy the code of a deck that achieved 10+ wins for this hero / hero power / signature treasure combination, as well as browse all these decks if you want more details ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/8898a102-6a61-47de-9d35-c0953f4e2b0c))
* View the synergies when picking up Treasures between fights ([picture](https://github.com/Zero-to-Heroes/firestone/assets/7889624/ebcfb7e8-3082-45fb-9a38-e03f896e4820))
