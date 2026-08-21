Events WebSocket API provides real-time updates for events metadata (no odds data) in our system. It's a push-based API,
meaning that the server will send updates to the client as soon as they are available, without the client having to
request them. The client can subscribe to events for specific sports, or events, or for all events in the system.

# WebSocket URLs:

* **Live**: wss://api-lv.oddsmarket.org/v4/events_ws
* **Prematch**: wss://api-pr.oddsmarket.org/v4/events_ws

# Main concepts:

* WebSocket server uses the same authentication as the REST API. The authentication is done by sending the API key in
  the `apiKey` query parameter.
* WebSocket communication between the client and the server based on text messages in JSON format.
* Data consistency guaranteed by the server. The client will receive all updates in the correct order.

# Connecting and subscribing:

Client must open connection for every subscription. Along with `apiKey`, the client may send the following parameters in
the query string:

* `eventIds` - comma-separated list of [event IDs](Get-Internal-Events- (API-v4)) to subscribe to
* `sportIds` - comma-separated list of [sport IDs](Get-Sports- (API-v4)) to subscribe to

Only one of `eventIds` and `sportIds` parameters can be specified. If `eventIds` and `sportIds` are not specified, the
client will receive updates for all events in the system.

If you subscribed for specific event IDs, you must close the connection manually when all events were deleted.

## Examples:

### Subscribe to events with IDs 123 and 456:

`wss://api-lv.oddsmarket.org/v4/events_ws?apiKey=YOUR_API_KEY&eventIds=123,456`

### Subscribe to events with sport IDs 1 and 2:

`wss://api-lv.oddsmarket.org/v4/events_ws?apiKey=YOUR_API_KEY&sportIds=1,2`

### Subscribe to all events:

`wss://api-lv.oddsmarket.org/v4/events_ws?apiKey=YOUR_API_KEY`

# Handling errors:

If authentication is failed, the request would not be upgraded to WebSocket connection. The server will respond with
HTTP status code 401.

In some cases, the server may close the connection with a specific close code and message. The client should handle
these cases and reconnect to the server if needed.

## Close codes:

| Code | Message           | Description                                                                                  |
|------|-------------------|----------------------------------------------------------------------------------------------|
| 1000 |                   | Normal close                                                                                 |
| 4000 | Bad command       | The server cannot parse the message or unknown command was received                          |
| 4001 | Unauthorized      | Invalid api key or tariff plan is not active                                                 |
| 4010 | Slow consumer     | The client processes messages slowly                                                         |
| 4029 | Too many sessions | The client opened too many websocket sessions (10 sessions per client is allowed by default) |
| 4500 |                   | Session not reliable                                                                         |

# Backward and forward compatibility:

New fields and message types may be added to the API in the future without any notice. Clients must **ignore unknown
fields and message types** to ensure forward compatibility with future versions of the API.

Any breaking changes (like removing fields or changing field types) will be announced in advance.

# Commands (client -> server):

## Ping

Client can send a ping message to the server to check if the connection is still alive. The server will respond with a
pong message.

Ping message:

```json
{
  "type": "PING",
  "payload": "optional payload, may contain any data"
}
```

Server will respond with a pong message:

```json
{
  "type": "PONG",
  "payload": "payload from ping message"
}
```

# Updates (server -> client):

## Fields

Right after connecting to the server, the client will receive a message with the list of fields that will be used in the
updates. The client should use this list to map the field names to the corresponding values in the update messages. This
message can also be used as an acknowledgment that the client successfully connected to the server and subscribed to
events. You MUST tolerate changing the order of fields and adding new fields, because such non-breaking API changes will
be performed without additional notice.

```json
{
  "type": "FIELDS",
  "data": {
    "event": [
      "id",
      "name",
      "homeId",
      "homeName",
      "awayId",
      "awayName",
      "sportId",
      "leagueId",
      "leagueName",
      "startedAt",
      "uniformEventId"
    ],
    "eventLiveInfo": [
      "eventId",
      "status",
      "minute",
      "score",
      "cornersScore",
      "redCardsScore",
      "yellowCardsScore",
      "periodIdentifier",
      "scoreModifiedDateTime",
      "modifiedDateTime"
    ],
    "eventPlayers": [
      "id",
      "players",
      "removedPlayers"
    ],
    "eventPlayer": [
      "id",
      "name",
      "isHome"
    ]
  }
}
```

## Event

Event was created or updated. Contains all event fields.

```json
{
  "type": "EVENT",
  "data": [
    53936946,
    "Galapagar - Cu Collado Villalba",
    1803907,
    "Galapagar",
    9249,
    "Cu Collado Villalba",
    7,
    4346,
    "Spain. Tercera Division",
    1697380200000,
    3664623247
  ]
}
```

Final object can be created by mapping field names from `FIELDS` message to the values in the `EVENT` message. For
example, the final object for the above message will be:

```json
{
  "id": 53936946,
  "name": "Galapagar - Cu Collado Villalba",
  "homeId": 1803907,
  "homeName": "Galapagar",
  "awayId": 9249,
  "awayName": "Cu Collado Villalba",
  "sportId": 7,
  "leagueId": 4346,
  "leagueName": "Spain. Tercera Division",
  "startedAt": 1697380200000,
  "uniformEventId": 3664623247
}
```

### Fields description:

