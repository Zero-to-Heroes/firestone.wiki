All the achievements are stored on the [achievement repo](https://github.com/Zero-to-Heroes/firestone-data/tree/master/achievements).

# Overview

Here is an example of an achievement:

```
	{
		"id": "amazing_plays_deal_damage_1", // Unique identifier of the achievement
		"type": "amazing_plays_deal_damage", // All achievements of the same type are grouped under the same category
		"name": "Burn Them All!",
		"icon": "boss_victory", // Usually you don't change that. Will probably have more uses later on
		"root": true, // When you have several-stepped achievements (like deal 20/50/100 damage), the root is used to indicate the first achievement of the series
		"canBeCompletedOnlyOnce": false, // Not used anymore
		"priority": -1, // The order in which it should appear in a multi-step achievement. The lower priority will be the first steps
		"displayName": "Achievement completed: Burn Them All! (Diamond)", // What is displayed in the notification when you complete it
		"emptyText": "Deal at least 120 damage during one Ranked Standard game", // The text that appears when the achievement is not completed
		"completedText": "You dealt 120 damage in Diamond or better", // The text that appears when the achievement is completed
		"displayCardId": "BRM_027p", // The card that is used as an image for the achievement
		"displayCardType": "minion", // Whether the card used as a reference is a minion or a spell
		"difficulty": "rare", // Not used yet
		"maxNumberOfRecords": 3, // Not used anymore
		"points": 17.0, // Not used yet
		"requirements": [ // Will be described below
			{ "type": "GAME_TYPE", "values": ["7"] },
			{ "type": "RANKED_MIN_LEAGUE", "values": ["1"] },
			{ "type": "RANKED_FORMAT_TYPE", "values": ["2"] },
			{ "type": "TOTAL_DAMAGE_DEALT", "values": ["120", "AT_LEAST"] }
		],
		"resetEvents": ["GAME_START"] // Will be described below
	},
```

## Requirements

An achievement is a collection of small checkboxes that need to be ticked, which are called Requirements.  
In the example above, the achievement has 4 requirements: GAME_TYPE (should be ranked), RANKED_MIN_LEAGUE (should be at least Diamond), RANKED_FORMAT_TYPE (should be standard), TOTAL_DAMAGE_DEALT (should deal at least 120 damage).

The list of requirements are not documented yet, so please contact me :)  
You can see the list of all existing requirements at https://github.com/Zero-to-Heroes/hs-game-parser/blob/master/src/test/java/com/zerotoheroes/hsgameparser/achievements/Requirement.java  
Their implementation is done in https://github.com/Zero-to-Heroes/firestone/tree/master/core/src/js/services/achievement/achievements/requirements

If you'd like to add a requirement, for now the recommended way is to tell me, and I'll either implement it myself or I'll give you more details on how to do it.

Once all requirements are completed, the achievement itself is completed, and the app will award it and display a notification.

## Reset events

There are events that reset the completion of all the requirements. Typically, these are the GAME_START or GAME_END events.

# Generation

The achievements are for now generated via Java unit tests. See https://github.com/Zero-to-Heroes/hs-game-parser/tree/master/src/test/java/com/zerotoheroes/hsgameparser/achievements/generator