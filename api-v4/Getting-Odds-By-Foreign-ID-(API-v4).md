The endpoint allows you to get odds from specified bookies for a specific event and outcome
identified by eventId and outcomeId of specific bookmaker.

## Request URLs

* Live: `GET https://api-lv.oddsmarket.org/v4/same_bets_by_foreign_betid`
* Prematch: `GET https://api-pr.oddsmarket.org/v4/same_bets_by_foreign_betid`

Responses are gzip-compressed: send the `Accept-Encoding: gzip` header and decompress the response body, see [HTTP compression (gzip)](HTTP-compression-(API-v4)).

## Request parameters

| Parameter              | Description                                                                     | [Type](https://mariadb.com/kb/en/data-types/) | Required |
|------------------------|---------------------------------------------------------------------------------|-----------------------------------------------|----------|
| apiKey                 | Your secret oddsmarket API key                                                  | VARCHAR                                       | true     |
| bookmakerIds           | Comma separated list of [Bookmaker IDs](Get-Bookmakers-(API-v4))                | SMALLINT[]                                    | true     |
| rawIdOriginBookmakerId | [Bookmaker ID](Get-Bookmakers-(API-v4)) which is origin of rawEventId, rawBetId | SMALLINT                                      | true     |
| rawEventId             | Event ID at the IDs origin bookmaker                                            | VARCHAR                                       | true     |
| rawBetId               | Outcome ID at the IDs origin bookmaker                                          | VARCHAR                                       | true     |
| side                   | Must be BACK (default) or LAY                                                   | VARCHAR                                       | false    |

## URL example

`https://api-lv.oddsmarket.org/v4/same_bets_by_foreign_betid?apiKey=YOUR_API_KEY&bookmakerIds=2,3&rawIdOriginBookmakerId=1&rawEventId=E130&rawBetId=B2302&side=BACK`

## Response example

### Success
```json
{
  "status": "SUCCESS",
  "responseData": {
    "2": {
      "odds": 1.57,
      "marketDepth": 20.23,
      "lastScannedAt": 1680193208013,
      "oddsLastModifiedAt": 1680171840418
    },
    "3": {
      "status": "OUTCOME_NOT_FOUND"
    }
  }
}
```

### Failure
```json
{
  "status": "OUTCOME_NOT_FOUND"
}
```

## Response schema

| Field        | Description                              | [Type](https://mariadb.com/kb/en/data-types/)                       |
|--------------|------------------------------------------|---------------------------------------------------------------------|
| status       | [Query status code](#query-status-codes) | VARCHAR                                                             |
| responseData | Query results container                  | Map from bookmaker ID (SMALLINT) to [Result object](#result-object) |

### Result object

| Field              | Description                                 | [Type](https://mariadb.com/kb/en/data-types/) |
|--------------------|---------------------------------------------|-----------------------------------------------|
| status             | [Result status code](#result-status-codes)  | VARCHAR                                       |
| odds               | Odds (price)                                | FLOAT                                         |
| marketDepth        | Amount of best bid/ask position on exchange | FLOAT                                         |
| lastScannedAt      | Last scan time in milliseconds              | BIGINT                                        |
| oddsLastModifiedAt | Last odds modification time in milliseconds | BIGINT                                        |

### Query status codes

| Code                                                 | Description                                         |
|------------------------------------------------------|-----------------------------------------------------|
| SUCCESS                                              | OK                                                  |
| FAILURE                                              | Internal server error                               |
| BOOKMAKER_EVENT_NOT_FOUND                            | Event not found by specified rawEventId             |
| EVENT_ID_NOT_FOUND                                   | Bookmaker event is not linked to our internal event |
| OUTCOME_NOT_FOUND                                    | Outcome not found by specified rawBetId             |
| AMBIGUOUS_OUTCOME_FOUND                              | Ambiguous outcome found by specified rawBetId       |
| BOOKMAKER_EVENT_HAS_NO_ACTIVE_OUTCOMES               | Bookmaker event (identified by `rawEventId`) has no active outcomes|

### Result status codes

| Code                                                 | Description                                          |
|------------------------------------------------------|------------------------------------------------------|
| SUCCESS                                              | OK                                                   |
| OUTCOME_NOT_FOUND                                    | Outcome not found                                    |
| AMBIGUOUS_OUTCOME_FOUND                              | Ambiguous outcome found                              |
| BOOKMAKER_HAS_NO_BOOKMAKER_EVENTS_LINKED_TO_EVENT_ID | Bookmaker has no bookmaker events linked to event ID |
| BOOKMAKER_EVENT_HAS_NO_ACTIVE_OUTCOMES               | Bookmaker event (identified by `rawEventId`) has no active outcomes|
