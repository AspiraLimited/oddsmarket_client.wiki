The most common use case for Oddsmarket data is to receive real-time odds updates on the events you are interested in.

Below is the best way to start getting the data you need:

<b>Step 1</b>

First, you should download the main dictionary MarketsAndBetTypes that you will be using to map the most common fields. You should send REST request to the following URL at the start of your application: https://api-mst.oddsmarket.org/v4/market_and_bet_types.

See [MarketsAndBetTypes dictionary documentation](MarketAndBetType-dictionary-(API-v4)) for response details.

Send the `Accept-Encoding: gzip` header with every REST request and decompress the response body, see [HTTP compression (gzip)](HTTP-compression-(API-v4)).

<b>Step 2</b>

Subscribe to the Odds WS feed:

Prematch events - `wss://api-pr.oddsmarket.org/v4/odds_ws`

Live events - `wss://api-lv.oddsmarket.org/v4/odds_ws`

Authorize with the following message:

    {"msg":"your API key","cmd":"authorization"}

Subscribe to the feed with the following message:

    {"msg":{"bookmakerIds":[1, 2,...]},"cmd":"subscribe"}


<b>Step 3</b>

First of all `fields` command is sent into feed. This command contains data about fields structure of objects.
Then server starts sending initial state of events. After initial state for event is sent out, next event updates are sent only in case if something changes.
Next commands are used to fill initial events and outcomes state and to keep this state up-to-date later on:
* `bookmaker_events` - events-related data update<br>
* `outcomes` - outcomes-related data update
* `bookmaker_events_removed` - events removal list<br>
