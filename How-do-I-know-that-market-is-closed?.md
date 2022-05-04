1) Load the dictionary marketAndBetType and save it in your application.
2) Map your marketIDs to our marketsAndBetType.id's from this dictionary.
3) Listen to the web socket feed and check "Odd" object which provides all Selection related data. Check the property "odd.active" and if the value is false this means that this selection is closed.
4) "Odd" object also has the property marketAndBetTypeId, based on which you may find a relevant marketsAndBetType.id in the dictionary marketAndBetType by sending the REST query to it.
5) When all such selections from the feed that belong to a certain marketsAndBetType.id in the marketAndBetType dictionary are odd.active=false will mean that this market is closed.