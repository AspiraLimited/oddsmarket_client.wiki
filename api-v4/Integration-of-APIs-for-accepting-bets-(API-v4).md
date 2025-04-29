
Oddsmarket offers APIs that bookmakers can use for accepting bets from bettors.

These APIs include:
* realtime [Websocket Odds feed](Push-contract-(Websocket-API-specification)-(API-v4)) 
* realtime [Websocket Events feed](Events-WebSocket-(API-v4)) 
* [Settlement API](Settlements-(API-v4))
* [Final Match Statuses API](Match-Statuses-(API-v4).md)
* [Final Match Scores API](Getting-Event-Final-Scores-(API-v4))

This document outlines high-level concepts of integration.

# Typical flow setup

## Receiving initial data

1. **Websocket Odds feed**: user subscribes to the Odds feed and receives initial state on all available events, then updates about odds changes.
2. **Websocket Events feed**: user subscribes to the Events feed and receives initial state on all available events, then updates about events metadata.


## Receiving updates for odds and events

1. **Websocket Odds feed**: user subscribes to the Odds feed and receives updates about odds changes.

## Event status transition


## Settlement of accepted bets

1. **Settlement API**: user sends a request to the Settlement API to settle the bet.


# Recommended recovery routine

If the connection to the Odds feed is lost, the user should:
1. Reconnect to the Odds feed.
2. After receiving the initial state (signalled by `initial_state_transferred` message), the user should synchronize locally cached state of the events and odds with just-received state.
    * Events that are not present in the fresh state should be removed from the local cache. 
      * If removed event was in prematch - check whether it's status changed to live by searching live events for event with same uniformEventId.
        * If live event not found - poll for finished event information:  
          * [Settlement API](Settlements-(API-v4))
          * [Final Match Statuses API](Match-Statuses-(API-v4).md)
          * optional: [Final Match Scores API](Getting-Event-Final-Scores-(API-v4))
      * If removed event was in live - check it's status by polling finished event information:  
          * [Settlement API](Settlements-(API-v4))
          * [Final Match Statuses API](Match-Statuses-(API-v4).md)
          * optional: [Final Match Scores API](Getting-Event-Final-Scores-(API-v4))
    * Odds that are not present in the fresh state should be removed from the local cache. Markets without active odds should be removed or deactivated as well.
