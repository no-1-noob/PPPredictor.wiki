
## Session
| Option | Default | Meaning
|----------|:-------------:|-------------|
|Display session values|false|Show the Session values (PP / Rank / CountryRank) of the start of the session instead of the current values
|Reset session after X hours|12|Time after which the session is automatically reset|

## General
| Option | Default | Meaning
|----------|:-------------:|-------------|
|Enable version checker|true|Check if a new version is available on github and display in the main menu
|Enable predictor switch by playlist|true|Switch predictor to the right predictor for a playlist (Supports BeatLeader and Hitbloq [HB also switches pool])
|PP gain calculation|Weighted|Show weighted gain, or only against your PB on this map
|Highlight loss threshold|-10|When 'PP gain calculation' set to 'Raw' values above the threshold and below 0 are marked orange


## Leaderboard specific settings
### HitBloq
| Option | Default | Meaning
|----------|:-------------:|-------------|
|Map pool sorting|Popularity|Set how the pools are sorted, popularity or alphabetically

## Main menu position presets
| Option | Meaning
|----------|-------------|
|Position preset|Move the main menu PPPredictor to a predefined spot. Select the dropdown and click the apply button below

## Counters+
These Settings are available in the mod settings menu and in the counters+ settings menu
| Option | Default | Meaning        |
|----------|:-------------:|-------------|
| Scoring type | Local | Global: compares your current score with the max score of the whole song. <br /> Local: compares your current score with the max score at the current time in the song.
| Display type | PP | Multiple display types, with/without PP suffix, Brackets and PP Gain
| Use leaderboard icons | true | Show icons of the leaderboard instead of the name
| Use custom map pool icons (if available) | true | Use icon of the map pool instead of the leaderboard (currently only HitBloq)
| Highlight if target % is reached | true | Highlight the leaderboards if you surpassed the % you selected in the main menu PPPredictor (only when icons are turned off)
| Hide when unranked | true | Hide the PP-Counter for the leaderboards when the song is not ranked on it

## Reset
| Option | Meaning
|----------|-------------|
|Reset Cache| Delete all caches that PPPredictor has Stars, Your scores, etc. (usefull if a big ranking changes have happend)
|Reset Settings| Reset the PPPredictor settings to the default values