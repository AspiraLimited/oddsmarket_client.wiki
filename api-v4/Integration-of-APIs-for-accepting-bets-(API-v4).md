# Introduction

This guide provides detailed instructions on properly integrating with Oddsmarket's WebSocket Odds feed and related
APIs for accepting bets. Following these practices ensures accurate odds data, proper event lifecycle management,
and resilient connection handling.

# Overview of Available APIs

Oddsmarket offers APIs that bookmakers can use for trading (accepting bets from bettors).

These APIs include:

* realtime [Websocket Odds feed](Push-contract-(Websocket-API-specification)-(API-v4))
* realtime [Websocket Events feed](Events-WebSocket-(API-v4))
* [Settlement API](Settlements-(API-v4))
* [Final Match Statuses API](Getting-Event-Final-Statuses-(API-v4).md)
* [Final Match Scores API](Getting-Event-Final-Scores-(API-v4))

This document outlines high-level concepts of integration.

## Data-Ingestion Workflow

1. **Connect** to both (live and prematch) Odds feeds.
2. **Connect** to both (live and prematch) Events feed.
3. **Wait** for the `initial_state_transferred` message on Odds feed.
4. **Cache** everything you receive:
    * Odds & markets → from the Odds feed.
    * Event attributes (league, teams, start time, status) → from the Events feed.
5. **Process incremental updates** in the order received.

Use only the Odds feed for prices and the Events feed for metadata. Never expose an event referenced by the Odds feed if
its eventId is not present in the Events feed.

## Event-Status Transitions

| From → To                       | Trigger                                                                                          | Action                                                                        |
|---------------------------------|--------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------|
| **Prematch → LIVE**             | A corresponding event with the same `uniformEventId` appears in the live feed with status `LIVE`. | Mark event live; merge metadata.                                              |
| **Prematch → Void / Cancelled** | Prematch item disappears **and** no live counterpart appears.                                    | Poll [Final Match Statuses API](Match-Statuses-(API-v4).md) until status is known, then apply.          |
| **LIVE → Finished**             | Live event status becomes `UNDEFINED` OR Event is removed from Events feed.                       | Poll [Final Match Statuses API](Match-Statuses-(API-v4).md) until status ≠ `UNKNOWN`, then close event. |


## Settlement Strategy

While an event is **LIVE**

*   Poll [Settlement API](Settlements-(API-v4)) not more than once per minute for markets that can settle early (e.g., _First Goal_, _Total_).

After the event reaches a **terminal status**

*   Continue polling not more than once per minute until **all** outcomes are settled.

For the next **24 hours** once fully settled

*   Poll once per hour to capture any late corrections.

# Connection Resiliency

1.  **Detect loss** of the Odds feed using PING/PONG commands.

2.  **Reconnect** immediately, but wait ≥ 1 second between attempts.

3.  Upon the next `initial_state_transferred` message:

    *   **Re-sync your cache**

        *   **Remove events** no longer present.

            *   For _former prematch_ events, try to match a live counterpart by `uniformEventId`.

            *   Otherwise poll Final Match Statuses / Scores and Settlement APIs to resolve their final state.

        *   **Remove live events** that vanished; verify their final status via the same APIs.

        *   **Purge markets / odds** absent from the refreshed snapshot or deactivate empty markets.

Following these practices ensures you always display valid events, prices remain accurate, and settled results are applied promptly—even after an unexpected disconnect.


