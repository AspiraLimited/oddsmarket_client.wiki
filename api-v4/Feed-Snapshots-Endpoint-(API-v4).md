## The Purpose

This API was created to provide a way to retrieve a point‑in‑time snapshot of a bookmaker event (BkEvent) together with
current odds from the server’s in‑memory model (based on which ws-odds and trading-feed data are built).
This lets you verify what the platform currently “believes” to be true against your own store or the provider’s source
of truth.

**Note: This endpoint is not a replacement for the ws-odds and trading-feed endpoints. It is only for verifying that
your internal state of events is correct**

## Get-Event-Snapshot

### URL examples

* https://api-pr.oddsmarket.org/v4/snapshots/event?apiKey={{YOUR_API_KEY}}&...
* https://api-lv.oddsmarket.org/v4/snapshots/event?apiKey={{YOUR_API_KEY}}&...

The endpoint allows getting a snapshot of a bookmaker event with active odds.

Responses are gzip-compressed: send the `Accept-Encoding: gzip` header and decompress the response body, see [HTTP compression (gzip)](HTTP-compression-(API-v4)).

### Parameters

The endpoint accepts two combinations of parameters to identify the bookmaker event:
either you provide the bookmakerEventID or the eventID and the bookmakerID.

Params list for both combinations:

**Resolving by bookmakerEventID**

