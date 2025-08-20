This is the main dictionary that should be used to map data from BookmakerEvent and Outcome objects in websocket feed.

REST API endpoint: `https://api-mst.oddsmarket.org/v4/market_and_bet_types`

The response is an array of MarketAndBetType objects. See the example below:


```
[
    {
        "id":"1",
        "title":"ML-ML1",
        "marketId":"5",
        "betTypeId":"1",
        "swapId":"2"
    },
    ...
]
```
| Name  | Description      | [Type](https://mariadb.com/kb/en/data-types/) | Example |
|----------|---------|---------------------|---|
| id       | ID of a MarketAndBetType in our system      | SMALLINT          | 1           |
| title    | Name of a MarketAndBetType in our system    | VARCHAR           | ML-ML1      |
| marketId | [ID of a market in our system](Get-Markets-(API-v4))             | SMALLINT          | 5           |
| betTypeId | [ID of a bet type in our system](Get-Outcome-Types-(API-v4))           | SMALLINT          | 1           |
| swapId   | A reference to another MarketAndBetType object that should be found by MarketAndBetType.id property that should be used in case the teams are swapped in the event. Check swapTeams=true in the BookmakerEvent object in the WebSocket feed. Ignore this field if BookmakerEvent.swapTeams=false. Can also be NULL if outcome is "draw", for example. It's used for the case when bookmaker's feed has different teams order (home and away are swapped). We convert bookmaker's outcomes as BK would list teams in same order as in our system Event object. swapId may be used to restore orginal bookmaker's outcome - it points to MarketAndBetType id that match the reverse teams order. | SMALLINT          | 2           |

*We recommend updating this dictionary every hour to keep it up to date.
