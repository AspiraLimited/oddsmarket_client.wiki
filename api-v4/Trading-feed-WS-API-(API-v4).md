# Trading feed API

The Trading feed WebSocket API provides real-time updates for odds and sports events attributes in our system. This push-based API
delivers updates immediately as they become available.

## Main concepts

* WebSocket server uses the same authentication key as the REST API. The authentication is done by sending the API key in
  the `apiKey` query parameter.
* WebSocket communication between the client and the server is based on binary messages
  in  [Protocol Buffers (proto3)](https://developers.google.com/protocol-buffers) format.
* Protocol is based on initial full object messages and later patch messages. Client must maintain state of received data to have ability to apply patch messages to objects which were received earlier.
* All websocket connections to our APIs **must** use the `permessage-deflate` extension for
  data compression. This ensures minimal latency and reduced bandwidth usage for client and server.
* Data consistency guaranteed by the server: delta messages are referring to events and outcomes that were previously transmitted in full messages.

## Connecting and subscribing

**New session URLs**

* **Live**: wss://api-lv.oddsmarket.org/trading/new_ws_session
* **Prematch**: wss://api-pr.oddsmarket.org/trading/new_ws_session

Client must open connection for every subscription. Along with `apiKey`, the client may send the following parameters in
the query string:

* `tradingFeedId` (required) - unique identifier of the data feed to subscribe to
* `sportIds` - comma-separated list of sport IDs to subscribe to. Empty = all sports.
* `locales` - Comma-separated list of [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes) locale codes
* `rawIdOriginBookmakerId` - ID of the raw IDs feed. The specified bookmaker will be used as the source for rawEventId
  and rawOutcomeId
* `fillRawOutcomeId` - Set to "true" or "1" to populate the rawOutcomeId field
* `resumeBufferLimitSeconds` (required for session resumption) - Time window (in seconds) during which the server stores messages for resumption. If
  not specified or non-positive, then resume is not supported for this session. Maximum: 60 seconds for live feeds,
  240 seconds for prematch feeds.
* `json` - If "true" or "1", feed messages are serialized into JSON. The JSON serialization option is provided for test purposes in manual mode, max session duration is 5 minutes. 

## Examples:

### Subscribe to trading feed with ID 123 and all sports:

`wss://api-lv.oddsmarket.org/trading/new_ws_session?apiKey=YOUR_API_KEY&tradingFeedId=123`

### Subscribe to trading feed with ID 123 and sport IDs 1 and 2:

`wss://api-lv.oddsmarket.org/trading/new_ws_session?apiKey=YOUR_API_KEY&tradingFeedId=123&sportIds=1,2`

## Resuming sessions

**Resume session URLs**

* **Live**: wss://api-lv.oddsmarket.org/trading/resume_ws_session
* **Prematch**: wss://api-pr.oddsmarket.org/trading/resume_ws_session

The client may resume the session if the websocket connection is lost. To enable this feature, the client must provide
`resumeBufferLimitSeconds` when creating the session and implement the logic for sending acknowledgment messages.
To resume a session after a loss the client must send the following parameters in the query string:

* `sessionId` (required) - Unique identifier for the existing session
* `lastConsumedMessageId` (required) - Identifier of the last processed message. The server resumes from
  lastConsumedMessageId + 1

## Examples:

### Resume session with ID 123456 and last consumed message ID 30:

`wss://api-lv.oddsmarket.org/trading/resume_ws_session?sessionId=123456&lastConsumedMessageId=30`

## Handling errors

If authentication fails, the request will not be upgraded to a WebSocket connection. The server will respond with
HTTP status code 401.

In some cases, the server may close the connection with a specific close code and message. The client should handle
these cases and reconnect to the server if needed.

## Close codes:

| Code | Message               | Description                                                              |
|------|-----------------------|--------------------------------------------------------------------------|
| 1000 |                       | Normal close                                                             |
| 4000 | BAD REQUEST           | The server cannot parse the message or unknown command was received      |
| 4001 | AUTHENTICATION FAILED | Invalid API key                                                          |
| 4003 | SUBSCRIPTION FAILED   | Invalid subscription                                                     |
| 4004 | SESSION NOT FOUND     | Invalid session ID                                                       |
| 4005 | JSON ACCESS TIMEOUT   | JSON was last accessed more than 5 minutes ago                           |
| 4006 | SLOW CONSUMER         | Client is not consuming messages fast enough to catch up with the feed.  |
| 4007 | ACK NOT RECEIVED      | Client is not sending Ack messages                           |

## Commands (client -> server)

### Acknowledge message

If the session resumption is enabled via specifying `resumeBufferLimitSeconds` parameter, the client must send an acknowledgment (ACK) message within 10 seconds after receiving the first message.
Otherwise, the server will respond with an error: ACK_NOT_RECEIVED. Acknowledgment message to inform the server that the message was received and processed.
This approach helps the server manage buffer sizes appropriately. If client doesn't implement sending acknowledgment messages, session resume function should not be requested. 

[Protobuf message](https://github.com/AspiraLimited/oddsmarket_client/blob/master/api/src/main/resources/oddsmarket-trading-dto.proto):

```protobuf
message Ack {
  uint64 messageId = 1;
}
```

## Updates (server -> client)

### SessionId

Right after connecting to the server, the client will receive a message with sessionId. This may be used to restore the connection in case of a disconnect.

[Protobuf message](https://github.com/AspiraLimited/oddsmarket_client/blob/master/api/src/main/resources/oddsmarket-trading-dto.proto):

```protobuf
message SessionStart {
  string sessionId = 1;
}
```

### EventSnapshot

The server then sends existing event snapshots that match the required trading feed.

[Protobuf message](https://github.com/AspiraLimited/oddsmarket_client/blob/master/api/src/main/resources/oddsmarket-trading-dto.proto):
```protobuf
/**
 * Full initial state of an event (match).
 */
message EventSnapshot {
  /**
   * Unique identifier of the event.
   */
  uint64 eventId = 1;
  /**
   * Attributes of the event.
   */
  EventMetadata eventMetadata = 2;
  /**
   * Attributes of the live event, if available.
   */
  LiveEventInfo liveEventInfo = 3;
  /**
   * Full list of markets associated with the event.
   */
  repeated MarketSnapshot markets = 4;
}
```

### InitialSyncComplete

The server sends this message when the initial transmission of all event snapshots is complete.
The client may use this message to trigger data synchronization, for example, to start removing events that no longer exist.

[Protobuf message](https://github.com/AspiraLimited/oddsmarket_client/blob/master/api/src/main/resources/oddsmarket-trading-dto.proto):

```protobuf
message InitialSyncComplete {
}
```

### EventPatch

Whenever any event data is updated (such as metadata, scores, or odds), an EventPatch message is sent. It contains
only the fields that have changed. If the outcomes list is empty in market object from updatedMarkets list, the market should be removed.
If the event is new, the server guarantees that full EventSnapshot message is sent first.

[Protobuf message](https://github.com/AspiraLimited/oddsmarket_client/blob/master/api/src/main/resources/oddsmarket-trading-dto.proto):


```protobuf
/**
 * Patch (diff, delta) message for event updates, containing modifications to event attributes and markets.
 */
message EventPatch {
  /**
   * Unique identifier of the event.
   */
  uint64 eventId = 1;
  /**
   * Updated event attributes, if any.
   * If updatedEventMetadata is not present, then the eventMetadata is not modified.
   */
  EventMetadata updatedEventMetadata = 2;
  /**
   * Updated live event attributes, if any.
   * If updatedLiveEventInfo is not present, then the liveEventInfo is not modified.
   */
  LiveEventInfo updatedLiveEventInfo = 3;
  /**
   * List of updated markets.
   * Markets are identified by their MarketKey.
   * New markets should be added to the list, and existing markets should be replaced.
   * If new market state comes with empty list of outcomes, then the market should be removed.
   */
  repeated MarketSnapshot updatedMarkets = 4;
}
```
### EventsRemoved

Events that have been removed are sent by the server in an EventsRemoved message.

[Protobuf message](https://github.com/AspiraLimited/oddsmarket_client/blob/master/api/src/main/resources/oddsmarket-trading-dto.proto):


```protobuf
/**
 * Patch message for events removal.
 */
message EventsRemoved {
  /**
   * Unique identifiers of the events to be removed.
   */
  repeated uint64 eventIds = 1;
}
```
### Heartbeat

The server sends a heartbeat message every second for live events and every 3 seconds for prematch events.
This may be used for computing consumer lag.

[Protobuf message](https://github.com/AspiraLimited/oddsmarket_client/blob/master/api/src/main/resources/oddsmarket-trading-dto.proto):


```protobuf
/**
 * Heartbeat message. Sent by the server every N milliseconds and may be used for computing consumer lag.
 */
message Heartbeat {
  /**
   * Server timestamp in milliseconds since epoch.
   */
  uint64 serverTimestamp = 1;
}
```
### ErrorMessage

In case of errors, the server sends an ErrorMessage.

[Protobuf message](https://github.com/AspiraLimited/oddsmarket_client/blob/master/api/src/main/resources/oddsmarket-trading-dto.proto):

```protobuf
/**
 * Error message. Sent by the server in case of an error.
 */
message ErrorMessage {
  /**
   * Error code.
   */
  ErrorCode code = 1;
  /**
   * Error details.
   */
  string details = 2;
}
```

The typical WebSocket session workflow is explained in the diagram below:

[//]: # (sequenceDiagram)

[//]: # (participant Client)

[//]: # (participant Server)

[//]: # ()
[//]: # (    Client->>Server: Connect &#40;API key + params&#41;)

[//]: # (    activate Server)

[//]: # (    )
[//]: # (    Server-->>Client: SessionStart &#40;sessionId&#41;)

[//]: # (    )
[//]: # (    loop Per Event Initialization)

[//]: # (        Server-->>Client: EventSnapshot &#40;full state&#41;)

[//]: # (        Client->>Server: Ack &#40;messageId&#41;)

[//]: # (    end)

[//]: # (    )
[//]: # (    Server-->>Client: InitialSyncComplete)

[//]: # (    )
[//]: # (    loop Continuous Updates)

[//]: # (        Server-->>Client: EventPatch &#40;delta&#41;)

[//]: # (        Server-->>Client: EventsRemoved &#40;when needed&#41;)

[//]: # (        Server-->>Client: Heartbeat &#40;regular interval&#41;)

[//]: # (        Client->>Server: Ack &#40;messageId&#41;)

[//]: # (    end)

[//]: # (    )
[//]: # (    Server-->>Client: ErrorMessage &#40;if error occurs&#41;)

[//]: # (    deactivate Server)
![trading-feed-diagram.svg](https://raw.githubusercontent.com/wiki/AspiraLimited/oddsmarket_client/api-v4/trading-feed-diagram.svg)

## High‑Availability & Best Practices
### Dual‑endpoint strategy
Two independent WS origins (wsapi1‑lv and wsapi2‑lv) are redeployed with a 2‑minute gap.
Run two consumers:
* **Primary** on one origin.
* **Fallback** on the other.

Switch to the fallback when:
* **Primary** is disconnected or lag > maxLag (4 s live / 10 s prematch), and
* **Fallback** lag < maxLag ÷ 2.

### Outage playbook


| Scenario                 | Client action                                                                                |
|--------------------------|----------------------------------------------------------------------------------------------|
| Transient drop (< 3 s)   | Send one resume attempt immediately.                                                         |
| Short outage (< buffer)  | Continue resume attempts every 1 s; if resume fails (4xxx) start new session.                |
| Long outage              | Stop accepting bets; consider deactivating live events after 30 s (live) / 120 s (prematch). | 
