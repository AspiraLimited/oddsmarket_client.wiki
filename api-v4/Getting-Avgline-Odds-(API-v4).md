The endpoint allows you to get odds from specified Avgline for a specific event and outcome.

## Request URLs

* Live: `GET https://api-lv.oddsmarket.org/v4/avg_value`
* Prematch: `GET https://api-pr.oddsmarket.org/v4/avg_value`

Responses are gzip-compressed: send the `Accept-Encoding: gzip` header and decompress the response body, see [HTTP compression (gzip)](HTTP-compression-(API-v4)).

## Request parameters

| Parameter              | Description                                                             | [Type](https://mariadb.com/kb/en/data-types/) | Required |
|------------------------|-------------------------------------------------------------------------|-----------------------------------------------|----------|
| apiKey                 | Your secret oddsmarket API key                                          | VARCHAR                                       | true     |
| averageLineBookmakerId | Average Line [Bookmaker ID](Get-Bookmakers-(API-v4))                    | SMALLINT                                      | true     |
| eventId                | Internal ID of a sports event in our system                             | BIGINT                                        | true     |
| marketAndBetTypeId     | Internal ID of an [outcome type](Get-Outcome-Types-(API-v4))            | SMALLINT                                      | true     |
| marketAndBetTypeParam  | Parameter value for some outcome types (such as handicaps, totals, etc) | FLOAT                                         | true     |
| periodIdentifier       | [Period identifier](Get-Period-Name-(API-v4))                           | SMALLINT                                      | true     |
| playerId1              | Internal ID of a [player](Get-Players-(API-v4)) in our system           | INT                                        | true     |
| playerId2              | Internal ID of a [player](Get-Players-(API-v4)) in our system           | INT                                        | true     |

## URL example

`https://api-lv.oddsmarket.org/v4/avg_value?apiKey=YOUR_API_KEY&averageLineBookmakerId=200&eventId=389660202&marketAndBetTypeId=1&marketAndBetTypeParam=0.0&periodIdentifier=-1&playerId1=0&playerId2=0`

## Response example

### Success

```json
{
  "status": "SUCCESS",
  "odds": 1.657143,
  "trace": {
    "10": {
      "weight": 1.0,
      "odds": 1.657143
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

| Field  | Description                                                                      | [Type](https://mariadb.com/kb/en/data-types/)                |
|--------|----------------------------------------------------------------------------------|--------------------------------------------------------------|
| status | [Query status code](#query-status-codes)                                         | VARCHAR                                                      |
| odds   | Odds (price)                                                                     | FLOAT                                                        |
| trace  | List of bookmakers who took a part in the formation AvgLine with weight and odds | Map from SMALLINT bookmakerId to [Trace value](#Trace-value) |

### Trace value

| Field  | Description                               | [Type](https://mariadb.com/kb/en/data-types/) |
|--------|-------------------------------------------|-----------------------------------------------|
| weight | Bookmaker weight in the formation AvgLine | FLOAT                                         |
| odds   | Bookmaker odds in the formation AvgLine   | FLOAT                                         |

## Query status codes

| Code                                                 | Description                                                      |
|------------------------------------------------------|------------------------------------------------------------------|
| SUCCESS                                              | OK                                                               |
| FAILURE                                              | Internal server error                                            |
| INVALID_BOOKMAKER_ID                                 | Specified bookmaker id is not an average line bookmaker          |
| EVENT_ID_NOT_FOUND                                   | Event not found                                                  |
| BOOKMAKER_HAS_NO_BOOKMAKER_EVENTS_LINKED_TO_EVENT_ID | Average line bookmaker has no linked events to the event id      |
| OUTCOME_NOT_FOUND                                    | Average line bookmaker has no outcomes with the specified params |
