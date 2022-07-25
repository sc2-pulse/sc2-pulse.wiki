## How to
Only 1v1 data is supported atm.
* Find your profile here https://www.nephest.com/sc2/?#search.
* Copy your profile id from the profile url. For example `https://www.nephest.com/sc2/?type=character&id=236695&m=1#player-stats-mmr`, copy the `id` parameter, in this case the id is `236695`.
* Add a new chat command. In this example the profile id is 236695 and summary depth is 120 days.
```
!addcom !mmr $(eval ($(urlfetch json https://www.nephest.com/sc2/api/character/236695/summary/1v1/120)).map(s=>`${s.race.toLowerCase()}: ${s.ratingLast}, ${s.ratingAvg} avg`).join(" | "))
```

Output example:
```
zerg: 7548, 7391 avg
```
## SC2 Pulse url
Url template: 
```
https://www.nephest.com/sc2/api/character/${profileIds}/summary/1v1/${depth}/${races}
```
Parameters:
* `profileIds` int array. Multiple ids example (for alts): `1,2,3`.
* `depth` int. Summary depth(days). 120 days max.
* `races` String array. Optional race filter. Multiple races example: `TERRAN,ZERG`.
    * `TERRAN`
    * `PROTOSS`
    * `ZERG`
    * `RANDOM`

Example: 
```
https://www.nephest.com/sc2/api/character/236695/summary/1v1/120
```
This pulls 1v1 summary of profile 236695, 120 days depth.

## Data mapper
You want your data to be transformed into a single line of text. The esiest way to do it is to apply a chain of `.map().join()` functions.

### map()
Here you can define format and data you want to show

Available fields:
* `race`
* `games`
* `ratingAvg`
* `ratingMax`
* `ratingLast`
* `leagueTypeLast`
* `globalRankLast`

Example:
```js
.map(s=>`${s.race.toLowerCase()}: ${s.ratingLast}, ${s.ratingAvg} avg, ${s.games} games, ${globalRankLast} rank`)
```
This function maps SC2 Pulse data to a string like
```
terran: 1234, 1234 avg, 50 games, 1 rank
```

### join()
Here you can define a separator for races and profiles

Example:
```js
.join(" | ")
```
This function will separate your entries with " | " string, like
```
protoss: 4321, 4321 avg, 10 games, 100 rank | terran: 1234, 1234 avg, 50 games, 1000 rank
```