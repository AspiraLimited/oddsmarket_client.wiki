1) Load the dictionary "marketAndBetTypes" and save it in your application.
2) Map your marketIDs to our MarketAndBetType IDs from this dictionary.
3) Listen to the WebSocket feed and check "Outcome" object which provides all Selection related data. Check the property "outcome.active" and if the value is false this means that this selection is closed.
4) "Outcome" object also has the property marketAndBetTypeId, based on which you may find relevant MarketAndBetType in the dictionary marketAndBetTypes you have loaded on step (1).
5) When all such selections from the feed that belong to a certain market are closed, this means that the market is closed.