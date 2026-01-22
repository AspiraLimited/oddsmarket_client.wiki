# Arbs request

To get a list of arbitrage situations (arbs) that match your search criteria use one of following endpoints:

* Prematch arbs: `https://api-pr.oddsmarket.org/v3/bookmakers/{bookmakerIds}/arbs`
* Live arbs: `https://api-lv.oddsmarket.org/v3/bookmakers/{bookmakerIds}/arbs`

Below is the query part construction template.
The template is given for GET request, however you can send query either as GET, as well as POST request.
It is also possible to include `Accept-Encoding: gzip` header in request to receive compressed response.

`/v3/bookmakers/{bookmakerIds}/arbs?apiKey={apiKey}&requiredBookmakerIds={requiredBookmakerIds}&sportIds={sportIds}&grouped={grouped}&eventId={eventId}&minPercent={minPercent}&maxPercent={maxPercent}&limit={limit}&excludedBetIds={excludedBetIds}&excludedEventIds={excludedEventIds}&excludedBkEventIds={excludedBkEventIds}&excludedArbIds={excludedArbIds}&sortBy={sortBy}&format={format}`

## Request parameters

| Parameter            | 	Description                                                                                                                       | 	 [Type](https://mariadb.com/kb/en/data-types/) | 	Required |
|----------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------|-----------|
| apiKey               | 	Your secret oddsmarket API key                                                                                                    | 	VARCHAR                                        | 	true     |
| bookmakerIds         | 	A list of comma-separated bookmaker ids that may be used for forming arbs                                                         | 	VARCHAR                                        | 	true     |
| requiredBookmakerIds | 	A list of comma-separated bookmaker ids to filter arbs so that at least one of requiredBookmakerIds must be participant of an arb | 	VARCHAR                                        | 	false    |
| sportIds             | 	A list of comma-separated sport IDs                                                                                               | 	VARCHAR                                        | 	false    |
| grouped              | 	Group arbs by event. If `true`, only single arb with highest parcent that matches other filters is selected per event.            | 	BOOLEAN (`true` or `false`)                    | 	false    |
| eventId              | 	Return arbs only for specified event                                                                                              | 	BIGINT                                         | 	false    |
| minPercent           | 	Minimum arb percentage                                                                                                            | 	FLOAT                                          | 	false    |
| maxPercent           | 	Maximum arb percentage                                                                                                            | 	FLOAT                                          | 	false    |
| limit                | 	Maximum number of arbs returned. The minimum value is 1, maximum is 100, default value is 20.                                     | 	INT                                            | 	false    |
| excludedBetIds       | 	A list of comma-separated outcome IDs that must be excluded from the search                                                       | 	TEXT                                           | 	false    |
| excludedBkEventIds   | 	A list of comma-separated event IDs that must be excluded from the search                                                         | 	TEXT                                           | 	false    |
| excludedArbIds       | 	A list of comma-separated arb hashes that must be excluded from the search                                                        | 	TEXT                                           | 	false    |
| sortBy               | 	Arbs sorting. See possible options in the table below.                                                                            | 	VARCHAR                                        | 	false    |
| format               | 	XML or JSON format. Default is JSON.                                                                                              | 	VARCHAR                                        | 	false    |

### Arbs sorting options

Possible options for arbs sorting

| 'sortBy' parameter value | Applicable to  | Explanation                                                                                |
|--------------------------|----------------|--------------------------------------------------------------------------------------------|
| `percent` (default)      | Live, Prematch | Sorting by arb profitability. Arbs are sorted from highest percentage to lowest            |
| `arbAge`                 | Live, Prematch | Sorting by arb age. More recent arbs will appear on top.                                   | 
| `beginningTime`          | Live, Prematch | Sorting be event start time. Arbs on events which started earlier will be returned on top. | 
| `middleValue`            | Live, Prematch | Sorting by number of points in middle arbs                                                 |
| `roi`                    | Prematch       | Sorting by «investment profitability for period»                                           |

## URL example

`https://api-pr.oddsmarket.org/v3/bookmakers/1,2,3,4,5/arbs?apiKey={your_API_key_here}&requiredBookmakerIds=1,2&sportIds=6,7&grouped=true&minPercent=1.1&maxPercent=5.5&limit=20&sortBy=percent`

# Response

## Json response example

```json
{
  "arbs": {
    "a92e822496d8ac2ca8664538067d6df1": {
      "eventId": 410983152,
      "percent": 3.824,
      "middle": 0.0,
      "createdAt": 1768945006,
      "updatedAt": 1768945006,
      "roi": 9,
      "arbType": "7:2",
      "type": "prematch",
      "betIds": [
        "MTkwNjExNjk3NnwxNywxLjI1LDAsMCwwLDA",
        "MTg4NTEwMDMzM3wxOCwtMS4yNSwwLDAsMCww"
      ],
      "periodId": 4,
      "periodIdentifier": 0,
      "formulaId": 1
    }
  },
  "events": {
    "410983152": {
      "leagueId": 14887,
      "name": "Saudi Arabia - Uruguay",
      "homeId": 11797,
      "awayId": 2232,
      "startedAt": 1781560800000,
      "status": 0
    }
  },
  "leagues": {
    "14887": {
      "sportId": 7,
      "countryId": 1,
      "name": "World. World Cup"
    }
  },
  "sports": {
    "7": {
      "name": "Soccer"
    }
  },
  "countries": {
    "1": {
      "name": "World"
    }
  },
  "bets": {
    "MTkwNjExNjk3NnwxNywxLjI1LDAsMCwwLDA": {
      "bookmakerEventId": 1906116976,
      "bc": "F-F1(1.25)",
      "koef": 1.86,
      "commission": 0.0,
      "koefLay": 0.0,
      "isLay": false,
      "marketDepth": 0.0,
      "diff": 0,
      "directLink": "9878586079",
      "updatedAt": 1769089202
    },
    "MTg4NTEwMDMzM3wxOCwtMS4yNSwwLDAsMCww": {
      "bookmakerEventId": 1885100333,
      "bc": "F-F2(-1.25)",
      "koef": 2.35,
      "commission": 0.0,
      "koefLay": 0.0,
      "isLay": false,
      "marketDepth": 1000.0,
      "diff": 0,
      "directLink": "eventId=1620858181&periodId=0&ps3838ParentEventId=1620858181&alsParentEventId=1620858181&outcomeIndex=1&handicap=-1.25&totalType=&lineId=3414276951&marketTypeId=2&homeTeamType=Team1&source=als&alsEventId=1620858181&marketType=Spread&sportId=29&altLineId=54075651414&leagueId=2686&odds=2.35&outcomeTypeId=1&ps3838EventId=1620858181&parentEventId=1620858181&teamType=Away&specialOutcomeId=",
      "updatedAt": 1769089630
    }
  },
  "bookmakerEvents": {
    "1906116976": {
      "eventId": 410983152,
      "bookmakerId": 5,
      "bookmakerLeagueId": 126630732,
      "home": "Saudi Arabia",
      "away": "Uruguay",
      "swap": false,
      "startedAt": 1781560800000,
      "directLink": "10218137/Saudi-Arabia-vs-Uruguay",
      "rawId": "10218137",
      "status": 0
    },
    "1885100333": {
      "eventId": 410983152,
      "bookmakerId": 1,
      "bookmakerLeagueId": 117158710,
      "home": "Saudi Arabia",
      "away": "Uruguay",
      "swap": false,
      "startedAt": 1781560800000,
      "directLink": "1620858181",
      "rawId": "1620858181",
      "status": 0
    }
  },
  "bookmakers": {
    "1": {
      "name": "Pinnacle"
    },
    "5": {
      "name": "188bet"
    }
  },
  "bookmakerLeagues": {
    "126630732": {
      "name": "World Cup 2026 (In Canada, Mexico & USA)"
    },
    "117158710": {
      "name": "FIFA - World Cup"
    }
  },
  "periods": {
    "4": {
      "6": "Regular time",
      "7": "Regular time"
    },
    "5": {
      "6": "1st Period",
      "7": "1st Half"
    }
  },
  "periodNames": {
    "0": {
      "7": "Regular time"
    },
    "1": {
      "7": "1st Half"
    }
  },
  "errors": {}
}
```

## Response types

### Root object

| Field            | Description                                                               | [Type](https://mariadb.com/kb/en/data-types/)                                           | Required |
|------------------|---------------------------------------------------------------------------|-----------------------------------------------------------------------------------------|----------|
| arbs             | Arbs container                                                            | Map from VARCHAR arb hash to [Arb object](#arb-object)                                  | true     |
| bets             | Bets container                                                            | Map from VARCHAR betId to [Bet object](#bet-object)                                     | true     |
| bookmakerEvents  | BookmakerEvents container                                                 | Map from bookmaker event ID (BIGINT) to [BookmakerEvent object](#bookmakerevent-object) | true     |
| bookmakerLeagues | BookmakerLeagues container                                                | Map from bookmaker league ID (INT) to [BookmakerLeague object](#bookmakerleague-object) | true     |
| bookmakers       | Bookmakers container                                                      | Map from bookmaker ID (INT) to [Bookmaker object](#bookmaker-object)                    | true     |
| countries        | Countries container                                                       | Map from country ID (SMALLINT) to [Country object](#country-object)                     | true     |
| errors           | Errors container                                                          | Map from error type (VARCHAR) to error message (TEXT)                                   | true     |
| events           | Events container                                                          | Map from event ID (BIGINT) to [Event object](#event-object)                             | true     |
| leagues          | Leagues container                                                         | Map from league ID (INT) to [League object](#league-object)                             | true     |
| periods          | Periods container: map from period ID to map from sport ID to period name **(DEPRECATED)** | Map from period ID (SMALLINT) to map from sport ID (SMALLINT) period name (VARCHAR)     | true     |
| periodNames          | Periods container: map from periodIdentifier to map from sport ID to period name | Map from periodIdentifier (SMALLINT) to map from sport ID (SMALLINT) period name (VARCHAR)     | true     |
| sports           | Sports container                                                          | Map from sport ID (SMALLINT) to [Sport object](#sport-object)                           | true     |

### Arb object

| Field            | Description                                                                                                                       | [Type](https://mariadb.com/kb/en/data-types/) | Required |
|------------------|-----------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|----------|
| arbType          | Sport Id and market type (1- match result, 2 - spread, 3 - total, 4 - ind.total, 5 - statistics, 6 - add.market), colon-separated | VARCHAR                                       | true     |
| betIds           | List of outcome IDs                                                                                                               | Array of VARCHAR betId                        | true     |
| createdAt        | Time of arb creation                                                                                                              | BIGINT (seconds from epoch)                   | true     |
| eventId          | Event ID                                                                                                                          | BIGINT                                        | true     |
| middle           | Middle width                                                                                                                      | DOUBLE                                        | true     |
| percent          | Arb percentage                                                                                                                    | DOUBLE                                        | true     |
| periodId         | Period ID (**DEPRECATED**)                                                                                                        | SMALLINT                                      | true     |
| periodIdentifier | [Period identifier](Get-Period-Name-(API-v3))                                                                                     | SMALLINT                                      | true     |
| roi              | ROI                                                                                                                               | DOUBLE                                        | true     |
| type             | Arb type: prematch or live                                                                                                        | VARCHAR                                       | true     |
| updatedAt        | Time of arb last update                                                                                                           | BIGINT (seconds from epoch)                   | true     |

### Bet object

| Field            | Description                                                                          | [Type](https://mariadb.com/kb/en/data-types/) | Required | 
|------------------|--------------------------------------------------------------------------------------|-----------------------------------------------|----------|
| bookmakerEventId | 	Bookmaker event Id                                                                  | 	BIGINT                                       | 	true    |
| bc               | 	Outcome title                                                                       | 	VARCHAR                                      | 	true    |
| koef             | 	Odds                                                                                | 	FLOAT                                        | 	true    |
| commission       | 	Commission in percents                                                              | 	FLOAT                                        | 	true    |
| koefLay          | 	LAY odd (exchanges only)                                                            | 	FLOAT                                        | 	true    |
| isLay            | 	Outcome calculated from LAY odd (exchanges only)                                    | 	BOOLEAN (`true` or `false`)                  | 	true    |
| marketDepth      | 	Amount of best bid/ask position on exchang                                          | 	FLOAT                                        | 	true    |
| diff             | 	Last odds change direction (1 - up, 2 - down)                                       | 	TINYINT                                      | 	true    |
| directLink       | 	Shows the id of the event that can be used to contruct a URL that leads to an event. See [DirectLink](DirectLink) for details on formats and parsing. | 	VARCHAR                                      | 	true    |
| updatedAt        | 	Update date/time                                                                    | 	BIGINT (seconds from epoch)                  | 	true    |

### BookmakerEvent object

| Field             | Description                                                                                                                                                                                                     | [Type](https://mariadb.com/kb/en/data-types/) | Required | 
|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|----------|
| eventId           | 	Event ID                                                                                                                                                                                                       | 	BIGINT                                       | 	true    |
| bookmakerId       | 	Bookmaker ID                                                                                                                                                                                                   | 	SMALLINT                                     | 	true    |
| bookmakerLeagueId | 	Bookmaker league ID                                                                                                                                                                                            | 	BIGINT                                       | 	true    |
| home              | 	Home team name                                                                                                                                                                                                 | 	VARCHAR                                      | 	true    |
| away              | 	Away team name                                                                                                                                                                                                 | 	VARCHAR                                      | 	true    |
| swap              | 	Set to `true` if [internal event](Get-Internal-Events-(API-v3)) has teams swapped (home team in BookmakerEvemt is away team in Internal Event, and away team in BookmakerEvemt is home team in Internal Event) | 	BOOLEAN                                      | 	true    |
| startedAt         | 	Match start timestamp                                                                                                                                                                                          | 	BIGINT (milliseconds from epoch)             | 	true    |
| score             | 	Bookmaker match score (only for Live)                                                                                                                                                                          | 	VARCHAR                                      | 	false   |
| directLink        | Shows the id of the event that can be used to contruct a URL that leads to this event. See [DirectLink](DirectLink) for details on formats and parsing.                                                                                                                           | 	VARCHAR                                      | 	false   |

### BookmakerLeague object

| Field | Description           | [Type](https://mariadb.com/kb/en/data-types/) | Required | 
|-------|-----------------------|-----------------------------------------------|----------|
| name  | Bookmaker league name | VARCHAR                                       | true     |

### Bookmaker object

| Field | Description    | [Type](https://mariadb.com/kb/en/data-types/) | Required | 
|-------|----------------|-----------------------------------------------|----------|
| name  | Bookmaker name | VARCHAR                                       | true     |

### Country object

| Field | Description  | [Type](https://mariadb.com/kb/en/data-types/) | Required | 
|-------|--------------|-----------------------------------------------|----------|
| name  | Country name | VARCHAR                                       | true     |

### Event object

| Field     | Description           | [Type](https://mariadb.com/kb/en/data-types/) | Required | 
|-----------|-----------------------|-----------------------------------------------|----------|
| leagueId  | League Id             | INT                                           | true     |
| name      | Match name            | VARCHAR                                       | true     |
| homeId    | Home team Id          | INT                                           | true     |
| awayId    | Away team Id          | INT                                           | true     |
| startedAt | Match start timestamp | BIGINT (milliseconds from epoch)              | true     |

### League object

| Field     | Description  | [Type](https://mariadb.com/kb/en/data-types/) | Required | 
|-----------|--------------|-----------------------------------------------|----------|
| sportId   | 	sport ID    | 	SMALLINT                                     | 	true    |
| countryId | 	Country ID  | 	SMALLINT                                     | 	true    |
| name      | 	League name | 	VARCHAR                                      | 	true    |

### Sport object

| Field | Description | [Type](https://mariadb.com/kb/en/data-types/) | Required | 
|-------|-------------|-----------------------------------------------|----------|
| name  | Sport name  | VARCHAR                                       | true     |
