## Settlements API

All requests must be authenticated using an API key in the `apiKey` query parameter. Please contact your account
manager to receive your personal API key.

We strongly recommend using gzip or deflate compression for all requests. It will reduce traffic usage and response
time. To enable compression, add `Accept-Encoding: gzip, deflate` header to your requests. Before adding this header,
make sure your HTTP client supports compression.

### Base URL

* **Live**: `https://api-lv.oddsmarket.org`
* **Prematch**: `https://api-pr.oddsmarket.org`

### URL examples

* `https://api-lv.oddsmarket.org/v4/settlements/events/123456/poll?apiKey=YOUR_API_KEY`
* `https://api-pr.oddsmarket.org/v4/settlements/events/123456/poll?apiKey=YOUR_API_KEY`

## Event settlements (polling)

```http request
GET /v4/settlements/events/{eventId}/poll?apiKey=YOUR_API_KEY&minEffectiveSince=1710348713000
```

| Parameter         | Description                                                | [Type](https://mariadb.com/kb/en/data-types/) | Required |
|-------------------|------------------------------------------------------------|-----------------------------------------------|----------|
| eventId           | Event ID in our system                                     | BIGINT                                        | Yes      |
| minEffectiveSince | Filter by effective since value (milliseconds since epoch) | BIGINT                                        | No       |

* Initial request should not include `minEffectiveSince` parameter or must be set to `0`.
* Recommended `minEffectiveSince` parameter value formula: `{effectiveSince from last response} - 30000`. **30 seconds
  overlap** with previous response's data is required to ensure changes being saved at the moment of data selection from
  database are included in either result. Your code must tolerate processing duplicate settlement objects which will be
  returned in subsequent responses.
* We recommend polling updates for **24 hours** after the event finish time to ensure all updates are received.
* Recommended minimum polling period:
    * once per minute while match is live
    * each 5 minutes during one hour after match finish
    * once per hour during next 24 hours after match is finished
* This endpoint has rate limits. If you need to poll a large set of events/outcomes you have to use **batch query** (see
  next section).

### Response

```json lines
{
  "settlements": [
    {
      "outcomeSpec": {
        "marketAndBetTypeId": 1,
        "marketAndBetTypeParam": 0.0,
        "periodIdentifier": 1,
        "playerId1": 0,
        "playerId2": 0
      },
      "settlementResult": "LOSE",
      "effectiveSince": 1710348713000,
      "settlementType": "FINAL",
      "score": "1:0 (0:0, 1:0)",
      "scoreType": "MAIN"
    }
  ],
  "eventFinalStatus": {
    "status": "FINISHED",
    "effectiveSince": 1710348713000
  },
  "effectiveSince": 1710348713000
}
```

| Field            | Description                                                                                                             | [Type](https://mariadb.com/kb/en/data-types/)                                                                    |
|------------------|-------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| settlements      | List of [EventOutcomeSettlement](#EventOutcomeSettlement) objects                                                       | [EventOutcomeSettlement](#OutcomeSpec)[]                                                                         |
| eventFinalStatus | [EventFinalStatus](/AspiraLimited/oddsmarket_client/wiki/Getting-Event-Final-Statuses-(API-v4)#eventfinalstatus) object | [EventFinalStatus](/AspiraLimited/oddsmarket_client/wiki/Getting-Event-Final-Statuses-(API-v4)#eventfinalstatus) |
| effectiveSince   | Position to continue polling from (milliseconds since epoch), may be later than any returned settlement                 | BIGINT                                                                                                           |

## Event settlements (batch query)

```http request
POST /v4/settlements/batch/query?apiKey=YOUR_API

{
    "outcomeSpecsByEventId": {
        "61276150": [
            {
                "marketAndBetTypeId": 1,
                "marketAndBetTypeParam": 0.0,
                "periodIdentifier": 1,
                "playerId1": 0,
                "playerId2": 0
            }
        ]
    }
}
```

| Field                 | Description                                                                                                          | [Type](https://mariadb.com/kb/en/data-types/)    | Required |
|-----------------------|----------------------------------------------------------------------------------------------------------------------|--------------------------------------------------|----------|
| outcomeSpecsByEventId | Map from event ID to list of outcome specifications. Max 10000 events per request and 10000 outcome specs per event. | Map from BIGINT to [OutcomeSpec](#OutcomeSpec)[] | Yes      |

### Response

```json lines
{
  "61276150": [
    {
      "outcomeSpec": {
        "marketAndBetTypeId": 1,
        "marketAndBetTypeParam": 0.0,
        "periodIdentifier": 1,
        "playerId1": 0,
        "playerId2": 0
      },
      "settlementResult": "LOSE",
      "effectiveSince": 1710348713000,
      "settlementType": "FINAL",
      "score": "1:0 (0:0, 1:0)",
      "scoreType": "MAIN",
      "finalStatus": "FINISHED"
    }
  ]
}
```

Root object is a map from event ID to list of [EventOutcomeSettlement](#EventOutcomeSettlement) objects.

## Types

### EventOutcomeSettlement

| Field            | Description                                                               | [Type](https://mariadb.com/kb/en/data-types/)                                                                    | Optional |
|------------------|---------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|----------|
| outcomeSpec      | Outcome specification                                                     | [OutcomeSpec](#OutcomeSpec)                                                                                      | No       |
| settlementResult | Settlement result                                                         | [SettlementResult](#SettlementResult)                                                                            | No       |
| effectiveSince   | Timestamp when the settlement was last updated (milliseconds since epoch) | BIGINT                                                                                                           | No       |
| settlementType   | Either `LIVE` or `FINAL`                                                  | VARCHAR                                                                                                          | No       |
| score            | Score of the event used for settlement                                    | VARCHAR                                                                                                          | Yes      |
| scoreType        | Type of score (MAIN, CORNERS, etc.)                                       | [ScoreType](Getting-Event-Final-Scores-(API-v4)#ScoreType)                                                       | Yes      |
| finalStatus      | Event final status                                                        | [EventFinalStatus](/AspiraLimited/oddsmarket_client/wiki/Getting-Event-Final-Statuses-(API-v4)#eventfinalstatus) | Yes      |

### OutcomeSpec

| Name                  | Description                                                                                                    | [Type](https://mariadb.com/kb/en/data-types/) |
|-----------------------|----------------------------------------------------------------------------------------------------------------|-----------------------------------------------|
| marketAndBetTypeId    | ID of [MarketAndBetType](MarketAndBetType-dictionary-(API-v4))                                                 | SMALLINT                                      |
| marketAndBetTypeParam | [Parameter value](MarketAndBetType-parameter-(API-v4)) for some outcome types (such as handicaps, totals, etc) | FLOAT                                         |
| periodIdentifier      | [Period identifier](Get-Period-Name-(API-v4))                                                                  | SMALLINT                                      |
| playerId1             | Internal ID of a [player](Get-Players-(API-v4)) in our system                                                  | INT                                           |
| playerId2             | Internal ID of a [player](Get-Players-(API-v4)) in our system                                                  | INT                                           |

### SettlementResult

| Name               | Description                                                                                                                                            |
|--------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| UNKNOWN            | Outcome result is unknown (reserved for future use)                                                                                                    |
| PENDING            | Outcome result is not yet available (reserved for future use)                                                                                          |
| UNSUPPORTED_MARKET | Market is not supported                                                                                                                                |
| WIN                | Win                                                                                                                                                    |
| LOSE               | Lose                                                                                                                                                   |
| DRAW               | The outcome of the event ended in a tie, resulting in neither a win nor a loss for the bet.                                                            |
| HALF_WIN           | The bet partially won, usually applied in Asian handicap betting, resulting in a return that is more than the original stake but less than a full win. |
| HALF_LOSE          | The bet partially lost, often related to Asian handicap betting, resulting in a return that is less than the original stake but not a total loss.      |