| Field name     | Description                                                                                                                               | [Type](https://mariadb.com/kb/en/data-types/) | Example                           |
|----------------|-------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|-----------------------------------|
| id             | Event ID                                                                                                                                  | BIGINT                                        | 53936946                          |
| name           | Event name                                                                                                                                | VARCHAR                                       | "Galapagar - Cu Collado Villalba" |
| homeId         | Home team ID                                                                                                                              | INT                                           | 1803907                           |
| homeName       | Home team name                                                                                                                            | VARCHAR                                       | "Galapagar"                       |
| awayId         | Away team ID                                                                                                                              | INT                                           | 9249                              |
| awayName       | Away team name                                                                                                                            | VARCHAR                                       | "Cu Collado Villalba"             |
| sportId        | Sport ID                                                                                                                                  | SMALLINT                                      | 7                                 |
| leagueId       | League ID                                                                                                                                 | INT                                           | 4346                              |
| leagueName     | League name                                                                                                                               | VARCHAR                                       | "Spain. Tercera Division"         |
| startedAt      | Event start time in milliseconds                                                                                                          | BIGINT                                        | 1697380200000                     |
| uniformEventId | Match ID, which is equal for live and prematch events, and can be used to link live and prematch event records. May change in rare cases. | BIGINT                                        | 3664623247                        |

## Event deleted

Event was deleted. Contains only event ID.

```json
{
  "type": "EVENT_DELETED",
  "data": 53936946
}
```

## Event live info (live events only)

Event live info was created or updated. Contains all event live info fields. Can be mapped to events by `eventId` field.

```json
{
  "type": "EVENT_LIVE_INFO",
  "data": [
    53936946,
    10,
    75,
    "2:2 (0:1, 2:1)",
    "5:2",
    "0:0",
    "3:2",
    2,
    1697386057331,
    1697386057331
  ]
}
```

Final object can be created by mapping field names from `FIELDS` message to the values in the `EVENT_LIVE_INFO` message.
For example, the final object for the above message will be:

```json
{
  "eventId": 53936946,
  "status": 10,
  "minute": 75,
  "score": "2:2 (0:1, 2:1)",
  "cornersScore": "5:2",
  "redCardsScore": "0:0",
  "yellowCardsScore": "3:2",
  "periodIdentifier": 2,
  "scoreModifiedDateTime": 1697386057331,
  "modifiedDateTime": 1697386057331
}
```

### Fields description:

| Field name            | Description                                       | [Type](https://mariadb.com/kb/en/data-types/) | Example          |
|-----------------------|---------------------------------------------------|-----------------------------------------------|------------------|
| eventId               | Event ID                                          | BIGINT                                        | 53936946         |
| status                | [Match status](Match-Statuses-(API-v4))           | SMALLINT                                      | 10               |
| minute                | Match minute                                      | INT                                           | 75               |
| score                 | Main score                                        | VARCHAR                                       | "2:2 (0:1, 2:1)" |
| cornersScore          | Corners score                                     | VARCHAR                                       | "5:2"            |
| redCardsScore         | Red cards score                                   | VARCHAR                                       | "0:0"            |
| yellowCardsScore      | Yellow cards score                                | VARCHAR                                       | "3:2"            |
| periodIdentifier      | [Period identifier](Get-Period-Name-(API-v4))     | SMALLINT                                      | 2                |
| scoreModifiedDateTime | Score last modified date time in milliseconds     | BIGINT                                        | 1697386057331    |
| modifiedDateTime      | Live info last modified date time in milliseconds | BIGINT                                        | 1697386057331    |

## Event players

Event players were updated (added or removed players).

```json
{
  "type": "EVENT_PLAYERS",
  "data": [
    53936946,
    [
      [
        1001,
        "Player 1",
        true
      ],
      [
        1002,
        "Player 2",
        null
      ]
    ],
    [
      1003
    ]
  ]
}
```

Final object can be created by mapping field names from `FIELDS` message to the values in the `EVENT_PLAYERS` message.
For example, the final object for the above message will be:

```json
{
  "eventId": 53936946,
  "players": [
    {
      "id": 1001,
      "name": "Player 1",
      "isHome": true
    },
    {
      "id": 1002,
      "name": "Player 2",
      "isHome": null
    }
  ],
  "removedPlayers": [
    1003
  ]
}
```

### Fields description:

| Field name     | Description                                                                                         | [Type](https://mariadb.com/kb/en/data-types/) | Example  |
|----------------|-----------------------------------------------------------------------------------------------------|-----------------------------------------------|----------|
| eventId        | Event ID                                                                                            | BIGINT                                        | 53936946 |
| players        | Players whose link to this event was created or updated                                             | [EventPlayer](#EventPlayer)[]                 |          |
| removedPlayers | IDs of players whose link to this event was removed (they are no longer associated with this event) | INT[]                                         |          |

### EventPlayer

| Field name | Description                                                                                                 | [Type](https://mariadb.com/kb/en/data-types/) | Example    |
|------------|-------------------------------------------------------------------------------------------------------------|-----------------------------------------------|------------|
| id         | Player ID                                                                                                   | INT                                           | 1001       |
| name       | Player name                                                                                                 | VARCHAR                                       | "Player 1" |
| isHome     | Indicates if the player is on home or away team. `true` - home team, `false` - away team, `null` - unknown. | BOOLEAN (NULLABLE)                            | true       |

## Initial state transferred

The **`INITIAL_STATE_TRANSFERRED`** message indicates that the server has finished sending the complete, up-to-date list
of events (and their live data) that existed _at the moment you subscribed_. From this point on you can safely process
or display events, confident you haven’t missed any active events.

```json
{
  "type": "INITIAL_STATE_TRANSFERRED"
}
```

#### What to do after you receive it

1. **Prune stale events**  
   If an event disappeared while the connection was down, its ID _won’t_ arrive later in an `EVENT_DELETED` message.
    * Compare your local list with the current active set received above.
    * Remove any events that no longer exist on the server.
2. **Timing of the cleanup**  
   Perform the cleanup **immediately after** receiving `INITIAL_STATE_TRANSFERRED`. This guarantees you minimize
   exposure time of incorrect data.

> **Note:** This message is sent **once per connection**.