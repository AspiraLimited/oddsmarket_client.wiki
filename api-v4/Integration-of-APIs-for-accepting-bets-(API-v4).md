# Introduction

This guide provides detailed instructions on properly integrating with Oddsmarket's WebSocket Odds feed and related
APIs for accepting bets. Following these practices ensures accurate odds data, proper event lifecycle management,
and resilient connection handling.

Oddsmarket offers APIs that bookmakers can use for accepting bets from bettors.

These APIs include:

* realtime [Websocket Odds feed](Push-contract-(Websocket-API-specification)-(API-v4))
* realtime [Websocket Events feed](Events-WebSocket-(API-v4))
* [Settlement API](Settlements-(API-v4))
* [Final Match Statuses API](Match-Statuses-(API-v4).md)
* [Final Match Scores API](Getting-Event-Final-Scores-(API-v4))

This document outlines high-level concepts of integration.

# Typical flow setup

## Receiving initial data and subsequent updates

1. **Websocket Odds feed**: user subscribes to the Odds feed and receives initial state on all available events, then
   updates about odds changes.
2. **Websocket Events feed**: user subscribes to the Events feed and receives initial state on all available events,
   then updates about events metadata.

Odds should be used from Odds feed, while events metadata should be used from Events feed. If BookmakerEvent.eventId from Odds feed refers to 
non-existing event, then such event should not be made visible to customers.


## Event status transition

1. **Prematch to Live**: when a prematch event appears in live events feed and it's status becomes `LIVE`, then this event should be transitioned to `LIVE`
   state. Matching the same live event is performed by finding live event with same `uniformEventId` field value as in
   prematch event.
2. **Prematch to Cancelled/Void**: if prematch event is removed from prematch list and doesn't appear in live list, [Final Match Statuses API](Match-Statuses-(API-v4).md) should
   be polled to find out event status.
3. **Live to Finished**: if live event status is undefined, then [Final Match Statuses API](Match-Statuses-(API-v4).md) should 
   be polled to find out whether event is finished. If final status exists and it is NOT `UNKNOWN`, then this event should be transitioned to corresponding state.

## Settlement of accepted bets

[Settlement API](Settlements-(API-v4)) polling should be performed:
* **During match being in `LIVE` state** poll frequently, but not more than once per minute to find out settlement of outcomes that can be settled during match (e.g. first goal, first corner, total under, etc.).
* **After match transition to terminal state and before settlement of all outcomes** poll frequently, but not more than once per minute.
* **After match in terminal state and all outcomes are settled** poll once per hour, during 24 hours after event transition to terminal state

# Odds Feed Connection Management

## Handling Connection Loss

If the connection to the Odds feed is lost, follow these steps for proper recovery:

1. **Immediately attempt to reconnect** to the WebSocket Odds feed. Interval between reconnection attempts should be at least 1 second.
2. After receiving the initial state (signaled by the `initial_state_transferred` message), **synchronize your local
   cache** with the newly received state:

    * **Remove events** from your local cache that are no longer present in the fresh state, following these procedures:

        * For **previously prematch events**:
            * Check if the event status changed to live by searching for events with the same `uniformEventId` in the
              live feed
            * If no live event is found, poll for finished event information using:
                * [Settlement API](#settlement-api-details) to determine outcome results
                * [Final Match Statuses API](#match-status-api-details) to verify event completion status
                * [Final Match Scores API](#final-scores-api-details) (optional) for final scores

        * For **previously live events**:
            * Check the event's final status by polling:
                * [Settlement API](#settlement-api-details) to determine outcome results
                * [Final Match Statuses API](#match-status-api-details) to verify event completion status
                * [Final Match Scores API](#final-scores-api-details) (optional) for final scores

    * **Remove odds** from your local cache that are no longer present in the fresh state
    * **Remove or deactivate markets** without active odds

