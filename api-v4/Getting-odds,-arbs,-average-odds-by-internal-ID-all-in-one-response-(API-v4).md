The endpoint allows you to get odds, arbs, average odds from specified bookies for a specific event and outcome
identified by `eventId` and outcome (uniquely identified by `marketAndBetTypeId`, `marketAndBetTypeParam`, `periodIdentifier`, `playerId1`, `playerId2`). Both eventId and outcome-related identifiers belongs to our system (our internal IDs).

## Request URLs

* Live: `GET https://api-lv.oddsmarket.org/v4/all_outcome_info`
* Prematch: `GET https://api-pr.oddsmarket.org/v4/all_outcome_info`

Responses are gzip-compressed: send the `Accept-Encoding: gzip` header and decompress the response body, see [HTTP compression (gzip)](HTTP-compression-(API-v4)).

## Request parameters

| Parameter | Description | [Type](https://mariadb.com/kb/en/data-types/) | Required |
| --------- | ----------- | --------------------------------------------- | -------- |
| apiKey | Your secret oddsmarket API key | VARCHAR | true |
| bookmakerIds | Comma-separated list of Bookmaker IDs](Get-Bookmakers-(API-v4)) | SMALLINT[] | true |
| eventId | Internal ID of a sports event in our system | BIGINT | true |
| marketAndBetTypeId | Internal ID of an [outcome type](Get-Outcome-Types-(API-v4)) | SMALLINT  | true |
| marketAndBetTypeParam | Parameter value for some outcome types (such as handicaps, totals, etc) | FLOAT                                     | true     |
| periodIdentifier       | [Period identifier](Get-Period-Name-(API-v4))                           | SMALLINT                                      | true     |
| playerId1              | Internal ID of a [player](Get-Players-(API-v4)) in our system. May be non-zero in player-props outcomes. Submit 0 if outcome is NOT player-props.          | INT                                        | true     |
| playerId2              | Internal ID of a [player](Get-Players-(API-v4)) in our system. May be non-zero in player-props outcomes. Submit 0 if outcome is NOT player-props.           | INT                                        | true     |
| | <p align="center">**Arbs**</p> | |
| myOdds                 | The odds of the bookmaker for calculating arb percent                                                                                                                                                                            | FLOAT                                         | false    |
|                        | <p align="center">**AvgLine**</p>                                                                                                                                                                                                |                                               |          |
| bookmakerWeightById    | Comma-separated list of [Bookmaker IDs](Get-Bookmakers-(API-v4)) and the weight of the bookmaker in forming the AvgLine. If you do not want the bookmaker to participate in the formation of AvgLine, set the weight (bk_id : 0). Example: `...&bookmakerWeightById=4:4.5,5:3,11:8&...` | VARCHAR[]                                     | false    |
| minBookmakerMargin     | Min bookmaker margin for calculating average line (% increase, default 0)                                                                                                                                                        | FLOAT                                         | false    |
| maxBookmakerMargin     | Max bookmaker margin for calculating average line (% increase, default 0.15)                                                                                                                                                     | FLOAT                                         | false    |

## URL example

https://api-lv.oddsmarket.org/v4/all_outcome_info?apiKey=YourSecretApiKey&bookmakerIds=15,21&eventId=70069214&periodIdentifier=0&marketAndBetTypeId=1&marketAndBetTypeParam=0&playerId1=0&playerId2=0

## Response example

### Success

