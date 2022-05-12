This is the main dictionary that should be used to map data from bookmakerEvent and Odd objects in WebSocket feed.

REST API endpoint: `https://api-mst.oddsmarket.org/v1/market_and_bet_types`

MarketsAndBetType object example:

    {
        "id":"1",
        "title":"ML-ML1",
        "marketId":"5",
        "betTypeId":"1",
        "swapId":"2"
    }


| *Name*    | *Description*                                                                                                                                                                                                                                                                                                                                | [*Type*](https://mariadb.com/kb/en/data-types/) | *Example* |
|-----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------|-----------|
| id        | ID of an outcome type in our system                                                                                                                                                                                                                                                                                                          | SMALLINT                                        | 1         |
| title     | Name of an outcome type in our system                                                                                                                                                                                                                                                                                                        | VARCHAR                                         | ML-ML1    |
| marketId  | ID of a market in our system                                                                                                                                                                                                                                                                                                                 | SMALLINT                                        | 5         |
| betTypeId | ID of a bet type in our system                                                                                                                                                                                                                                                                                                               | SMALLINT                                        | 1         |
| swapId    | A reference to another marketsAndBetType object that should be found by marketsAndBetType.id property that should be used in case the teams are swapped in the event. Check swapTeams=true in the bookmakerEvent object in the WebSocket feed. Ignore this field if bookmakerEvent.swapTeams=false. Can also be NULL if "draw", for example. | SMALLINT                                        | 2         |

*We recommend updating this library every hour to keep it up to date.