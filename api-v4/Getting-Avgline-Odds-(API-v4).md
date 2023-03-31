This endpoint is a part of Oddsmarket's Bets Protector API.
Oddsmarket calculates and provides feeds for a set of "Avgline" (Average Line) 
bookmakers. The odds in Avgline are calculated using odds of other bookmakers.
Each sport has different set of underlying bookies and their weights.

The endpoint allows you to get odds from specified Avgline for a specific event and outcome. 

Avg value request:

* Live: `GET https://api-lv.oddsmarket.org/v4/avg_value`
* Prematch: `GET https://api-pr.oddsmarket.org/v4/avg_value`

## Request parameters

| Parameter              | Description                                                             | [Type](https://mariadb.com/kb/en/data-types/) | Required |
|------------------------|-------------------------------------------------------------------------|-----------------------------------------------|----------|
| apiKey                 | Your secret oddsmarket API key                                          | VARCHAR                                       | true     |
| averageLineBookmakerId | Average Line Bookmaker ID                                               | SMALLINT                                      | true     |
| eventId                | Internal ID of a sports event in our system                             | BIGINT                                        | true     |
| marketAndBetTypeId     | Internal ID of an [outcome type](Get-Outcome-Types-(API-v4))            | SMALLINT                                      | true     |
| marketAndBetTypeParam  | Parameter value for some outcome types (such as handicaps, totals, etc) | FLOAT                                         | true     |
| periodIdentifier       | [Period identifier](Get-Period-Name-(API-v4))                           | SMALLINT                                      | true     |
| playerId1              | Internal ID of a [player](Get-Players-(API-v4)) in out system           | BIGINT                                        | true     |
| playerId2              | Internal ID of a [player](Get-Players-(API-v4)) in out system           | BIGINT                                        | true     |

## URL example

`https://api-lv.oddsmarket.org/v4/avg_value?apiKey=YOUR_API_KEY&averageLineBookmakerId=200&eventId=389660202&marketAndBetTypeId=1&marketAndBetTypeParam=0.0&periodIdentifier=-1&playerId1=0&playerId2=0`

## Response example

### Success
```json
{
  "status": "SUCCESS",
  "odds": 1.657143
}
```

### Failure
```json
{
  "status": "OUTCOME_NOT_FOUND"
}
```

## Response schema

| Field  | Description                              | [Type](https://mariadb.com/kb/en/data-types/) |
|--------|------------------------------------------|-----------------------------------------------|
| status | [Query status code](#query-status-codes) | VARCHAR                                       |
| odds   | Odds (price)                             | FLOAT                                         |

## Query status codes

| Code                                                 | Description                                                      |
|------------------------------------------------------|------------------------------------------------------------------|
| SUCCESS                                              | OK                                                               |
| FAILURE                                              | Internal server error                                            |
| INVALID_BOOKMAKER_ID                                 | Specified bookmaker id is not an average line bookmaker          |
| EVENT_ID_NOT_FOUND                                   | Event not found                                                  |
| BOOKMAKER_HAS_NO_BOOKMAKER_EVENTS_LINKED_TO_EVENT_ID | Average line bookmaker has no linked events to the event id      |
| OUTCOME_NOT_FOUND                                    | Average line bookmaker has no outcomes with the specified params |