```json
{
    "status": "SUCCESS",
    "responseData": {
        "bookmakers": {
            "15": {
                "odds": {
                    "outcomeSpec": {
                        "marketAndBetTypeId": 1,
                        "marketAndBetTypeParam": 0.0,
                        "periodIdentifier": 0,
                        "playerId1": 0,
                        "playerId2": 0
                    },
                    "odds": 4.13,
                    "lastScannedAt": 1742809701927,
                    "oddsLastModifiedAt": 1742809689927
                },
                "oddsOpposite": {
                    "outcomeSpec": {
                        "marketAndBetTypeId": 2,
                        "marketAndBetTypeParam": 0.0,
                        "periodIdentifier": 0,
                        "playerId1": 0,
                        "playerId2": 0
                    },
                    "odds": 1.19,
                    "lastScannedAt": 1742809701927,
                    "oddsLastModifiedAt": 1742809689927
                },
                "oddsMultiOpposite": [
                    {
                        "outcomeSpec": {
                            "marketAndBetTypeId": 2,
                            "marketAndBetTypeParam": 0.0,
                            "periodIdentifier": 0,
                            "playerId1": 0,
                            "playerId2": 0
                        },
                        "odds": 1.19,
                        "lastScannedAt": 1742809701927,
                        "oddsLastModifiedAt": 1742809689927
                    }
                ],
                "liveScore": {
                    "scoreType": "MAIN_SCORE",
                    "score": "0:0 (3:5) 30:15",
                    "scoreLastModifiedAt": 1742809689927
                }
            },
            "21": {
                "odds": {
                    "outcomeSpec": {
                        "marketAndBetTypeId": 1,
                        "marketAndBetTypeParam": 0.0,
                        "periodIdentifier": 0,
                        "playerId1": 0,
                        "playerId2": 0
                    },
                    "odds": 3.384,
                    "lastScannedAt": 1742809701455,
                    "oddsLastModifiedAt": 1742809695455
                },
                "oddsOpposite": {
                    "outcomeSpec": {
                        "marketAndBetTypeId": 2,
                        "marketAndBetTypeParam": 0.0,
                        "periodIdentifier": 0,
                        "playerId1": 0,
                        "playerId2": 0
                    },
                    "odds": 1.29,
                    "lastScannedAt": 1742809701455,
                    "oddsLastModifiedAt": 1742809695455
                },
                "oddsMultiOpposite": [
                    {
                        "outcomeSpec": {
                            "marketAndBetTypeId": 2,
                            "marketAndBetTypeParam": 0.0,
                            "periodIdentifier": 0,
                            "playerId1": 0,
                            "playerId2": 0
                        },
                        "odds": 1.29,
                        "lastScannedAt": 1742809701455,
                        "oddsLastModifiedAt": 1742809695455
                    }
                ],
                "liveScore": {
                    "scoreType": "MAIN_SCORE",
                    "score": "0:0 (3:5) 30:15",
                    "scoreLastModifiedAt": 1742809695455
                },
                "matchStatus": "LIVE"
            }
        }
    }
}

```

### Failure

```json
{
    "status": "SUCCESS",
    "responseData": {
        "bookmakers": {
            "15": {
                "status": "OUTCOME_NOT_FOUND"
            },
            "21": {
                "status": "OUTCOME_NOT_FOUND"
            }
        }
    }
}
```

## Response schema

