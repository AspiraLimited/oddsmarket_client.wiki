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

| Type                     | Description                                                                                                                                                                              |
|--------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| MAIN                     | Main match score                                                                                                                                                                         |
| CORNERS                  | Number of corner kicks                                                                                                                                                                   |
| YELLOW_CARDS             | Yellow cards count, second yellow excluded                                                                                                                                               |
| RED_CARDS                | Red cards count                                                                                                                                                                          |
| PENALTY                  | Number of penalties awarded during match (periodIdentifier = 0) or extra time (periodIdentifier = -4). Penalties used to decide winner go to ScoreType = MAIN with periodIdentifier = -5 |
| SUBSTITUTION             | Player substitutions made                                                                                                                                                                |
| SHOTS_ON_GOAL            | Shots on target count                                                                                                                                                                    |
| FOULS                    | Committed fouls                                                                                                                                                                          |
| OFFSIDE                  | Offside calls count                                                                                                                                                                      |
| BALL_POSSESSION          | Ball possession percentage                                                                                                                                                               |
| CARDS                    | YC = 1 pt, RC = 2 pts, second YC excluded                                                                                                                                                |
| BOOKING_POINTS           | YC = 10 pts, RC = 25 pts, second YC not counted twice                                                                                                                                    |
| ACE                      | Aces served                                                                                                                                                                              |
| DOUBLE_FAULT             | Double faults committed                                                                                                                                                                  |
| FIRST_SERVE_PCT          | First serve percentage                                                                                                                                                                   |
| THREE_POINTS             | Three-point shots made                                                                                                                                                                   |
| REBOUNDS                 | Total rebounds made                                                                                                                                                                      |
| ASSISTS                  | Assists recorded                                                                                                                                                                         |
| KILLS                    | Enemy eliminations                                                                                                                                                                       |
| BARONS                   | Number of Barons killed                                                                                                                                                                  |
| INHIBITORS               | Inhibitors destroyed                                                                                                                                                                     |
| DRAGONS                  | Number of Dragons killed                                                                                                                                                                 |
| TOWERS                   | Towers destroyed                                                                                                                                                                         |
| ROSHANS                  | Number of Roshans killed                                                                                                                                                                 |
| BARRACKS                 | Barracks destroyed                                                                                                                                                                       |
| TOUCHDOWN                | Touchdowns scored                                                                                                                                                                        |
| FIELD_GOALS              | Field goals scored                                                                                                                                                                       |
| HITS                     | Hits made                                                                                                                                                                                |
| ERRORS                   | Count of mistakes                                                                                                                                                                        |
| SIXES                    | Deliveries hit for six runs                                                                                                                                                              |
| FOURS                    | Deliveries hit for four runs                                                                                                                                                             |
| THROW_INS                | Throw-ins taken                                                                                                                                                                          |
| TOSS                     | Toss result                                                                                                                                                                              |
| WICKETS                  | Wickets lost                                                                                                                                                                             |
| TO_QUALIFY               | Qualified to next round                                                                                                                                                                  |
| SHOTS_ALL                | All shots made                                                                                                                                                                           |
| SAVES                    | Goalkeeper saves count                                                                                                                                                                   |
| PASSES_COMPLETED         | Completed passes count                                                                                                                                                                   |
| BLOCK_SHOTS              | Blocked shots count                                                                                                                                                                      |
| TURNOVERS                | Turnovers count                                                                                                                                                                          |
| BLOCKS                   | Number of blocks made                                                                                                                                                                    ||
| STEALS                   | Number of steals made                                                                                                                                                                    |
| DURATION                 | Map or game duration (minutes)                                                                                                                                                           |
| TRIES                    | Tries scored                                                                                                                                                                             |
| HITS_SINGLE              | Singles hit count (1B)                                                                                                                                                                   |
| HITS_DOUBLE              | Doubles hit count (2B)                                                                                                                                                                   |
| HITS_TRIPLE              | Triples hit count (3B)                                                                                                                                                                   |
| HOMERUN                  | Home runs scored (HR)                                                                                                                                                                    |
| TOTAL_BASES              | Total bases count (TB)                                                                                                                                                                   |
| STOLEN_BASES             | Stolen bases count (SB)                                                                                                                                                                  |
| WALKS                    | Walks count                                                                                                                                                                              |
| WALKS_ALLOWED            | Walks allowed count                                                                                                                                                                      |
| STRIKEOUTS               | Strikeouts count (SO)                                                                                                                                                                    |
| STRIKEOUTS_PITCHED       | Strikeouts pitched count (K)                                                                                                                                                             |
| EARNED_RUNS              | Earned runs count (ER)                                                                                                                                                                   |
| HITS_ALLOWED             | Hits allowed count                                                                                                                                                                       |
| OUTS                     | Outs count                                                                                                                                                                               |
| RBI                      | RBIs (Runs batted in) count                                                                                                                                                              |
| HITS_RUNS_RBI            | Hits, runs, RBIs total                                                                                                                                                                   |
| PASSING_TD               | Passing touchdowns count                                                                                                                                                                 |
| RUSHING_TD               | Rushing touchdowns count                                                                                                                                                                 |
| RECEIVING_TD             | Receiving touchdowns count                                                                                                                                                               |
| PASSING_YARDS            | Passing yards gained                                                                                                                                                                     |
| RUSHING_YARDS            | Rushing yards gained                                                                                                                                                                     |
| RECEIVING_YARDS          | Receiving yards gained                                                                                                                                                                   |
| RECEPTIONS               | Receptions count (catches)                                                                                                                                                               |
| PASSING_ATTEMPTS         | Passing attempts count                                                                                                                                                                   |
| PASSING_COMPLETIONS      | Completed passes count                                                                                                                                                                   |
| RUSHING_ATTEMPTS         | Rushing attempts count                                                                                                                                                                   |
| INTERCEPTIONS_THROWN     | Interceptions thrown count                                                                                                                                                               |
| INTERCEPTIONS_DEFENSIVE  | Defensive interceptions count                                                                                                                                                            |
| RECEIVING_RUSHING_YARDS  | Receiving + rushing yards total                                                                                                                                                          |
| RUSHING_PASSING_YARDS    | Rushing + passing yards total                                                                                                                                                            |
| PASSING_COMPLETION_YARDS | Yards from completed passes                                                                                                                                                              |
| RECEPTION_YARDS          | Yards gained per reception                                                                                                                                                               |
| TACKLES                  | Tackles count                                                                                                                                                                            |
| DEFENSIVE_ASSISTS        | Defensive assists count                                                                                                                                                                  |
| TACKLES_ASSISTS          | Tackles + assists count                                                                                                                                                                  |
| KICKING                  | Kicking points count (FG + PAT)                                                                                                                                                          |
| SACKS                    | Quarterback sacks count                                                                                                                                                                  |
| TOUCHDOWN_YARDS          | Touchdown yards distance                                                                                                                                                                 |
| FIELD_GOALS_YARDS        | Field goal yards distance                                                                                                                                                                |
| PUNTS                    | Punts count                                                                                                                                                                              |
| DOWNS                    | Downs achieved count                                                                                                                                                                     |
