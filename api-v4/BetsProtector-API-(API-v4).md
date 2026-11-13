BetsProtector API allows to get aggregated information about specific outcome in specific event.
When player's bet request is received and bookmaker has some time to decide whether to confirm
or decline the bet, BetsProtector can improve the quality of such decision. BetsProtector API can
provide information about:

* the odds of other bookies
* the liquidity of the outcome on popular exchanges
* the Avgline odds

Responses are gzip-compressed: send the `Accept-Encoding: gzip` header and decompress the response body, see [HTTP compression (gzip)](HTTP-compression-(API-v4)).

## Avgline odds retrieval

Oddsmarket calculates and provides feeds for a set of "Avgline" (Average Line)
bookmakers. The odds in Avgline are calculated using odds of other bookmakers.
Each Avgline has different set of underlying bookies and their weights configured for each sport.

It is possible to use Oddsmarket eventId and outcome-identifying parameters to get Avgline odds:

**[Getting Avgline Odds](Getting-Avgline-Odds-(API-v4))**

As well, it is possible to use IDs of other bookmaker, such as your own or your data provider:

**[Getting Avgline Odds By Foreign ID](Getting-Avgline-Odds-By-Foreign-ID-(API-v4))**

## Other bookmakers odds retrieval

Getting odds, arbs, average odds from specified bookies for a specific event and outcome
identified by eventId and outcomeId of specific bookmaker.

**[Getting Odds, Arbs, Average Odds By Foreign ID](Getting-odds,-arbs,-average-odds-by-foreign-ID---all-in-one-response-(API-v4))**

Getting odds, arbs, average odds from specified bookies for a specific event and outcome
identified by our system internal IDs - eventId and outcomeId(marketAndBetTypeId, marketAndBetTypeParam, periodIdentifier, playerId1, playerId2)

**[Getting Odds, Arbs, Average Odds By Internal ID](Getting-odds,-arbs,-average-odds-by-internal-ID-all-in-one-response-(API-v4))**

Get odds from specified bookmakers for a specific event and outcome. Use IDs of other bookmaker, such as your own or
your data provider.
For exchanges also market liquidity is returned, and also LAY side can be queried.

**[Getting Odds By Foreign ID](Getting-Odds-By-Foreign-ID-(API-v4))**

Get same odds from specified bookmakers for a specific outcome.

**[Getting Odds By Bet ID](Getting-Odds-By-Bet-ID-(API-v4))**