| Parameter        | Description        | [Type](https://mariadb.com/kb/en/data-types/) | Required |
|------------------|--------------------|-----------------------------------------------|----------|
| bookmakerEventId | Bookmaker event ID | BIGINT                                        | YES      |

```http request
GET /v4/snapshots/event?apiKey={{YOUR_API_KEY}}&bookmakerEventId=123456789
```

**Resolving by eventId and bookmakerId**

| Parameter        | Description                          | [Type](https://mariadb.com/kb/en/data-types/) | Required |
|------------------|--------------------------------------|-----------------------------------------------|----------|
| eventId          | Event ID (id of event in our system) | BIGINT                                        | YES      |
| bookmakerId      | Bookmaker ID                         | SMALLINT                                      | YES      |


```http request
GET /v4/snapshots/event?apiKey={{YOUR_API_KEY}}&eventId=123456789&bookmakerId=1
```

## Response

```json lines
[
  {
    "id": 1816722565,
    "bookmakerId": 303,
    "eventId": 410371307,
    "name": "Hamburger SV - 1. FC Heidenheim",
    "swapTeams": false,
    "plannedStartDateTime": 1758375000000,
    "sportId": 7,
    "rawId": "U-2357455",
    "directLink": "U-2357455",
    "updatedAt": 1757668104317,
    "homeId": 239553993793,
    "awayId": 239553990775,
    "eventType": 1,
    "uniformEventId": 3667886809,
    "activeOutcomes": [
      {
        "key": {
          "marketAndBetTypeId": 12,
          "marketAndBetTypeParameterValue": 0.0,
          "periodIdentifier": 2,
          "isLay": false,
          "playerId1": 0,
          "playerId2": 0
        },
        "data": {
          "id": "MTgxNjcyMjU2NXwxMiwwLjAsMiwwLDAsMA",
          "odds": 2.65,
          "oddsLay": 0.0,
          "marketDepth": 0.0,
          "directLink": "U-192034036|W2-D|%282nd+Half%29+Match+Betting|%282nd+Half%29+Match+Betting",
          "rawId": "U-192034036:W2-D",
          "oddsModifiedAt": 1757633134720
        }
      }
    ]
  }
]
```

#### EventSnapshot object

| Field                | Description                                                                                                                                                | [Type](https://mariadb.com/kb/en/data-types/) | Example                           |
|----------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|-----------------------------------|
| id                   | Bookmaker event ID                                                                                                                                         | BIGINT                                        | 1816722565                        |
| bookmakerId          | Bookmaker ID [Bookmaker IDs](Get-Bookmakers-(API-v4))                                                                                                      | SMALLINT                                      | 303                               |
| eventId              | Event ID (our internal ID)                                                                                                                                 | BIGINT                                        | 410371307                         |
| name                 | Event Name                                                                                                                                                 | VARCHAR                                       | "Hamburger SV - 1. FC Heidenheim" |
| swapTeams            | Returns true if teams swapped (home team in BookmakerEvent is away team in Internal Event, and away team in BookmakerEvemt is home team in Internal Event) | BOOLEAN                                       | FALSE                             |
| plannedStartDateTime | Planned event start time                                                                                                                                   | BIGINT (seconds from epoch)                   | 1758375000000                     |
| sportId              | [Sport ID](../api-v3/Get-Sports-(API-v3))                                                                                                                  | SMALLINT                                      | 7                                 |
| rawId                | ID of the event in bookmaker's system                                                                                                                      | VARCHAR                                       | "U-2357455"                       |
| directLink           | Shows the id of the event that can be used to contruct a URL that leads to an event. See [DirectLink](DirectLink) for details on formats and parsing.      | VARCHAR                                       | "U-2357455"                       |
| updatedAt            | Shows the timestamp when the last update was made                                                                                                          | BIGINT (seconds from epoch)                   | 1757668104317                     |
| homeId               | Home team Id                                                                                                                                               | INT                                           | 239553993793                      |
| awayId               | Away team Id                                                                                                                                               | INT                                           | 239553990775                      |
| eventType            | [Event type](Event-Types-(API-v4))                                                                                                                         | SMALLINT                                      | 1                                 |
| uniformEventId       | Match ID, which is equal for live and prematch events, and can be used to link live and prematch event records. May change in rare cases.                  | BIGINT                                        | 3667886809                        |
| activeOutcomes       | List of OutcomeSnapshot object elements that represents active outcomes                                                                                    | OutcomeSnapshot[]                             |                                   |

#### OutcomeSnapshot object

| Field | Description           | Type           | Example |
|-------|-----------------------|----------------|---------|
| key   | OutcomeKeyDto object  | OutcomeKeyDto  |         |
| data  | OutcomeDataDto object | OutcomeDataDto |         |

#### OutcomeKeyDto object

| Field                          | Description                                                                     | [Type](https://mariadb.com/kb/en/data-types/) | Example |
|--------------------------------|---------------------------------------------------------------------------------|-----------------------------------------------|---------|
| marketAndBetTypeId             | [Outcome type](../api-v3/MarketAndBetType-dictionary-(API-v3)) ID in our system | SMALLINT                                      | 12      |
| marketAndBetTypeParameterValue | Parameter value for some outcome types                                          | VARCHAR                                       | 0.0     |
| periodIdentifier               | [Period identifier](Get-Period-Name-(API-v4))                                   | FLOAT                                         | 2       |
| isLay                          | Outcome calculated from LAY odd (exchanges only)                                | BOOLEAN                                       | FALSE   |
| playerId1                      | Internal ID of a [player](Get-Players-(API-v4)) in our system                   | INT                                           | 0       |
| playerId2                      | Internal ID of a [player](Get-Players-(API-v4)) in our system                   | INT                                           | 0       |

#### OutcomeDataDto object

| Field          | Description                                                                                                                                                                | [Type](https://mariadb.com/kb/en/data-types/) | Example                                                                        |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|--------------------------------------------------------------------------------|
| id             | ID of the outcome in our system                                                                                                                                            | VARCHAR                                       | "MTgxNjcyMjU2NXwxMiwwLjAsMiwwLDAsMA"                                           |
| odds           | Odds (price) value of this outcome in decimal format                                                                                                                       | FLOAT                                         | 2.65                                                                           |
| oddsLay        | Lay odds (price) value of the reverse outcome in decimal format. Valid only for betting exchanges. See more detailed explanation below the table.                          | FLOAT                                         | 0.0                                                                            |
| marketDepth    | Amount of best bid/ask position on exchange                                                                                                                                | FLOAT                                         | 0.0                                                                            |
| directLink     | Data which can be used to construct link to the selection/outcome at the sportsbook's/exchange's website. See [DirectLink](DirectLink) for details on formats and parsing. | VARCHAR                                       | "U-192034036W2-D\|%282nd+Half%29+Match+Betting \|%282nd+Half%29+Match+Betting" |
| rawId          | ID of the outcome in bookmaker's system	                                                                                                                                   | VARCHAR                                       | "U-192034036:W2-D"                                                             |
| oddsModifiedAt | Update date/time                                                                                                                                                           | BIGINT (milliseconds since epoch)             | 1757633134720                                                                  |

## Rate Limits

Requests are rate-limited per user and resource key:

- Live nodes: 1 request per 60 seconds.
- Prematch nodes: 1 request per 5 minutes.

If the limit is exceeded, the endpoint returns HTTP 429 with a message like:
"Rate limit exceeded for request ... Allowed 1 request per {N} seconds."

Note on a resource key:

- The rate limit key is derived from the exact parameters you request (bookmakerEventId or eventId+bookmakerId) and your
  user identity. Requesting a different key is counted separately.


