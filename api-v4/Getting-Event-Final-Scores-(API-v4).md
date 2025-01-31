## Final Scores API

All requests must be authenticated using an API key in the `apiKey` query parameter. Please contact your account
manager to receive your personal API key.

We strongly recommend using gzip or deflate compression for all requests. It will reduce traffic usage and response
time. To enable compression, add `Accept-Encoding: gzip, deflate` header to your requests. Before adding this header,
make sure your HTTP client supports compression.

### Base URL

* **Live**: `https://api-lv.oddsmarket.org`
* **Prematch**: `https://api-pr.oddsmarket.org`

### URL examples

* `https://api-lv.oddsmarket.org/v4/final-scores/batch/poll?apiKey=YOUR_API_KEY`
* `https://api-pr.oddsmarket.org/v4/final-scores/batch/poll?apiKey=YOUR_API_KEY`

## Retrieve Final Scores by Event IDs (polling)

```http request
POST /v4/final-scores/batch/poll?apiKey=YOUR_API_KEY

{
  "eventIds": [69668584],
  "minEffectiveSince": 1738200544000
}
```

* Initial request should not include `minEffectiveSince` parameter or must be set to `0`.
* Use the `effectiveSince` value from the last response as `minEffectiveSince` in the subsequent request.
* We recommend polling updates for **24 hours** after the event start time to ensure all updates are received.

| Field             | Description                                                | [Type](https://mariadb.com/kb/en/data-types/) | Required |
|-------------------|------------------------------------------------------------|-----------------------------------------------|----------|
| eventIds          | List of event IDs (maximum: 10,000 per request)            | BIGINT[]                                      | Yes      |
| minEffectiveSince | Filter by effective since value (milliseconds since epoch) | BIGINT                                        | No       |

### Response

```json
{
  "finalScores": {
    "69668584": [
      {
        "scoreType": "MAIN",
        "periodIdentifier": 0,
        "homeScore": 2,
        "awayScore": 0,
        "effectiveSince": 1738200544000
      },
      {
        "scoreType": "CORNERS",
        "periodIdentifier": 1,
        "homeScore": null,
        "awayScore": null,
        "effectiveSince": 1738200544000
      }
    ]
  },
  "effectiveSince": 1738200544000
}
```

| Field          | Description                                                            | [Type](https://mariadb.com/kb/en/data-types/)             |
|----------------|------------------------------------------------------------------------|-----------------------------------------------------------|
| finalScores    | Map of event ID to list of [EventFinalScore](#EventFinalScore) objects | Map from BIGINT to [EventFinalScore](#EventFinalStatus)[] |
| effectiveSince | Timestamp of the last effective update (milliseconds since epoch)      | BIGINT                                                    |

### EventFinalScore

| Field            | Description                                                          | [Type](https://mariadb.com/kb/en/data-types/) | Optional |
|------------------|----------------------------------------------------------------------|-----------------------------------------------|----------|
| scoreType        | Type of score (MAIN, CORNERS, etc.)                                  | [ScoreType](#ScoreType)                       | No       |
| periodIdentifier | [Period identifier](Get-Period-Name-(API-v4))                        | SMALLINT                                      | No       |
| homeScore        | Score of the home team                                               | SMALLINT or NULL                              | Yes      |
| awayScore        | Score of the away team                                               | SMALLINT or NULL                              | Yes      |
| effectiveSince   | Timestamp when the score was last updated (milliseconds since epoch) | BIGINT                                        | No       |

**Important notes:**

* You can use `eventId` + `scoreType` + `periodIdentifier` as a unique key for the final score.
* Each response contains only one score per unique key.
* If a score is updated, the new score will be returned in the next response with the same key.
* If a score is deleted, the score will be returned with `homeScore` and `awayScore` set to `null` in the next
  response.

### ScoreType

| Type            | Description                  |
|-----------------|------------------------------|
| MAIN            | Main score                   |
| CORNERS         | Corners score                |
| YELLOW_CARDS    | Yellow cards score           |
| RED_CARDS       | Red cards score              |
| PENALTY         | Penalty score                |
| SUBSTITUTION    | Substitution score           |
| SHOTS_ON_GOAL   | Shots on goal score          |
| FOULS           | Fouls score                  |
| OFFSIDE         | Offside score                |
| BALL_POSSESSION | Ball possession score        |
| CARDS           | Cards score                  |
| BOOKING_POINTS  | Booking points score         |
| ACE             | Ace score                    |
| DOUBLE_FAULT    | Double fault score           |
| FIRST_SERVE_PCT | First serve percentage score |
| THREE_POINTS    | Three points score           |
| REBOUNDS        | Rebounds score               |
| ASSISTS         | Assists score                |
| KILLS           | Kills score                  |
| BARONS          | Barons score                 |
| INHIBITORS      | Inhibitors score             |
| DRAGONS         | Dragons score                |
| TOWERS          | Towers score                 |
| ROSHANS         | Roshans score                |
| BARRACKS        | Barracks score               |
| TOUCHDOWN       | Touchdown score              |
| FIELD_GOALS     | Field goals score            |
| HITS            | Hits score                   |
| ERRORS          | Errors score                 |
| SIXES           | Sixes score                  |
| FOURS           | Fours score                  |
| THROW_INS       | Throw ins score              |
| TOSS            | Toss score                   |
| WICKETS         | Wickets score                |
