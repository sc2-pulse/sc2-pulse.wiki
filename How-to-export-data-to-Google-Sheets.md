## Add the SC2Pulse library to your sheet
* Extensions->Apps Script
* In Apps Script: Libraries(+)->Add a library, script id `10zJF-kY_ODbhzLlYztV2Ju_nH9PGftxnUOThYRDmshBj62w0DqtjrxWT`

## Define functions
You can't call library functions directly from your sheets, so you have to redefine required functions in Apps Script and call the lib there.

Add the following code in the Apps Script editor
```js
function summary1v1(characterIds, depth, sortBy = "id") {
  return SC2Pulse.summary1v1(characterIds, depth, sortBy);
}

function summary1v1Clan(tag, region, depth, sortBy = "id") {
  return SC2Pulse.summary1v1Clan(tag, region, depth, sortBy);
}
```

## Import data from SC2 Pulse
Now you can use the defined functions as regular functions in sheets.

### summary1v1
`=summary1v1(characterIds, depth, sortBy)`
* `characterIds` Character ids(can be found in the url, `id` parameter). Int array.
* `depth` Summary depth, days. Integer.
* `sortBy`Sorting options, descending order. Case insensitive. String.
    * `ID` character id
    * `GAMES`
    * `RATING_MAX`
    * `RATING_AVG`
    * `RATING_LAST`

Example: `=summary1v1({236695, 2918753}, 60)`

### summary1v1Clan
`=summary1v1Clan(tag, region, depth, sortBy)`
* `tag` Clan tag. Case sensitive. String.
* `region` Clan region. Case insensitive. String.
    * `EU`
    * `US`
    * `KR`
    * `CN`
* `depth` Summary depth, days. Integer.
* `sortBy`Sorting options, descending order. Case insensitive. String.
    * `ID` character id
    * `GAMES`
    * `RATING_MAX`
    * `RATING_AVG`
    * `RATING_LAST`

Example: `=summary1v1Clan("Heroes", "EU", 30, "games")`

## Misc
* Live example: https://docs.google.com/spreadsheets/d/15SRUDoxjLclBZMY-TZs_yUnZnI9M4-ZesXhf_BEE66E/edit#gid=0
* Google sets quotas for Apps Script libraries, so it may take up to 10 seconds to load the data. The delay is on Google's side.