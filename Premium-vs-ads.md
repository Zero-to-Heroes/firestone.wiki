The digital ads revenue model is starting to show its limits. In April, ad revenues for Firestone per (non-subscribed) user will roughly be 25% of what it was in 2022. This means that the current business model is not viable for me anymore, and forces me to rethink how Firestone generates revenue (or stop working on it full-time).

## Second ad space for free users

The space to the right of the app's main window used to contain a single ad space at the bottom, with room at the top for more information. On many screens, nothing was shown there at all.  
The right column will now contain another ad space. This lets me rework the app in the following way:  
- for free users, the right side of the app is now dedicated to ads
- for premium users, the right side will now be fully available to display information, and if there is no information at all, it will be collapsed to give more room to the main content.

<img src="https://user-images.githubusercontent.com/7889624/226454019-4e1d82b0-eaba-4c8a-87f1-472201f04347.png"  width="600">

I think it is not too bad. Most of the information that used to be there can be seen it via other (though less convenient) means directly from the app as well. As for the information that is now exclusive to premium users, I feel that it's usually not vital information, but rather nice-to-have bonuses (like the cards history).

As usual, I'm open to feedback, so let me know what you think on [Discord](https://discord.gg/FhEHn8w)


## Real premium plan

As for the features that will be premium-only, I'm still thinking about it. 

The additional ad space for free users means that any information that used to be in the sidebar is now premium-exclusive. In most cases, this was QoL, nice to have stats / information that is not critical to using the product, so I think that giving this to users who financially support the app is ok.

Pure QoL features are good candidates (like showing things in the overlay that you can access otherwise). As much as possible, I want to keep the data (that you, the community, provide) free. There might be paid features around the data if they require some more advanced processing, but basic stats should stay free.

### Premium features

The following features are only available to premium users, starting version 11.0

#### Website

Premium users will have full access to https://www.firestoneapp.gg, which will provide some of the information that is present in the app but directly on the website, to be accessed from everywhere.

The following sections are available at the moment:  
- Battlegrounds: see meta hero stats, filtering by tribe and seeing each tribe's impact on a hero's average placement

<img src="https://user-images.githubusercontent.com/7889624/232516690-1a242997-126d-4f99-b200-f5dc2d383f36.png"  width="600">

- Duels: browse all the hero / hero power / signature / active / passive treasure data, along with a ton of filters

<img src="https://user-images.githubusercontent.com/7889624/232516836-e13f692d-c3fb-46b3-89c8-325fbaedf51f.png"  width="600">

- Profile page: get an overview of your Hearthstone profile, and share it with others

<img src="https://github.com/Zero-to-Heroes/firestone/assets/7889624/f9204b6d-e394-4ed5-a98e-0e1f6543f9c3"  width="600">


#### Battlegrounds

- BG hero selection overlay and hero tier information to premium-only. The information is already available in the BG window (that you can bring up with Alt + B), and overlaying the information on the hero selection screen is just convenience.  

<img src="https://user-images.githubusercontent.com/7889624/226450640-ffb2d686-b1de-4633-944a-69b0f8f983df.png"  width="600">

- Quickly see all the heroes information by pressing "Tab" while in the lobby

<img src="https://user-images.githubusercontent.com/7889624/226672120-67ec0fb1-2f19-4fa8-8d3b-56773c7ff312.png"  width="600">

- View the strategy tips for your current hero directly in the overlay

<img src="https://user-images.githubusercontent.com/7889624/226881489-d9035458-f616-4e2f-bb11-8111a295b8dd.png"  width="600">

- See the tier list and MMR / tribes filter on the BG window during hero selection (you need to go to the app's main window to get the info otherwise)

<img src="https://user-images.githubusercontent.com/7889624/226657746-227867a6-e235-4d02-86aa-7b39996621ef.png"  width="600">

- View your win/loss records against all the opponents of the lobby

<img src="https://user-images.githubusercontent.com/7889624/226663955-a491b974-3f7e-4b71-a126-32cc0fd1f4a1.png"  width="800">

- View detailed stats during and at the end of your match

<img src="https://user-images.githubusercontent.com/7889624/226664330-e362b385-fd72-4dc2-90ac-79b342d7957c.png"  width="600">

- See a graph of your winrate odds, fight by fight

<img src="https://user-images.githubusercontent.com/7889624/226668953-d3ab39c3-8eec-48f9-9329-61df208aa309.png"  width="600">


- The ability to use a remote battle simulator. This is mostly useful if the local simulation causes some lag on your machine, as getting the results from the remote simulator is slower than running the sim locally.

- Tier list summary on the BG heroes page (even if you change the hero sorting)

<img src="https://user-images.githubusercontent.com/7889624/226451893-4f66f3e7-72bd-47d0-a8d5-f1338b6ae357.png"  width="600">

- View the last replays with a given hero directly on their Stats page

<img src="https://user-images.githubusercontent.com/7889624/226452046-0aba893f-fd77-4d71-a312-bf311f0fd302.png"  width="600">

#### Constructed

- See the deck overview as well as the last replays for that deck, directly on the deck page

<img src="https://user-images.githubusercontent.com/7889624/226451140-89c5a319-fbcf-4c2b-b502-289e0ee74276.png"  width="600">

- More comfortable view for the Deckbuilder, which can now take the whole app space

<img src="https://user-images.githubusercontent.com/7889624/226451591-6b9e3ac1-93c5-4e73-adc1-5d21309dcbde.png"  width="600">

#### Mercenaries

- More room on the Mercenaries page, to show all the Coins columns by default

<img src="https://user-images.githubusercontent.com/7889624/226452317-4189fed4-356f-47f5-95e9-708909a5de05.png"  width="600">

#### Duels

- Stats summary aggregated over all your Duels runs

<img src="https://user-images.githubusercontent.com/7889624/226452474-0466e998-a813-41ba-8a66-3dd54e4c1ca4.png"  width="600">

- More space when using the Duels Deckbuilder and Buckets tabs

<img src="https://user-images.githubusercontent.com/7889624/226452728-49609b97-7b7a-42b2-a25d-332d92393113.png"  width="600">

#### Arena

- Stats summary aggregated over all your Arena runs

<img src="https://user-images.githubusercontent.com/7889624/226452806-01f291fb-8bec-4ffd-83e5-9cd6f7880846.png"  width="600">

#### Replays

- Detailed recap of any past match's stats in the Replays tab (only for Battlegrounds for now):

<img src="https://user-images.githubusercontent.com/7889624/226453118-8f6cb8bd-6d9e-464f-997b-855dae7e0e98.png"  width="600">

#### Collection

- See your chronological cards and packs history (all-time packs are still available to all users for free)

<img src="https://user-images.githubusercontent.com/7889624/226453238-13cd80d9-9aed-44d1-9286-53573600544e.png"  width="600">

- See detailed stats for the cards you've collected on each set

<img src="https://user-images.githubusercontent.com/7889624/231276436-f08caaa7-e580-4aef-b675-fd7d0ad30c56.png"  width="600">

