## Encoding format and mandatory websocket messages compression

Oddsmarket websocket API uses JSON and UTF-8 for serializing/deserializing messages.

Oddsmarket backend supports `permessage-deflate` websocket compression
algorithm, which is widely supported and standardized for both clients and servers.

All websocket connections to our APIs **must** use the `permessage-deflate` extension for
data compression. This ensures minimal latency and reduced bandwidth usage for client and server.

If your WebSocket client does not support or does not have the compression feature enabled, the following error occurs
during the handshake:

- `The status code of the opening handshake response is not '101 Switching Protocols'. The status line is: HTTP/1.1 406`
- `Connection error: Unexpected server response: 406`

**If you are encountering a `406` error code** while trying to connect to the WebSocket feed, it almost certainly
indicates that your client does not have compression enabled.

## Protocol overview

Each message has the following structure:

```
{
    "cmd": "{message type}", 
    "msg":  < 
                message payload object (may be string, object or array) 
            >
}
```

Supported message types are explained below in this document.

Websocket endpoint URLs are different for live and prematch events:

Prematch events - `wss://api-pr.oddsmarket.org/v4/odds_ws`

Live events - `wss://api-lv.oddsmarket.org/v4/odds_ws`

Typical websocket session workflow is explained on the diagram below:

[//]: # (```mermaid)

[//]: # (sequenceDiagram)

[//]: # (    Client->>Server: authorization)

[//]: # (    activate Server)

[//]: # (    Server->>Client: authorized)

[//]: # (    deactivate Server)

[//]: # (    Client->>+Server: subscribe)

[//]: # (    activate Server)

[//]: # (    Server->>Client: subscribed)

[//]: # (    Server->>Client: fields)

[//]: # (    loop Until websocket is closed)

[//]: # (        Server-->>Client: bookmaker_events/outcomes/bookmaker_events_removed)

[//]: # (        Server->>Client: initial_state_transferred - only once)

[//]: # (    end)

[//]: # (    deactivate Server)

[//]: # (```)

![](https://mermaid.ink/img/pako:eNqVksFuwjAMhl8lynUg7j1w2d4A7TJVqtLEBYvEZo7TiSHefZlKAU1j0nKIYvv7fytxTtZzANvYDO8FyMMLuq241FJLpq7niEC6XK83ICNIY1zRHQt-OkWmmXJecXQKZqLm9BRV8eRyE0OYkQAPtNfGT3PnXPrsBXv4b9erMDxEBoQY8lyOzAfzSorRfECf2e9BDWbjI-ebyZ3RnVPPvE9uD9LBWBN5xUU9J8irn5VOIPH4q9_NDgkVXeyy1ot2Ko7yACIQzNIwxWPd_PVBgP56V7uwCSQ5DHXcp2-stbqDBK1t6jHA4ErU1rZ0rmgdFW-O5G2jUmBhhct2Z5vBxVyjcgjV-vJXZuTg6I05XaDzF6Mf0gU)

## Backward and forward compatibility:

New fields and message types may be added to the API in the future without any notice. Clients must **ignore unknown
fields and message types** to ensure forward compatibility with future versions of the API.

Any breaking changes (like removing fields or changing field types) will be announced in advance.

## Request messages

_Request messages_ are sent from client to server

### `authorization` request message

Verifies validity of your subscription. If subscription is valid, `autorized` message is
returned from server. Otherwise `error` message is returned with explanation.

Expected payload of `authorization` command is your API key string.

Example:

```
{"cmd": "authorization", "msg": "your API key"}
```

### `subscribe` request message

Subscribes client on specified [bookmaker IDs](Get-Bookmakers-(API-v4)) and [sport IDs](Get-Sports-(API-v4)).
Although command supports multiple bookmakerIds, we recommend keeping one connection per bookmaker.
This will speed up receiving the initial state of bookmaker events and minimize the risk of
losing the up-to-date market state of other bookmakers in case of losing a websocket connection.

In response to `subscribe` message server sends `subscribed` message, then `fields` message,
then starts sending sports data in _data messages_.

Server may respond with `error` message if request contains invalid parameters.

Expected payload of `subscribe` message is object of following structure:

```
{
    "bookmakerIds": [<bookmakerIDs>], 
    "sportIds": [<sportIDs>]
}
```

If "sportIds" list is not specified or empty, the subscription is requested on all sports.

Examples:

```
{"cmd": "subscribe", "msg": {"bookmakerIds": [3, 4], "sportIds": [4,5,6]}}
```

```
{"cmd": "subscribe", "msg": {"bookmakerIds": [3]}}
```

**Note**
In rare cases, a bookmaker may change the sport assigned to an event. As a result, the `sportId` field in the
`BookmakerEvent` model can be updated. From the client perspective, this may appear as receiving a `BookmakerEvent`
message with a `sportId` that was not originally subscribed to. Although this situation is uncommon, integrators should
be aware that it is possible.

### `ping` request message

Used to check if connection is alive. Server responds with [pong](#pong-response-message) message. Ping message may
contain optional payload.
Server will return the same payload in `pong` message.

```
{"cmd": "ping", "msg": "optional payload"}
```

## Response messages

_Response messages_ are sent as immediate response to one of _request messages_.

### `authorized` response message

Returned as response of successful authorization. Account's e-mail address is returned as payload.

```
{"cmd": "authorized", "msg": "your account's e-mail"}
```

Example:

```
{"cmd": "authorized", "msg": "your.email@domain.com"}
```

### `subscribed` response message

Sent by the server as successful response on `subscribe` message.
The payload "msg" property repeats thr payload from `subscribe` message.

Example:

```
{"cmd":"subscribed", "msg":{"bookmakerIds":[1,2,3],"sportIds":[4,5,6]}}
```

### `pong` response message

Sent by the server as response on `ping` message. The payload "msg" property same as in `ping` message.

Example:

```
{"cmd":"pong", "msg":"optional payload"}
```

### `initial_state_transferred` response message

Message indicates that initial state of bookmaker events and outcomes has been transferred.
It means that after receiving this message you have received all bookmaker events and outcomes
that were available at the moment of subscription.

Example:

```
{"msg": "", "cmd": "initial_state_transferred"}
```

### `fields` response message

Message contains information about fields in BookmakerEvent and Outcome entities which are sent
in `bookmaker_events` and `outcomes` data
messages. To reduce traffic, data in these messages is sent as arrays without field
names, and `fields` message is here to map position in array to field name.

If you don't use [Odds feed Java client](Odds-feed-Java-client-integration-example-(API-v4)), in your implementation
you **MUST** tolerate changing the order of fields and adding new fields, because such
non-breaking API changes will be performed without additional notice.

Example:

```
{
  "cmd": "fields",
  "msg": {
    "BookmakerEvent": ["id", "bookmakerId", "active", "eventId", "name", "swapTeams", "currentScore", "startedAt", "sportId", "sportName", "leagueName", "rawId", "directLink", "updatedAt", "homeId", "awayId", "home", "away", "leagueId", "eventHomeId", "eventAwayId", "eventHome", "eventAway", "players", "status", "eventType", "uniformEventId", "tvLink"],
    "Outcome": ["id", "bookmakerEventId", "periodIdentifier", "periodName", "marketAndBetTypeId", "marketAndBetTypeParameterValue", "playerId1", "playerName1", "playerId2", "playerName2", "active", "odds", "oddsLay", "isLay", "marketDepth", "directLink", "updatedAt"],
    "Player": ["id", "name"]
  }
}
```

### `error`    response message

Message may be sent as immediate response to `authorization` and `subscribe` requests.
As well, message may be sent after sending of data messages is started, for example if
subscription has expired.

The payload of message contains message explaining error.

**You MUST NOT ignore `error` messages.**

We strongly recommend that received `error` message to trigger email/SMS/IM
notification. In this way you will have faster reaction on the issue.

Example of failed auth response:

```
{"cmd": "error", "msg": "User with api key 'submitted API key' not found"}
```

Example of failed subscribe response:

```
{"cmd": "error", "msg": "Access not granted: Your subscription to the service you are trying to use is not active. Please buy access or prolong your subscription to use this service."}
```

## Data messages

_Data messages_ contain sports data you have requested with `subscribe` message.

### `bookmaker_events` data message

Message contains array of "BookmakerEvent" array-objects. Mapping of array position to field name is sent in `fields`
message.
"BookmakerEvent" is the object that contains information about the sports event on a site of a specific bookmaker.

#### `BookmakerEvent` object fields:

| Name           | Description                                                                                                                                                                                                   | [Type](https://mariadb.com/kb/en/data-types/) | Example                                |
|----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|----------------------------------------|
| id             | Internal ID of the URL of the page on bookmaker's website                                                                                                                                                     | BIGINT                                        | 663171298                              |
| bookmakerId    | ID of the bookmaker in our system.                                                                                                                                                                            | SMALLINT                                      | 11                                     |
| active         | Status of the event. True means that the event is running, and false means that the event is finished or not available on bookmaker's website.                                                                | BOOLEAN                                       | true                                   |
| eventId        | [Internal ID of the event in our system](Get-Internal-Events-(API-v4))                                                                                                                                        | BIGINT                                        | 43116097                               |
| name           | Event name taken from the bookmaker                                                                                                                                                                           | VARCHAR                                       | J Avdeeva - L Tanasie                  |
| swapTeams      | Returns true if [internal event](Get-Internal-Events-(API-v4)) has teams swapped (home team in BookmakerEvemt is away team in Internal Event, and away team in BookmakerEvemt is home team in Internal Event) | BOOLEAN                                       | false                                  |
| currentScore   | Returns score for Live event                                                                                                                                                                                  | VARCHAR                                       | 1:1 (5:5)                              |
| startedAt      | Event start timestamp                                                                                                                                                                                         | BIGINT (seconds from epoch)                   | 1660047043                             |
| sportId        | ID of a sport in our system                                                                                                                                                                                   | SMALLINT                                      | 8                                      |
| sportName      | Name of a sport in our system                                                                                                                                                                                 | VARCHAR                                       | Tennis                                 |
| leagueId       | Internal [league ID](Get-Leagues-(API-v4)) in our system                                                                                                                                                      | INT                                           | 24907                                  |
| leagueName     | Name of a league in our system                                                                                                                                                                                | VARCHAR                                       | ROU. ITF Brasov                        |
| rawId          | ID of the event in bookmaker's system                                                                                                                                                                         | VARCHAR                                       |                                        |
| directLink     | Shows the id of the event that can be used to contruct a URL that leads to an event. See [DirectLink](DirectLink) for details on formats and parsing.                                                         | VARCHAR                                       | 31649530                               |
| updatedAt      | Shows the timestamp when the last update was made                                                                                                                                                             | BIGINT (seconds from epoch)                   | 1660058187                             |
| homeId         | Internal ID of home team taken from the bookmaker                                                                                                                                                             | BIGINT                                        | 45626127                               |
| home           | Name of home team taken from the bookmaker                                                                                                                                                                    | VARCHAR                                       | J Avdeeva                              |
| awayId         | Internal ID of away team taken from the bookmaker                                                                                                                                                             | BIGINT                                        | 45626128                               |
| away           | Name of away team taken from the bookmaker                                                                                                                                                                    | VARCHAR                                       | L Tanasie                              |
| eventHomeId    | Internal ID of home team in our system. It's the same as value of homeId field of [internal event](Get-Internal-Events-(API-v4)) object referred by eventId.                                                  | INT                                           | 1944070                                |
| eventAwayId    | Internal ID of away team in our system. It's the same as value of awayId field of [internal event](Get-Internal-Events-(API-v4)) object referred by eventId.                                                  | INT                                           | 234123                                 |
| eventHome      | Name of home team in our system                                                                                                                                                                               | VARCHAR                                       | J Avdeeva                              |
| eventAway      | Name of away team in out system                                                                                                                                                                               | VARCHAR                                       | L Tanasie                              |
| players        | List of [Player](#player-object-fields) objects                                                                                                                                                               | PLAYER[]                                      | 3722599, "Djokovic, Novak"             |
| status         | [Match status](Match-Statuses-(API-v4)) (in-play events only)                                                                                                                                                 | SMALLINT                                      | 10                                     |
| eventType      | [Event type](Event-Types-(API-v4))                                                                                                                                                                            | SMALLINT                                      | 1                                      |
| uniformEventId | Match ID, which is equal for live and prematch events, and can be used to link live and prematch event records. May change in rare cases.                                                                     | BIGINT                                        | 3664623247                             |
| tvLink         | Link to the live broadcast (stream) of the match on the bookmaker's website, as provided by the bookmaker.                                                                                                    | VARCHAR (nullable)                            | https://www.twitch.tv/eternity_league2 |

IMPORTANT: Some fields are available only if bookmaker’s event is matched with our system event.
`eventId`, `uniformEventId`, `eventHomeId`, `eventAwayId`, `eventHome`, `eventAway` are properties of our system event.
They may be null when bookmaker’s event is not matched with our system event.
`homeId`, `awayId`, `home`, `away`, `name` are properties of bookmaker’s event. They are not subject for unification,
these names repeat what’s displayed on the bookmaker’s website.

#### `Player` object fields:

| Name | Description                              | [Type](https://mariadb.com/kb/en/data-types/) | Example         |
|------|------------------------------------------|-----------------------------------------------|-----------------|
| id   | Internal ID of player/team in our system | INT                                           | 3722599         |
| name | Name of player/team in our system        | VARCHAR                                       | Djokovic, Novak |

Example:

```
{
  "cmd": "bookmaker_events",
  "msg": [
    [
      897150922,
      273,
      true,
      392402797,
      "French Open 2023 - Outright",
      false,
      null,
      1685232000,
      8,
      "Tennis",
      "France. French Open",
      "",
      "176371734057897984",
      1685041552,
      239518376721,
      239518376019,
      "French Open 2023",
      "Outright",
      25534,
      1951092,
      1951094,
      "French Open 2023",
      "Outright",
      [
        [
          3731592,
          "Zverev, Alexander"
        ],
        [
          3722599,
          "Djokovic, Novak"
        ]
      ],
      10,
      1,
      3664623247,
      "https://www.twitch.tv/eternity_league2"
    ]
  ]
}
```

### `outcomes` data message

Message contains array of "Outcome" array-objects. Mapping of array position to field name is sent in `fields` message.
"Outcome" is the object that contains information about an outcome (selection).

Outcome is identified by "id" field, which is the result of Base64-encoding of a string composed from the following
fields:

* bookmakerEventId
* marketAndBetTypeId
* marketAndBetTypeParameterValue
* periodIdentifier
* isLay
* playerId1
* playerId2

"Outcome" object fields:

| Name                           | Description                                                                                                                                                                | [Type](https://mariadb.com/kb/en/data-types/) | Example       |
|--------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|---------------|
| id                             | ID of the outcome in our system                                                                                                                                            | VARCHAR                                       |               |
| bookmakerEventId               | References BookmakerEvent object by it's "id" property                                                                                                                     | BIGINT                                        |               |
| periodIdentifier               | Identifies a period. One can [use periodIdentifier and sportId to generate own period names or do period name translation](Get-Period-Name-(API-v4)).                      | SMALLINT                                      | 2             |
| periodName                     | Returns the period name how it is defined in our system.                                                                                                                   | VARCHAR                                       | match         |
| marketAndBetTypeId             | [Outcome type](MarketAndBetType-dictionary-(API-v4)) ID in our system                                                                                                      | SMALLINT                                      |               |
| marketAndBetTypeParameterValue | [Parameter value](MarketAndBetType-parameter-(API-v4)) for some outcome types (such as handicaps, totals, etc)                                                             | FLOAT                                         |               |
| playerId1                      | Id of the first player/team in our system                                                                                                                                  | INT                                           |               |
| playerName1                    | Name of the first player/team in our system                                                                                                                                | VARCHAR                                       |               |
| playerId2                      | Id of the second player/team in our system                                                                                                                                 | INT                                           |               |
| playerName2                    | Name of the second player/team in our system                                                                                                                               | VARCHAR                                       |               |
| active                         | If true, identifies that this selection/outcome is active. If Outcome object arrives with active=false, such selection/outcome must be removed.                            | BOOLEAN                                       |               |
| odds                           | Odds (price) value of this outcome in decimal format                                                                                                                       | FLOAT                                         |               |
| oddsLay                        | Lay odds (price) value of the reverse outcome in decimal format. Valid only for betting exchanges. See more detailed explanation below the table.                          | FLOAT                                         |               |
| isLay                          | Outcome calculated from LAY odds (exchanges only). See more detailed explanation below the table.                                                                          | 	BOOLEAN                                      | 	false        |
| marketDepth                    | Amount of best bid/ask position on exchange                                                                                                                                | FLOAT                                         |               |
| directLink                     | Data which can be used to construct link to the selection/outcome at the sportsbook's/exchange's website. See [DirectLink](DirectLink) for details on formats and parsing. | VARCHAR                                       |               |
| updatedAt                      | Update date/time                                                                                                                                                           | BIGINT (milliseconds since epoch)             | 1660058187000 |
| outcomeRawId                   | ID of the outcome in bookmaker's system                                                                                                                                    | VARCHAR                                       |               |

Example:

```
{"cmd":"outcomes", "msg":[...]}
```

#### `oddsLay` and `isLay` fields details

Betting exchanges
have [back price and lay price]((https://betting.betfair.com/how-to-use-betfair-exchange/beginner-guides/placing-a-lay-bet-010819-51.html))
on each outcome.
So, each outcome on exchange produces 2 outcomes in our system.

To distinguish back and lay outcomes, the `isLay` field is used: if `isLay` is `true` then this outcome is for lay
price.

To have all prices delivered to our customers in uniform format, for the backer's side, we
put _reverse price_ into `odds` field on reverse outcome. To have price without precision loss,
original lay price goes unaltered into `oddsLay` field on reverse outcome.   
The _reverse price_ is calculated using following formula:

```
{back price} = 1 / (1 - 1 / {lay price})
```

**Example:**

Let's assume following 2 outcomes are being traded on betting exchange:

| Outcome     | Back price | Lay price |
|-------------|------------|-----------|
| Team 1 wins | 1.49       | 1.51      |
| Team 2 wins | 3.00       | 3.08      |

These 2 exchange outcomes produce 4 outcomes in our system:

| # | Outcome           | `odds` field value             | `oddsLay` field value | `isLay` field value |
|---|-------------------|--------------------------------|-----------------------|---------------------|
| 1 | Team 1 wins       | 1.49                           | 0                     | false               | 
| 2 | Team 1 wins (lay) | 1.48<br>_(1 / (1 - 1 / 3.08))_ | 3.08                  | true                |
| 3 | Team 2 wins       | 3.00                           | 0                     | false               |
| 4 | Team 2 wins (lay) | 2.96<br>_(1 / (1 - 1 / 1.51))_ | 1.51                  | true                |

### `bookmaker_events_removed` data message

Message is sent when bookmaker events must be removed. Payload of this message is JSON object with
property "bookmakerEventIds" which defines array of IDs of "BookmakerEvent" objects.

For removal of Outcomes check the `Outcome.active` property. If "Outcome" object arrives with field `active`=false, such
selection/outcome must be removed.

Example:

```
{
    "cmd":"bookmaker_events_removed", 
    "mag": {
        "bookmakerEventIds":[123456,234567]
    }
}
```

### State verification

You may want to check from time to time if your internal state is up to date and matches with the internal state in our
system.
For this purpose [Feed Snapshots REST API](Feed-Snapshots-Endpoint-(API-v4)) was created. You can get a current state of
event
an event in our system and compare it with your internal state to make sure everything is in sync.