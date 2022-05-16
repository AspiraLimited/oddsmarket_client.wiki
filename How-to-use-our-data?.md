The most common use case for Odds Market data is to receive real-time odds updates on the events you are interested in.

Below is the best way to start getting the data you need:

<b>Step 1</b>

First, you should download the main dictionary MarketsAndBetTypes that you will be using to map the most common fields. You should send REST request to the following URL at the start of your application: https://api-mst.oddsmarket.org/v1/market_and_bet_types.

See [MarketsAndBetTypes dictionary documentation](MarketAndBetType-dictionary) for response details.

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