| Field        | Description                              | [Type](https://mariadb.com/kb/en/data-types/) |
|--------------|------------------------------------------|-----------------------------------------------|
| status       | [Query status code](#query-status-codes) | VARCHAR                                       |
| responseData | Query result container                   | [Result object](#result-object)               |

### Result object

| Field              | Description                             | [Type](https://mariadb.com/kb/en/data-types/)                             |
|--------------------|-----------------------------------------|---------------------------------------------------------------------------|
| bookmakers         | Bookmaker results container             | Map from bookmaker ID (SMALLINT) to [Bookmaker object](#bookmaker-object) |
| avgLineCalculation | Calculated data for selected bookmakers | [AvgLine object](#avgline-object)                                         |

### Bookmaker object

| Field             | Description                                                                                                                                         | [Type](https://mariadb.com/kb/en/data-types/) |
|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|
| status            | [Result status code](#result-status-codes)                                                                                                          | VARCHAR                                       |
| odds              | Odds (price)                                                                                                                                        | [Odds object](#odds-object)                   |
| oddsOpposite      | Odds opposite                                                                                                                                       | [Odds object](#odds-object)                   |
| oddsMultiOpposite | Other outcomes for the specified market                                                                                                             | [Odds object](#odds-object)[]                 |
| arbPercent        | Value reflects the percentage of arb profit. Following formula is used for calculation: (myOdds * oddsOpposite / (myOdds + oddsOpposite) - 1) * 100 | FLOAT                                         |
| liveScore         | Live score info                                                                                                                                     | [Live score object](#live-score-object)       |
| matchStatus       | Third Party [match status](#live-match-statuses) information                                                                                        | VARCHAR                                       |

### Odds object

| Field              | Description                                 | [Type](https://mariadb.com/kb/en/data-types/) |
|--------------------|---------------------------------------------|-----------------------------------------------|
| odds               | Odds (price)                                | FLOAT                                         |
| oddsLay            | LAY odds (exchanges only)                   | FLOAT                                         |
| marketDepth        | OddsBACK liquidity (exchanges only) in USD  | FLOAT                                         |
| marketDepthLay     | OddsLAY liquidity (exchanges only) in USD   | FLOAT                                         |
| lastScannedAt      | Last scan time in milliseconds              | BIGINT                                        |
| oddsLastModifiedAt | Last odds modification time in milliseconds | BIGINT                                        |
| rawBetId           | Outcome ID in a bookmaker system            | VARCHAR                                       |
| rawBetIdLay        | LAY outcome ID in a bookmaker system        | VARCHAR                                       |

### Live score object

| Field               | Description                                                                  | [Type](https://mariadb.com/kb/en/data-types/) |
|---------------------|------------------------------------------------------------------------------|-----------------------------------------------|
| scoreType           | Type of score (NOT_APPLICABLE, MAIN_SCORE, CORNERS, RED_CARDS, YELLOW_CARDS) | VARCHAR                                       |
| score               | Current score in the match                                                   | VARCHAR                                       |
| scoreLastModifiedAt | Last score modification time in milliseconds                                 | BIGINT                                        |

### AvgLine object

| Field        | Description                                                                                                                                         | [Type](https://mariadb.com/kb/en/data-types/) |
|--------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|
| odds         | Calculated odds                                                                                                                                     | [AvgLine odds object](#avgline-odds-object)   |
| oddsOpposite | Calculated odds opposite                                                                                                                            | [AvgLine odds object](#avgline-odds-object)   |
| arbPercent   | Value reflects the percentage of arb profit. Following formula is used for calculation: (myOdds * oddsOpposite / (myOdds + oddsOpposite) - 1) * 100 | FLOAT                                         |

### AvgLine odds object

| Field                | Description                                                                  | [Type](https://mariadb.com/kb/en/data-types/) |
|----------------------|------------------------------------------------------------------------------|-----------------------------------------------|
| odds                 | Odds (price)                                                                 | FLOAT                                         |
| oddsCalculationTrace | Comma-separated list Bookmaker:Weight who took part in the formation AvgLine | VARCHAR                                       |

### Query status codes

Query status codes are errors at the query execution level in general, which explains why we will not have data for any requested bookmaker.

| Code                                                 | Description                                          |
|------------------------------------------------------|------------------------------------------------------|
| SUCCESS                                              | OK                                                   |
| EVENT_ID_NOT_FOUND                                   | There is no event with such id in our system         |
| FAILURE                                              | Internal error, try again or contact us              |

### Result status codes

Result status code is an error at the data collection level for a single bookmaker. One bookmaker may have such an error, and another may be fine.


| Code                                                 | Description                                          |
|------------------------------------------------------|------------------------------------------------------|
| SUCCESS                                              | OK                                                   |
| OUTCOME_NOT_FOUND                                    | Outcome not found                                    |
| AMBIGUOUS_OUTCOME_FOUND                              | Ambiguous outcome found                              |
| BOOKMAKER_HAS_NO_BOOKMAKER_EVENTS_LINKED_TO_EVENT_ID | Bookmaker has no bookmaker events linked to event ID |
| BOOKMAKER_EVENT_HAS_NO_ACTIVE_OUTCOMES               | Bookmaker event has no active outcomes               |

### Live match statuses

| Status      | Description                                                     |
|-------------|-----------------------------------------------------------------|
| NOT_STARTED | The event has not started yet                                   |
| LIVE        | The event is live                                               |
| SUSPENDED   | The event suspended                                             |
| PAUSED      | Timeout and other temporary pauses                              |
| BREAK       | Break in the match                                              |
| FINISHED    | The event is finished                                           |
| INTERRUPTED | The event has been interrupted                                  |
| POSTPONED   | The event has been postponed and will be played at a later date |
| CANCELLED   | The event has been cancelled                                    |
| UNKNOWN     | The event is in unknown state                                   |