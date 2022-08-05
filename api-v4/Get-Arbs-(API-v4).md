
# Arbs request 

To get a list of arbitrage situations (arbs) that match your search criteria use one of following endpoints:
* Prematch arbs: `https://api-pr.oddsmarket.org/v3/bookmakers/{bookmakerIds}/arbs`
* Live arbs: `https://api-lv.oddsmarket.org/v3/bookmakers/{bookmakerIds}/arbs`

Below is the query part construction template. 
The template is given for GET request, however you can send query either as GET, as well as POST request.
It is also possible to include `Accept-Encoding: gzip` header in request to receive compressed response.

`/v3/bookmakers/{bookmakerIds}/arbs?apiKey={apiKey}&requiredBookmakerIds={requiredBookmakerIds}&sportIds={sportIds}&grouped={grouped}&eventId={eventId}&minPercent={minPercent}&maxPercent={maxPercent}&limit={limit}&excludedBetIds={excludedBetIds}&excludedEventIds={excludedEventIds}&excludedBkEventIds={excludedBkEventIds}&excludedArbIds={excludedArbIds}&sortBy={sortBy}&format={format}`

## Request parameters
| Parameter | 	Description                                                                                                                       | 	 [Type](https://mariadb.com/kb/en/data-types/) |	Required |
|------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
|apiKey| 	Your secret oddsmarket API key                                                                                                    | 	VARCHAR                                        |	true|
|bookmakerIds| 	A list of comma-separated bookmaker ids that may be used for forming arbs                                                         | 	VARCHAR                                        |	true|
|requiredBookmakerIds| 	A list of comma-separated bookmaker ids to filter arbs so that at least one of requiredBookmakerIds must be participant of an arb | 	VARCHAR                                        |	false|
|sportIds| 	A list of comma-separated sport IDs                                                                                               | 	VARCHAR                                        |	false|
|grouped| 	Group arbs by event. If `true`, only single arb with highest parcent that matches other filters is selected per event.            | 	BOOLEAN (`true` or `false`)                    |	false|
|eventId| 	Return arbs only for specified event                                                                                              | 	BIGINT                                         |	false|
|minPercent| 	Minimum arb percentage                                                                                                            | 	FLOAT                                          |	false|
|maxPercent| 	Maximum arb percentage                                                                                                            | 	FLOAT                                          |	false|
|limit| 	Maximum number of arbs returned. The minimum value is 1, maximum is 100, default value is 20.                                     | 	INT                                            |	false|
|excludedBetIds| 	A list of comma-separated outcome IDs that must be excluded from the search                                                       | 	TEXT                                           |	false|
|excludedBkEventIds| 	A list of comma-separated event IDs that must be excluded from the search                                                         | 	TEXT                                           |	false|
|excludedArbIds| 	A list of comma-separated arb hashes that must be excluded from the search                                                        | 	TEXT                                           |	false|
|sortBy| 	Arbs sorting. See possible options in the table below.                                                                            | 	VARCHAR                                        |	false|
|format| 	XML or JSON format. Default is JSON.          | 	VARCHAR                                        |	false|


### Arbs sorting options

Possible options for arbs sorting

| 'sortBy' parameter value | Applicable to                                                                              | Explanation                                                                                |
|--------------------------|--------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| `percent` (default)      | Live, Prematch | Sorting by arb profitability. Arbs are sorted from highest percentage to lowest            |
| `arbAge`                 | Live, Prematch | Sorting by arb age. More recent arbs will appear on top.                                   | 
| `beginningTime`          | Live, Prematch | Sorting be event start time. Arbs on events which started earlier will be returned on top. | 
| `middleValue`            | Live, Prematch | Sorting by number of points in middle arbs                                                 |
| `roi`                    | Prematch | Sorting by «investment profitability for period»                                           |

## URL example

`https://api-pr.oddsmarket.org/v3/bookmakers/1,2,3,4,5/arbs?apiKey={your_API_key_here}&requiredBookmakerIds=1,2&sportIds=6,7&grouped=true&minPercent=1.1&maxPercent=5.5&limit=20&sortBy=percent`

# Response

## Json response example

```json
{
  "arbs": {
    "60f79e7fb18014ff5f1c17e7b1e2a83e": {
      "eventId": 42676551,
      "percent": 6.043,
      "middle": 0.0,
      "createdAt": 1658240539,
      "updatedAt": 1658240798,
      "roi": 0,
      "arbType": "8:1",
      "type": "live",
      "betIds": [
        "NjUyOTM1MDE1fDEsMC4wLDYsMCwwLDA",
        "NjUyOTMxNTA1fDIsMC4wLDYsMSwwLDA"
      ],
      "periodId": 6,
      "formulaId": 1
    }
  },
  "events": {
    "42676551": {
      "leagueId": 4535,
      "name": "Sorrentino, Luigi - Virtanen, Otto",
      "homeId": 755971,
      "awayId": 893938,
      "startedAt": 1658237400000
    }
  },
  "leagues": {
    "4535": {
      "sportId": 8,
      "countryId": 284,
      "name": "World. ATP. Tampere. Singles"
    }
  },
  "sports": {
    "8": {
      "name": "Tennis"
    }
  },
  "countries": {
    "284": {
      "name": "ATP"
    }
  },
  "bets": {
    "NjUyOTMxNTA1fDIsMC4wLDYsMSwwLDA": {
      "bookmakerEventId": 652931505,
      "bc": "ML-ML2()",
      "koef": 2.6949153,
      "commission": 2.0,
      "koefLay": 1.59,
      "isLay": true,
      "marketDepth": 3.77,
      "diff": 1,
      "directLink": "set-2-winner|26302413|80537040|sell|0|0",
      "updatedAt": 1658240798
    },
    "NjUyOTM1MDE1fDEsMC4wLDYsMCwwLDA": {
      "bookmakerEventId": 652935015,
      "bc": "ML-ML1()",
      "koef": 1.763,
      "commission": 0.0,
      "koefLay": 0.0,
      "isLay": false,
      "marketDepth": 0.0,
      "diff": 2,
      "directLink": "1555947309/1757929096||M|0/0/1/0/1.763?line=",
      "updatedAt": 1658240798
    }
  },
  "bookmakerEvents": {
    "652931505": {
      "eventId": 42676551,
      "bookmakerId": 50,
      "bookmakerLeagueId": 114722175,
      "home": "Luigi Sorrentino",
      "away": "Otto Virtanen",
      "swap": false,
      "startedAt": 1658237400000,
      "score": "1:0 (6:4 1:0)",
      "directLink": "42818710"
    },
    "652935015": {
      "eventId": 42676551,
      "bookmakerId": 1,
      "bookmakerLeagueId": 18002441,
      "home": "Luigi Sorrentino To Win",
      "away": "Otto Virtanen To Win",
      "swap": false,
      "startedAt": 1658237400000,
      "score": "0:0",
      "directLink": "1555947309"
    }
  },
  "bookmakers": {
    "1": {
      "name": "Pinnacle"
    },
    "50": {
      "name": "Smarkets"
    }
  },
  "bookmakerLeagues": {
    "114722175": {
      "name": "Challenger. Atp challenger tampere finland men singles. Round of 32.. 13 30"
    },
    "18002441": {
      "name": "ATP Challenger Tampere - R1"
    }
  },
  "periods": {
    "6": {
      "8": "2 set"
    }
  },
  "errors": {}
}
```

## Response types

### Root object

| Field            | Description                                                               | [Type](https://mariadb.com/kb/en/data-types/)                                           | Required|
|------------------|---------------------------------------------------------------------------|-----------------------------------------------------------------------------------------|---------|
| arbs             | Arbs container                                                            | Map from VARCHAR arb hash to [Arb object](#arb-object)                                  |    true|
| bets             | Bets container                                                            | Map from VARCHAR betId to [Bet object](#bet-object)                                     |    true|
| bookmakerEvents  | BookmakerEvents container                                                 | Map from bookmaker event ID (BIGINT) to [BookmakerEvent object](#bookmakerevent-object) |    true|
| bookmakerLeagues | BookmakerLeagues container                                                | Map from bookmaker league ID (INT) to [BookmakerLeague object](#bookmakerleague-object) |    true|
| bookmakers       | Bookmakers container                                                      | Map from bookmaker ID (INT) to [Bookmaker object](#bookmaker-object)                    |    true|
| countries        | Countries container                                                       | Map from country ID (SMALLINT) to [Country object](#country-object)                     |    true|
| errors           | Errors container                                                          | Map from error type (VARCHAR) to error message (TEXT)                                   |    true|
| events           | Events container                                                          | Map from event ID (BIGINT) to [Event object](#event-object)                             |    true|
| leagues          | Leagues container                                                         | Map from league ID (INT) to [League object](#league-object)                             |    true|
| periods          | Periods container: map from period ID to map from sport ID to period name | Map from period ID (SMALLINT) to map from sport ID (SMALLINT) period name (VARCHAR)     |    true|
| sports           | Sports container                                                          | Map from sport ID (SMALLINT) to [Sport object](#sport-object)                           |    true|


### Arb object

| Field     | Description                                                                                                                       | [Type](https://mariadb.com/kb/en/data-types/)                 | Required|
|-----------|-----------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------|---------|
| arbType   | Sport Id and market type (1- match result, 2 - spread, 3 - total, 4 - ind.total, 5 - statistics, 6 - add.market), colon-separated | VARCHAR                                                          |    true|
| betIds    | List of outcome IDs                                                                                                               | Array of VARCHAR betId                                          |    true|
| createdAt | Time of arb creation                                                                                                              | BIGINT (seconds from epoch)                                                          |    true|
| eventId   | Event ID                                                                                                                          | BIGINT                                                           |    true|
| middle    | Middle width                                                                                                                      | DOUBLE                                                           |    true|
| percent   | Arb percentage                                                                                                                    | DOUBLE                                                           |    true|
| periodId  | Period ID                                                                                                                         | SMALLINT                                                         |    true|
| roi       | ROI                                                                                                                               | DOUBLE                                                           |    true|
| type      | Arb type: prematch or live                                                                                                                              | VARCHAR                                                          |    true|
| updatedAt | Time of arb last update                                                                                                           | BIGINT (seconds from epoch)                                                            |    true|

### Bet object

| Field     | Description                                                                          | [Type](https://mariadb.com/kb/en/data-types/) | Required| 
|-----------|--------------------------------------------------------------------------------------|-----------------------------------------------|---------------------------------------------------------------|
|bookmakerEventId| 	Bookmaker event Id                                                                  | 	BIGINT                                       |	true|
|bc| 	Outcome title                                                                       | 	VARCHAR                                      |	true|
|koef| 	Odds                                                                                | 	FLOAT                                        |	true|
|commission| 	Commission in percents                                                              | 	FLOAT                                        |	true|
|koefLay| 	LAY odd (exchanges only)                                                            | 	FLOAT                                        |	true|
|isLay| 	Outcome calculated from LAY odd (exchanges only)                                    | 	BOOLEAN (`true` or `false`)                  |	true|
|marketDepth| 	Amount of best bid/ask position on exchang                                          | 	FLOAT                                        |	true|
|diff| 	Last odds change direction (1 - up, 2 - down)                                       | 	TINYINT                                      |	true|
|directLink| 	Shows the id of the event that can be used to contruct a URL that leads to an event | 	VARCHAR                                      |	true|
|updatedAt| 	Update date/time                                                                    | 	BIGINT (seconds from epoch)                                      |	true|

### BookmakerEvent object

| Field             | Description                                                                                                                                                                                                     | [Type](https://mariadb.com/kb/en/data-types/) | Required| 
|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|-----------------------------------------------|
| eventId           | 	Event ID                                                                                                                                                                                                       | 	BIGINT                                       |	true|
| bookmakerId       | 	Bookmaker ID                                                                                                                                                                                                   | 	SMALLINT                                     |	true|
| bookmakerLeagueId | 	Bookmaker league ID                                                                                                                                                                                            | 	BIGINT                                       |	true|
| home              | 	Home team name                                                                                                                                                                                                 | 	VARCHAR                                      |	true|
| away              | 	Away team name                                                                                                                                                                                                 | 	VARCHAR                                      |	true|
| swap              | 	Set to `true` if [internal event](Get-Internal-Events-(API-v3)) has teams swapped (home team in BookmakerEvemt is away team in Internal Event, and away team in BookmakerEvemt is home team in Internal Event) | 	BOOLEAN                                      |	true|
| startedAt         | 	Match start timestamp                                                                                                                                                                                          | 	BIGINT (milliseconds from epoch)             |	true|
| score             | 	Bookmaker match score (only for Live)                                                                                                                                                                          | 	VARCHAR                                      |	false|
| directLink        | Shows the id of the event that can be used to contruct a URL that leads to this event                                                                                                                           | 	VARCHAR                                      |	false|

### BookmakerLeague object

| Field | Description                                                                                                                                                                                                     | [Type](https://mariadb.com/kb/en/data-types/) | Required| 
|-------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|-----------------------------------------------|
| name  |    Bookmaker league name                                                                                                                                                                                                       |    VARCHAR                                      |    true|

### Bookmaker object

| Field | Description                                                                                                                                                                                                     | [Type](https://mariadb.com/kb/en/data-types/) | Required| 
|-------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|-----------------------------------------------|
| name  |    Bookmaker name                                                                                                                                                                                                       |    VARCHAR                                      |    true|

### Country object

| Field | Description  | [Type](https://mariadb.com/kb/en/data-types/) | Required| 
|-------|--------------|-----------------------------------------------|-----------------------------------------------|
| name  | Country name |    VARCHAR                                      |    true|


### Event object

| Field | Description            | [Type](https://mariadb.com/kb/en/data-types/) | Required| 
|-------------------|------------------------|-----------------------------------------------|-----------------------------------------------|
|leagueId|    League Id             |    INT                                          |    true|
|name|    Match name            |    VARCHAR                                      |    true|
|homeId|    Home team Id          |    INT                                          |    true|
|awayId|    Away team Id          |    INT                                         |    true|
| startedAt         |    Match start timestamp                                                                                                                                                                                          |    BIGINT (milliseconds from epoch)             |    true|

### League object

| Field | Description  | [Type](https://mariadb.com/kb/en/data-types/) | Required | 
|-------------------|--------------|-----------------------------------------------|-----------------------------------------------|
|sportId| 	sport ID    | 	SMALLINT                                     |	true|
|countryId| 	Country ID  | 	SMALLINT                                     |	true|
|name| 	League name | 	VARCHAR                                      |	true|

### Sport object

| Field | Description | [Type](https://mariadb.com/kb/en/data-types/) | Required| 
|-------|-------------|-----------------------------------------------|-----------------------------------------------|
| name  | Sport name  |    VARCHAR                                      |    true|
