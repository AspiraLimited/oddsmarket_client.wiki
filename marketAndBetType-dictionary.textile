This is the main dictionary that should be used to map data from bookmakerEvent and Odd objects in WebSocket feed.

type marketsAndBetType = <br>
{<br>
"id":"1",<br>
"title":"ML-ML1", <br>
"marketId":"5", <br>
"betTypeId":"1", <br>
"swapId":"2"
}

|*Name*|*Description*|*Type*|*Example*|
|id|ID of an outcome type in our system|integer|1|
|title|Name of an outcome type in our system|string|ML-ML1|
|marketId|ID of a market in our system|integer|5|
|betTypeId|ID of a bet type in our system|integer|1|
|swapId|A reference to another marketsAndBetType object that should be found by marketsAndBetType.id property that should be used in case the teams are swapped in the event. Check swapTeams=true in the bookmakerEvent object in the WebSocket feed. Ignore this field if bookmakerEvent.swapTeams=false. Can also be NULL if "draw", for example.|integer|2|

*We recommend updating this library every hour to keep it up to date.