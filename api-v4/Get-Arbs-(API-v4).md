# Arbs request

To get a list of arbitrage situations (arbs) that match your search criteria use one of following endpoints:

* Prematch arbs: `https://api-pr.oddsmarket.org/v4/bookmakers/{bookmakerIds}/arbs`
* Live arbs: `https://api-lv.oddsmarket.org/v4/bookmakers/{bookmakerIds}/arbs`

Below is the query part construction template. d
The template is given for GET request, however you can send query either as GET, as well as POST request.
Your HTTP client **must** send the `Accept-Encoding: gzip` header and decompress the response body, see [HTTP compression (gzip)](HTTP-compression-(API-v4)).

`/v4/bookmakers/{bookmakerIds}/arbs?apiKey={apiKey}&requiredBookmakerIds={requiredBookmakerIds}&sportIds={sportIds}&grouped={grouped}&eventId={eventId}&minPercent={minPercent}&maxPercent={maxPercent}&limit={limit}&excludedBetIds={excludedBetIds}&excludedEventIds={excludedEventIds}&excludedBkEventIds={excludedBkEventIds}&excludedArbIds={excludedArbIds}&sortBy={sortBy}&format={format}`

Since arbs search may take longer time in prime-time, request timeout on the client side must be not less than 15
seconds.

## Request parameters

