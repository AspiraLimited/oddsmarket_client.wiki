This is the main dictionary that should be used to map data from BookmakerEvent and Odd objects in websocket feed.

REST API endpoint: `https://api-mst.oddsmarket.org/v1/market_and_bet_types`

The response is an array of MarketsAndBetType objects. See the example below:

```
[
    {
        "id":"1",
        "title":"ML-ML1",
        "marketId":"5",
        "betTypeId":"1",
        "swapId":"2",
        "marketDeprecated": false
    },
    ...
]
```

| Name             | Description                                                                                                                                                                                                                                                                                                                                                                                                         | [Type](https://mariadb.com/kb/en/data-types/) | Example |
|------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|---------|
| id               | ID of an outcome type in our system                                                                                                                                                                                                                                                                                                                                                                                 | SMALLINT                                      | 1       |
| title            | Name of an outcome type in our system                                                                                                                                                                                                                                                                                                                                                                               | VARCHAR                                       | ML-ML1  |
| marketId         | [ID of a market in our system](Get-Markets-(API-v3))                                                                                                                                                                                                                                                                                                                                                                | SMALLINT                                      | 5       |
| betTypeId        | [ID of a bet type in our system](Get-Outcome-Types-(API-v3))                                                                                                                                                                                                                                                                                                                                                        | SMALLINT                                      | 1       |
| swapId           | A reference to another MarketsAndBetType object that should be found by MarketsAndBetType.id property that should be used in case the teams are swapped in the event. Check swapTeams=true in the BookmakerEvent object in the WebSocket feed. Ignore this field if BookmakerEvent.swapTeams=false. Can also be NULL if "draw", for example.                                                                        | SMALLINT                                      | 2       |
| marketDeprecated | This is not a property of the MarketsAndBetType itself. It repeats the `deprecated` flag of the market this MarketsAndBetType belongs to, i.e. of the market referenced by its marketId. See [Get Markets](Get-Markets-(API-v3)). A deprecated market is no longer in use, so no new odds will be published for it, but it is kept in the dictionaries so that historical odds referencing it can still be decoded. | BOOLEAN                                       | false   |

*We recommend updating this dictionary every hour to keep it up to date.
