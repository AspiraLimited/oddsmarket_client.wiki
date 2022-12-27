Oddsmarket websocket API uses JSON and UTF-8 for serializing/deserializing messages.  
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

Typical websocket session workflow is explained on the diagram below:

[//]: # (```mermaid)

[//]: # (sequenceDiagram)

[//]: # (    Client->>Server: AUTHORIZATION)

[//]: # (    activate Server)

[//]: # (    Server->>Client: AUTHORIZED)

[//]: # (    deactivate Server)

[//]: # (    Client->>+Server: SUBSCRIBE)

[//]: # (    activate Server)

[//]: # (    Server->>Client: SUBSCRIBED)

[//]: # (    Server->>Client: FIELDS)

[//]: # (    loop Until websocket is closed)

[//]: # (        Server-->>Client: BookmakerEvents/Odds/REMOVED)

[//]: # (    end)

[//]: # (    deactivate Server)

[//]: # (```)

[![](https://mermaid.ink/img/pako:eNqVkT9PwzAQxb-KdStF3TNUahojIgGRkoYBeTH2Faw4dvGfIFT1u2PkpnSgA57Od7_3nuw7gLASoQCPHxGNwErxN8dHZkg6G63QhNvVqkM3oSvIut_eN239st7WzVNmuAhq4gFJZnIz10mYHX6FtMqAxD9158CbObHry27T1iX9T9pZVF0B7mr6UHV5qK3dk94EpcknvnorBgxEeSK09Sgzc2Fy4VJaO4x8QEendPfLRkq_bOlj8zwHo5FX3gsLGNGNXMn0-YcfiEF4xxEZFKmUuONRBwbMHBMa9zJJqVTBOih2XHtcAI_Bdl9GQBFcxBk6LfBEHb8BzSOd_g)](https://mermaid.live/edit#pako:eNqVkT9PwzAQxb-KdStF3TNUahojIgGRkoYBeTH2Faw4dvGfIFT1u2PkpnSgA57Od7_3nuw7gLASoQCPHxGNwErxN8dHZkg6G63QhNvVqkM3oSvIut_eN239st7WzVNmuAhq4gFJZnIz10mYHX6FtMqAxD9158CbObHry27T1iX9T9pZVF0B7mr6UHV5qK3dk94EpcknvnorBgxEeSK09Sgzc2Fy4VJaO4x8QEendPfLRkq_bOlj8zwHo5FX3gsLGNGNXMn0-YcfiEF4xxEZFKmUuONRBwbMHBMa9zJJqVTBOih2XHtcAI_Bdl9GQBFcxBk6LfBEHb8BzSOd_g)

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

Subscribes client on specified [bookmaker IDs](Get-Bookmakers-(API-v3)) and [sport IDs](Get-Sports-(API-v3)).
Although command support multiple bookmakerIds, we recommend keeping one connection per bookmaker.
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

### `fields` response message

Message contains information about fields in BookmakerEvent and Odd entities which are sent
in `bookmakerevents` and `odds` data
messages. To reduce traffic, data in these messages is sent as arrays without field
names, and `fields` message is here to map position in array to field name.

If you don't use [Java client](Java-client-integration-example-(API-v3)), in your implementation
you **MUST** tolerate changing the order of fields and adding new fields, because such
non-breaking API changes may be performed without additional notice.

Example:

```
{
    "cmd":"fields", 
    "msg": {
        "BookmakerEvent": ["id", "bookmakerId", "active", "eventId", "name", "nameRu", "swapTeams", "currentScore", "startedAt", "sportId", "sportName", "leagueName", "rawId", "directLink", "updatedAt"],
        "Odd":["id", "bookmakerEventId", "periodId", "periodIdentifier", "periodName", "betCombinationId", "betCombination", "marketAndBetTypeId", "marketAndBetTypeTitle", "marketAndBetTypeParameterValue", "playerId1", "playerName1", "playerId2", "playerName2", "active", "odd", "oddLay", "marketDepth", "directLink", "updatedAt"]
    }
```

### `error`    response message

Message may be sent as immediate response to `authorization` and `subscribe` requests.
As well, message may be sent after sending of data messages is started, for example if
subscription has expired.

The payload of message contains message explaining error.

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

### `bookmakerevents` data message

Message contains array of "BookmakerEvent" array-objects. Mapping of array position to field name is sent in `fields`
message.
"BookmakerEvent" is the object that contains information about the sports event on a site of a specific bookmaker.

"BookmakerEvent" object fields:

| Name       | Description                                                                                                                                                                                                   | [Type](https://mariadb.com/kb/en/data-types/) | Example            |
|----|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------|------------|
| id           | Internal ID of the URL of the page on bookmaker's website                                                                                                                                                     | BIGINT          ||
| bookmakerId  | ID of the bookmaker in our system.                                                                                                                                                                            | SMALLINT        ||
| active       | Status of the event. True means that the event is running, and false means that the event is finished or not available on bookmaker's website.                                                                | BOOLEAN         ||
| eventId      | [Internal ID of the event in our system](Get-Internal-Events-(API-v3))                                                                                                                                        | BIGINT          ||
| name         | Event name taken from the bookmaker                                                                                                                                                                           | VARCHAR         ||
| nameRu       | Event name in Russian taken from the bookmaker (if exists)                                                                                                                                                    | VARCHAR         ||
| swapTeams    | Returns true if [internal event](Get-Internal-Events-(API-v3)) has teams swapped (home team in BookmakerEvemt is away team in Internal Event, and away team in BookmakerEvemt is home team in Internal Event) | BOOLEAN         ||
| currentScore | Returns score for Live event                                                                                                                                                                                  | VARCHAR         | "1:0 (6:2, 1:2) 0:0" |
| startedAt    | Event start timestamp                                                                                                                                                                                         | BIGINT (seconds from epoch)                  | 1652250600        |
| sportId      | ID of a sport in our system                                                                                                                                                                                   | SMALLINT        ||
| sportName    | Name of a sport in our system                                                                                                                                                                                 | VARCHAR         | Baseball             |
| leagueName   | Name of a league in our system                                                                                                                                                                                | VARCHAR         | Champions league     |
| rawId        | ID of the event in bookmaker's system                                                                                                                                                                         | VARCHAR         ||
| directLink   | Shows the id of the event that can be used to contruct a URL that leads to an event                                                                                                                           | VARCHAR         ||
| updatedAt    | Shows the timestamp when the last update was made                                                                                                                                                             | BIGINT (seconds from epoch)                  | 1652250598        |
| homeId       | Internal ID of home team taken from the bookmaker                                                                                                                                                             | BIGINT                                        | 45626127             |
| home         | Name of home team taken from the bookmaker                                                                                                                                                                    | VARCHAR                                       | J Avdeeva             |
| awayId       | Internal ID of away team taken from the bookmaker                                                                                                                                                                      | BIGINT                                        | 45626128             |
| away         | Name of away team taken from the bookmaker                                                                                                                                                                    | VARCHAR                                       | L Tanasie             |

Example:

```
{"cmd":"bookmakerevents", "msg":[...]}
```

### `odds` data message

Message contains array of "Odd" array-objects. Mapping of array position to field name is sent in `fields` message.
"Odd" is the object that contains information about an outcome (selection).

"Odd" object fields:

| Name                           | Description                                                                                                                                           | [Type](https://mariadb.com/kb/en/data-types/) | Example       |
|--------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|---------------|
| id                             | ID of the outcome in our system                                                                                                                       | VARCHAR                                       ||
| bookmakerEventId               | References BookmakerEvent object by it's "id" property                                                                                                | BIGINT                                        ||
| periodId                       | Internal period ID. Being deprecated.                                                                                                                 | SMALLINT                                      | 4             |
| periodIdentifier               | Identifies a period. One can [use periodIdentifier and sportId to generate own period names or do period name translation](Get-Period-Name-(API-v3)). | SMALLINT                                      | 2             |
| periodName                     | Returns the period name how it is defined in our system.                                                                                              | VARCHAR                                       | match         |
| betCombinationId               | Bet combination (outcome) ID. Being deprecated.                                                                                                       |||
| betCombination                 | Bet combination (outcome) name. Being deprecated.                                                                                                     |||
| marketAndBetTypeId             | [Outcome type](MarketAndBetType-dictionary-(API-v3)) ID in our system                                                                                 | SMALLINT                                      ||
| marketAndBetTypeTitle          | [Outcome type](MarketAndBetType-dictionary-(API-v3)) title                                                                                            | VARCHAR                                       ||
| marketAndBetTypeParameterValue | Parameter value for some outcome types (such as handicaps, totals, etc)                                                                               | FLOAT                                         ||
| playerId1                      | Id of the first player/team in our system                                                                                                             | INT                                           ||
| playerName1                    | Name of the first player/team in our system                                                                                                           | VARCHAR                                       ||
| playerId2                      | Id of the second player/team in our system                                                                                                            | INT                                           ||
| playerName2                    | Name of the second player/team in our system                                                                                                          | VARCHAR                                       ||
| active                         | If true, identifies that this selection/outcome is active. If Odd object arrives with active=false, such selection/outcome must be removed.           | BOOLEAN                                       ||
| odd                            | Odds (price) value of this outcome in decimal format                                                                                                  | FLOAT                                         ||
| oddLay                         | Lay odds (price) value of the reverse outcome in decimal format. Valid only for betting exchanges. See more detailed explanation below the table.     | FLOAT                                         ||
| marketDepth                    | Amount of best bid/ask position on exchange                                                                                                           | FLOAT                                         ||
| directLink                     | Data which can be used to construct link to the selection/outcome at the sportsbook's/exchange's website                                              | VARCHAR                                       ||
| updatedAt                      | Update date/time                                                                                                                                      | BIGINT (milliseconds since epoch)             | 1652250598000 |

Example:

```
{"cmd":"odds", "msg":[...]}
```

#### `oddsLay` field details  

Betting exchanges have [back price and lay price]((https://betting.betfair.com/how-to-use-betfair-exchange/beginner-guides/placing-a-lay-bet-010819-51.html)) on each outcome.
So, each outcome on exchange produces 2 outcomes in our system. 

To distinguish back and lay outcomes, the criterion of `oddsLay` field value positivity is used. In other words, if `oddsLay > 0` then this outcome is for lay price.   

To have all prices delivered to our customers in uniform format, for the backer's side, we
put _reverse price_ into `odds` field on reverse outcome. To have price without precision loss, 
original lay price goes unaltered into `oddsLay` field on reverse outcome.   
The _reverse price_ is calculated using following formula: 

```
{back price} = 1 / (1 - 1 / {lay price})
```

**Example:**

Let's assume following 2 outcomes are being traded on betting exchange:

| Outcome | Back price | Lay price |
| --- |------------|-----------|
| Team 1 wins | 1.49       | 1.51      |
| Team 2 wins | 3.00       | 3.08      |

These 2 exchange outcomes produce 4 outcomes in our system:

| #   | Outcome           | `odds` field value           | `oddsLay` field value |
|-----|-------------------|------------------------------|----------------------|
| 1   | Team 1 wins       | 1.49                         | 0                    | 
| 2   | Team 1 wins (lay) | 1.48<br>_(1 / (1 - 1 / 3.08))_ | 3.08                 |
| 3   | Team 2 wins       | 3.00                         | 0                    |
| 4   | Team 2 wins (lay) | 2.96<br>_(1 / (1 - 1 / 1.51))_ | 1.51                 |


### `removed` data message

Message is sent when bookmaker events must be removed. Payload of this message is JSON object with
property "bookmakerEventIds" which defines array of IDs of "BookmakerEvent" objects.

For removal of Odds check the `Odd.active` property. If "Odd" object arrives with field `active`=false, such
selection/outcome must be removed.

Example:

```
{
    "cmd":"removed", 
    "mag": {
        "bookmakerEventIds":[123456,234567]
    }
}
```