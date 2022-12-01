You can use these APIs directly to build interesting stats, infographics, or just for fun. If you publish anything, be sure to credit Firestone as the source of the data.  
If you want to use data for a public app, please reach out to me on [Discord](https://discord.gg/FhEHn8w)

# API links

A few placeholders used at various places in the APIs:  
* %timeSuffix% can be replaced by 'all-time', 'past-three', 'past-seven' or 'last-patch' to get data for different time periods
* %tribeSuffix% is either 'all-tribes' (recommended), or a combination of five tribes, separated by a hyphen (-), and using the tribe id as defined in https://github.com/Zero-to-Heroes/hs-reference-data/blob/master/src/enums/race.ts (but the sample size is usually too small)

## Battlegrounds

* Hero stats: https://static.zerotoheroes.com/api/bgs/heroes/bgs-global-stats-%tribeSuffix%-%timeSuffix%.gz.json
* Perfect games: https://static.zerotoheroes.com/api/bgs-perfect-games.json
* Quest stats: https://static.zerotoheroes.com/api/bgs/quests/bgs-global-stats-%timeSuffix%.gz.json
