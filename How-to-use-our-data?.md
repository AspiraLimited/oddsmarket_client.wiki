The most common use case for Odds Market data is to receive real-time odds updates on the events you are interested in.

Below is the best way to start getting the data you need:

<b>Step 1</b>

First, you should download the main library marketsAndBetTypes that you will be using to map the most common fields. You should send REST request to the following URL at the start of your application: https://api-mst.oddsmarket.org/v1/market_and_bet_types.

In the response you will get the following list of properties:

Example of MarketsAndBetType object:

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
| marketId  | ID of a market in our system. Dictionary is available on endpoint https://api-mst.oddsmarket.org/v1/markets                                                                                                                                                                                                                                  | SMALLINT                                        | 5         |
| betTypeId | ID of a bet type in our system. Dictionary is available on endpoint https://api-mst.oddsmarket.org/v1/bet_types                                                                                                                                                                                                                              | SMALLINT                                        | 1         |
| swapId    | A reference to another marketsAndBetType object that should be found by marketsAndBetType.id property that should be used in case the teams are swapped in the event. Check swapTeams=true in the bookmakerEvent object in the websocket feed. Ignore this field if bookmakerEvent.swapTeams=false. Can also be NULL if "draw", for example. | SMALLINT                                        | 2         |

*We recommend updating this library every hour to keep it up to date.

<b>Step 2</b>

Subscribe to the WebSocket feed:

Prematch events - `wss://api-pr.oddsmarket.org/v3/odds_ws`

Live events - `wss://api-lv.oddsmarket.org/v3/odds_ws`

Authorize with the following message:

    {"msg":"your API key","cmd":"AUTHORIZATION"}

Subscribe to the feed with the following message:

    {"msg":{"bookmakerIds":[1, 2, 3,...]},"cmd":"SUBSCRIBE"}

*We strongly recommend keeping one connection per bookmaker. This will speed up receiving the initial state of bookmaker events and minimize the risk of losing the up-to-date market state of other bookmakers in case of losing a websocket connection.

<b>Step 3</b>

First of all `FIELDS` command is sent into feed. This command contains data about fields structure of objects.
Then server starts sending initial state of events. After initial state for event is sent out, next event updates are sent only in case if something changes.
Next commands are used to fill initial events and outcomes state and to keep this state up-to-date later on:
* `BookmakerEvents` - events-related data update<br>
* `Odds` - outcomes-related data update
* `REMOVED` - events removal list<br>