| Parameter               | Description                                                                                                                       | [Type](https://mariadb.com/kb/en/data-types/) | Required |
|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|----------|
| apiKey                  | Your secret oddsmarket API key                                                                                                    | VARCHAR                                       | true     |
| bookmakerIds            | A list of comma-separated bookmaker ids that may be used for forming arbs                                                         | VARCHAR                                       | true     |
| requiredBookmakerIds    | A list of comma-separated bookmaker ids to filter arbs so that at least one of requiredBookmakerIds must be participant of an arb | VARCHAR                                       | false    |
| sportIds                | A list of comma-separated sport IDs                                                                                               | VARCHAR                                       | false    |
| grouped                 | Group arbs by event. If `true`, only single arb with highest percent that matches other filters is selected per event.            | BOOLEAN (`true` or `false`)                   | false    |
| onlyTwoWayArbs          | Show only two way arbs. If `true`, only two way arbs will be shown.                                                               | BOOLEAN (`true` or `false`)                   | false    |
| eventId                 | Return arbs only for specified event                                                                                              | BIGINT                                        | false    |
| minPercent              | Minimum arb percentage                                                                                                            | FLOAT                                         | false    |
| maxPercent              | Maximum arb percentage                                                                                                            | FLOAT                                         | false    |
| minAge                  | Minimum arb age, in seconds                                                                                                       | LONG                                          | false    |
| maxAge                  | Maximum arb age, in seconds                                                                                                       | LONG                                          | false    |
| minMiddle               | Minimum middle                                                                                                                    | FLOAT                                         | false    |
| maxMiddle               | Maximum middle                                                                                                                    | FLOAT                                         | false    |
| minOutcomeKoef          | Minimum outcome koef value                                                                                                        | FLOAT                                         | false    |
| maxOutcomeKoef          | Maximum outcome koef value                                                                                                        | FLOAT                                         | false    |
| minEventStartOffsetTime | Minimum time before event start in milliseconds                                                                                   | BIGINT                                        | false    |
| manEventStartOffsetTime | Maximum time before event start in milliseconds                                                                                   | BIGINT                                        | false    |
| limit                   | Maximum number of arbs returned. The minimum value is 1, maximum is 100, default value is 20.                                     | INT                                           | false    |
| excludedBetIds          | A list of comma-separated outcome IDs that must be excluded from the search                                                       | TEXT                                          | false    |
| excludedBkEventIds      | A list of comma-separated event IDs that must be excluded from the search                                                         | TEXT                                          | false    |
| excludedArbIds          | A list of comma-separated arb hashes that must be excluded from the search                                                        | TEXT                                          | false    |
| sortBy                  | Arbs sorting. See possible options in the table below.                                                                            | VARCHAR                                       | false    |
| format                  | XML or JSON format. Default is JSON.                                                                                              | VARCHAR                                       | false    |

### Arbs sorting options

Possible options for arbs sorting

| 'sortBy' parameter value | Applicable to  | Explanation                                                                                |
|--------------------------|----------------|--------------------------------------------------------------------------------------------|
| `percent` (default)      | Live, Prematch | Sorting by arb profitability. Arbs are sorted from highest percentage to lowest            |
| `arbAge`                 | Live, Prematch | Sorting by arb age. More recent arbs will appear on top.                                   | 
| `arbAgeDesc`             | Live, Prematch | Sorting by arb age. More recent arbs will appear on bottom.                                | 
| `beginningTime`          | Live, Prematch | Sorting be event start time. Arbs on events which started earlier will be returned on top. | 
| `middleValue`            | Live, Prematch | Sorting by number of points in middle arbs                                                 |
| `roi`                    | Prematch       | Sorting by «investment profitability for period»                                           |

## URL example

`https://api-pr.oddsmarket.org/v4/bookmakers/1,2,3,4,5/arbs?apiKey={your_API_key_here}&requiredBookmakerIds=1,2&sportIds=6,7&grouped=true&onlyTwoWayArbs=false&minPercent=1.1&maxPercent=5.5&minAge=1000&maxAge=5000&limit=20&sortBy=percent`

## Response

### Json response example

```json
{
  "arbs": {
    "7d612d6f330145350bbca6334e2c283c": {
      "eventId": 43093192,
      "percent": 0.856,
      "middle": 0.0,
      "createdAt": 1659953022000,
      "updatedAt": 1659953052000,
      "roi": 0,
      "arbType": "8:1",
      "type": "live",
      "betIds": [
        "NjYyNjgyNDk5fDEsMC4wLDMsMCwwLDA",
        "NjYyNjg4OTk3fDIsMC4wLDMsMCwwLDA"
      ],
      "periodIdentifier": -1,
      "formulaId": 1
    },
    "df86353806c8616f6098a4afbd531886": {
      "eventId": 43093192,
      "percent": 0.831,
      "middle": 0.0,
      "createdAt": 1659953022000,
      "updatedAt": 1659953052000,
      "roi": 0,
      "arbType": "8:1",
      "type": "live",
      "betIds": [
        "NjYyNjgyNDk5fDEsMC4wLDMsMCwwLDA",
        "NjYyNjg4OTk3fDIsMC4wLDMsMSwwLDA"
      ],
      "periodIdentifier": -1,
      "formulaId": 1
    }
  },
  "events": {
    "43093192": {
      "leagueId": 4528,
      "name": "Copil, Marius - Vacherot, Valentin",
      "homeId": 12279,
      "awayId": 446889,
      "startDatetime": 1659949800000,
      "status": 10
    }
  },
  "leagues": {
    "4528": {
      "sportId": 8,
      "countryId": 284,
      "name": "World. ATP. San Marino. Singles"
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
    "NjYyNjgyNDk5fDEsMC4wLDMsMCwwLDA": {
      "bookmakerEventId": 662682499,
      "bc": "ML-ML1()",
      "marketAndBetTypeId": 1,
      "marketAndBetTypeParam": 0.0,
      "periodIdentifier": -1,
      "periodName": "match",
      "odds": 1.99,
      "commission": 0.0,
      "oddsLay": 0.0,
      "isLay": false,
      "marketDepth": 0.0,
      "diff": 2,
      "directLink": "4556226|h|1_0_1_1_0.0",
      "updatedAt": 1659953055040
    },
    "NjYyNjg4OTk3fDIsMC4wLDMsMSwwLDA": {
      "bookmakerEventId": 662688997,
      "bc": "ML-ML2()",
      "marketAndBetTypeId": 2,
      "marketAndBetTypeParam": 0.0,
      "periodIdentifier": -1,
      "periodName": "match",
      "odds": 2.0989013,
      "commission": 5.0,
      "oddsLay": 1.91,
      "isLay": true,
      "marketDepth": 21.66,
      "diff": 1,
      "directLink": "201837427|4195870|0.0|15405.75|1.91",
      "updatedAt": 1659953052152
    },
    "NjYyNjg4OTk3fDIsMC4wLDMsMCwwLDA": {
      "bookmakerEventId": 662688997,
      "bc": "ML-ML2()",
      "marketAndBetTypeId": 2,
      "marketAndBetTypeParam": 0.0,
      "periodIdentifier": -1,
      "periodName": "match",
      "odds": 2.1,
      "commission": 5.0,
      "oddsLay": 0.0,
      "isLay": false,
      "marketDepth": 19.7,
      "diff": 1,
      "directLink": "201837427|9631219|0.0|15405.75|2.1",
      "updatedAt": 1659953052152
    }
  },
  "bookmakerEvents": {
    "662688997": {
      "eventId": 43093192,
      "rawId": 123456789101112131415,
      "bookmakerId": 11,
      "bookmakerLeagueId": 114961936,
      "home": "Copil",
      "away": "Vacherot",
      "swap": false,
      "startDatetime": 1659949800000,
      "score": "0:0 (2:1)",
      "directLink": "31646172",
      "status": 10
    },
    "662682499": {
      "eventId": 43093192,
      "rawId": 123456789101112131415,
      "bookmakerId": 3,
      "bookmakerLeagueId": 17390027,
      "home": "Marius Copil",
      "away": "Valentin Vacherot",
      "swap": false,
      "startDatetime": 1659949200000,
      "score": "0:0",
      "directLink": "atp-challenger---san-marino-open-(set-handicap)/4556226",
      "status": 10
    }
  },
  "bookmakers": {
    "3": {
      "name": "Sbobet"
    },
    "11": {
      "name": "Betfair"
    }
  },
  "bookmakerLeagues": {
    "17390027": {
      "name": "ATP Challenger - San Marino Open"
    },
    "114961936": {
      "name": "SMR. San Marino Challenger 2022"
    }
  },
  "periods": {
    "-1": {
      "8": "match"
    }
  },
  "errors": {}
}
```

## Response types

### Root object

| Field            | Description                                                               | [Type](https://mariadb.com/kb/en/data-types/)                                           |
|------------------|---------------------------------------------------------------------------|-----------------------------------------------------------------------------------------|
| arbs             | Arbs container                                                            | Map from VARCHAR arb hash to [Arb object](#arb-object)                                  |
| bets             | Bets container                                                            | Map from VARCHAR betId to [Bet object](#bet-object)                                     |
| bookmakerEvents  | BookmakerEvents container                                                 | Map from bookmaker event ID (BIGINT) to [BookmakerEvent object](#bookmakerevent-object) |
| bookmakerLeagues | BookmakerLeagues container                                                | Map from bookmaker league ID (INT) to [BookmakerLeague object](#bookmakerleague-object) |
| bookmakers       | Bookmakers container                                                      | Map from bookmaker ID (INT) to [Bookmaker object](#bookmaker-object)                    |
| countries        | Countries container                                                       | Map from country ID (SMALLINT) to [Country object](#country-object)                     |
| errors           | Errors container                                                          | Map from error type (VARCHAR) to error message (TEXT)                                   |
| events           | [Internal events](Get-Internal-Events-(API-v4)) container                 | Map from event ID (BIGINT) to [Event object](#event-object)                             |
| leagues          | Leagues container                                                         | Map from league ID (INT) to [League object](#league-object)                             |
| periods          | Periods container: map from periodIdentifier to map from sport ID to period name | Map from periodIdentifier (SMALLINT) to map from sport ID (SMALLINT) period name (VARCHAR) |
| sports           | Sports container                                                          | Map from sport ID (SMALLINT) to [Sport object](#sport-object)                           |

### Arb object

| Field            | Description                                                                                                                                           | [Type](https://mariadb.com/kb/en/data-types/) |
|------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|
| arbType          | Sport Id and market type (1- match result, 2 - spread, 3 - total, 4 - ind.total, 5 - statistics, 6 - add.market), colon-separated                     | VARCHAR                                       |
| betIds           | List of outcome IDs                                                                                                                                   | Array of VARCHAR betId                        |
| createdAt        | Time of arb creation                                                                                                                                  | BIGINT (milliseconds from epoch)              |
| eventId          | [Internal event](Get-Internal-Events-(API-v4)) ID                                                                                                     | BIGINT                                        |
| middle           | Middle width                                                                                                                                          | DOUBLE                                        |
| percent          | Arb percentage                                                                                                                                        | DOUBLE                                        |
| periodIdentifier | Identifies a period. One can [use periodIdentifier and sportId to generate own period names or do period name translation](Get-Period-Name-(API-v4)). | SMALLINT                                      |
| roi              | ROI                                                                                                                                                   | DOUBLE                                        |
| type             | Arb type: prematch or live                                                                                                                            | VARCHAR                                       |
| updatedAt        | Time of arb last update                                                                                                                               | BIGINT (milliseconds from epoch)              |

### Bet object

| Field                 | Description                                                                                                                                                  | [Type](https://mariadb.com/kb/en/data-types/) | 
|-----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|
| bookmakerEventId      | 	Bookmaker event Id                                                                                                                                          | 	BIGINT                                       |
| bc                    | 	Outcome title (being deprecated)                                                                                                                            | 	VARCHAR                                      |
| marketAndBetTypeId    | [Outcome type](MarketAndBetType-dictionary-(API-v4)) ID in our system                                                                                        | SMALLINT                                      |
| marketAndBetTypeParam | Parameter value for some outcome types (such as handicaps, totals, etc)                                                                                      | FLOAT                                         |
| periodIdentifier      | Identifies a period. One can [use periodIdentifier and sportId to generate own period names or do period name translation](Get-Period-Name-(API-v4)).        | SMALLINT                                      |
| periodName            | Returns the period name how it is defined in our system.                                                                                                     | VARCHAR                                       |
| playerId1             | Id of the first player/team in our system                                                                                                                    | INT                                           |
| playerName1           | Name of the first player/team in our system                                                                                                                  | VARCHAR                                       |
| playerId2             | Id of the second player/team in our system                                                                                                                   | INT                                           |
| playerName2           | Name of the second player/team in our system                                                                                                                 | VARCHAR                                       |
| odds                  | 	Odds (price)                                                                                                                                                | 	FLOAT                                        |
| commission            | 	Commission in percents                                                                                                                                      | 	FLOAT                                        |
| oddsLay               | 	LAY odds (exchanges only) [more details on LAY odds](Odds-feed-WS-API-(API-v4)#oddslay-field-details)                            | 	FLOAT                                        |
| isLay                 | 	Outcome is calculated from LAY odds (exchanges only) [more details on LAY odds](Odds-feed-WS-API-(API-v4)#oddslay-field-details) | 	BOOLEAN (`true` or `false`)                  |
| marketDepth           | 	Amount of best bid/ask position on exchang                                                                                                                  | 	FLOAT                                        |
| diff                  | 	Last odds change direction (1 - up, 2 - down)                                                                                                               | 	TINYINT                                      |
| directLink            | 	Shows the id of the event that can be used to construct a URL that leads to an event. See [DirectLink](DirectLink) for details on formats and parsing.                                                                        | 	VARCHAR                                      |
| updatedAt             | 	Update date/time                                                                                                                                            | 	BIGINT (seconds from epoch)                  |

### BookmakerEvent object

| Field             | Description                                                                                                                                                                                                     | [Type](https://mariadb.com/kb/en/data-types/) | 
|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|
| eventId           | 	Event ID                                                                                                                                                                                                       | 	BIGINT                                       |
| rawId             | 	ID of an event in the bookmaker's system                                                                                                                                                                       | 	VARCHAR                                      |
| bookmakerId       | 	Bookmaker ID                                                                                                                                                                                                   | 	SMALLINT                                     |
| bookmakerLeagueId | 	Bookmaker league ID                                                                                                                                                                                            | 	BIGINT                                       |
| home              | 	Home team name                                                                                                                                                                                                 | 	VARCHAR                                      |
| away              | 	Away team name                                                                                                                                                                                                 | 	VARCHAR                                      |
| swap              | 	Set to `true` if [internal event](Get-Internal-Events-(API-v4)) has teams swapped (home team in BookmakerEvemt is away team in Internal Event, and away team in BookmakerEvemt is home team in Internal Event) | 	BOOLEAN                                      |
| startDatetime     | 	Match start timestamp                                                                                                                                                                                          | 	BIGINT (milliseconds from epoch)             |
| score             | 	Bookmaker match score (only for Live)                                                                                                                                                                          | 	VARCHAR                                      |
| directLink        | Shows the id of the event that can be used to construct a URL that leads to this event. See [DirectLink](DirectLink) for details on formats and parsing.                                                                                                                          | 	VARCHAR                                      |
| status            | Bookmaker [match status](Match-Statuses-(API-v4)) (live only)                                                                                                                                                   | SMALLINT                                      |

### BookmakerLeague object

| Field | Description           | [Type](https://mariadb.com/kb/en/data-types/) | 
|-------|-----------------------|-----------------------------------------------|
| name  | Bookmaker league name | VARCHAR                                       |

### Bookmaker object

| Field | Description    | [Type](https://mariadb.com/kb/en/data-types/) | 
|-------|----------------|-----------------------------------------------|
| name  | Bookmaker name | VARCHAR                                       |

### Country object

| Field | Description  | [Type](https://mariadb.com/kb/en/data-types/) | 
|-------|--------------|-----------------------------------------------|
| name  | Country name | VARCHAR                                       |

### Event object

| Field         | Description                                         | [Type](https://mariadb.com/kb/en/data-types/) | 
|---------------|-----------------------------------------------------|-----------------------------------------------|
| leagueId      | League Id                                           | INT                                           |
| name          | Match name                                          | VARCHAR                                       |
| homeId        | Home team Id                                        | INT                                           |
| awayId        | Away team Id                                        | INT                                           |
| startDatetime | Match start timestamp                               | BIGINT (milliseconds from epoch)              |
| status        | [Match status](Match-Statuses-(API-v4)) (live only) | SMALLINT                                      |

### League object

| Field     | Description  | [Type](https://mariadb.com/kb/en/data-types/) | 
|-----------|--------------|-----------------------------------------------|
| sportId   | 	sport ID    | 	SMALLINT                                     |
| countryId | 	Country ID  | 	SMALLINT                                     |
| name      | 	League name | 	VARCHAR                                      |

### Sport object

| Field | Description | [Type](https://mariadb.com/kb/en/data-types/) | 
|-------|-------------|-----------------------------------------------|
| name  | Sport name  | VARCHAR                                       |

# Get Bet By ID

```http request
GET /v4/bookmakers/arbs/bets/{betId}?apiKey={apiKey}
```

## Request parameters

| Parameter | Description                                    | [Type](https://mariadb.com/kb/en/data-types/) | Required |
|-----------|------------------------------------------------|-----------------------------------------------|----------|
| apiKey    | Your secret oddsmarket API key                 | VARCHAR                                       | true     |
| betId     | Outcome ID from arbs response (bets container) | VARCHAR                                       | true     |

## Response

### Json response example

```json
{
  "bookmakerEventId": 662688997,
  "bc": "ML-ML2()",
  "marketAndBetTypeId": 2,
  "marketAndBetTypeParam": 0.0,
  "periodIdentifier": -1,
  "periodName": "match",
  "odds": 2.0989013,
  "commission": 5.0,
  "oddsLay": 1.91,
  "isLay": true,
  "marketDepth": 21.66,
  "diff": 1,
  "directLink": "201837427|4195870|0.0|15405.75|1.91",
  "updatedAt": 1659953052152
}
```

See [Bet object](#bet-object) for details.

# Getting Odds By Bet ID

There is a possibility to fetch odds of other bookmakers arbing with a particular outcome. Please refer to the [Getting Odds By Bet ID](https://github.com/AspiraLimited/oddsmarket_client/wiki/Getting-Odds-By-Bet-ID-(API-v4)) for more details.
