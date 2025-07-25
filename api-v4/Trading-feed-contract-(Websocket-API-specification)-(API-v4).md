## Trading feed API

The Trading feed API provides real-time updates for odds in our system using Protocol Buffers. This push-based API
delivers updates immediately as they become available, without requiring client polling. Clients can subscribe
to specific trading feed and sports(or all sports).

# WebSocket URLs:

**New session**

* **Live**: wss://api-lv.oddsmarket.org/trading/new_ws_session
* **Prematch**: wss://api-pr.oddsmarket.org/trading/new_ws_session

**Resume session**

* **Live**: wss://api-lv.oddsmarket.org/trading/resume_ws_session
* **Prematch**: wss://api-pr.oddsmarket.org/trading/resume_ws_session

# Main concepts:

* WebSocket server uses the same authentication as the REST API. The authentication is done by sending the API key in
  the `apiKey` query parameter.
* WebSocket communication between the client and the server based on binary messages
  in  [Protocol Buffers (proto3)](https://developers.google.com/protocol-buffers) format.
* Data consistency guaranteed by the server. The client will receive all updates in the correct order.

# Connecting and subscribing:

Client must open connection for every subscription. Along with `apiKey`, the client may send the following parameters in
the query string:

* `tradingFeedId`(required) - unique identifier of the data feed to subscribe to
* `sportIds` - comma-separated list of [sport IDs](Get-Sports-(API-v4)) to subscribe to
* `locales` - Comma-separated list of locale codes
  in [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes) format
* `rawIdOriginBookmakerId` - ID of the raw IDs feed. The specified bookmaker will be used as the source for rawEventId
  and rawOutcomeId
* `fillRawOutcomeId` - Set to "true" or "1" to populate the rawOutcomeId field
* `resumeBufferLimitSeconds` - Time window (in seconds) during which the server stores messages for resumption. If
  not specified or non-positive, then resume is not supported for this session. Maximum: 60 seconds for live feeds,
  240 seconds for prematch feeds.
* `json` - If “true” or “1”, feed message are serialized into JSON

## Examples:

### Subscribe to trading feed with ID 123 and all sports:

`wss://api-lv.oddsmarket.org/trading/new_ws_session?apiKey=YOUR_API_KEY&tradingFeedId=123`

### Subscribe to trading feed with ID 123 and sport IDs 1 and 2:

`wss://api-lv.oddsmarket.org/trading/new_ws_session?apiKey=YOUR_API_KEY&tradingFeedId=123&sportIds=1,2`

# Connecting and subscribing:

The client may resume the session if the connection is dropped. The client must send the following parameters in
the query string:

* `sessionId`(required) - Unique identifier for the existing session
* `lastConsumedMessageId`(required) - Identifier of the last processed message. The server resumes from
  lastConsumedMessageId + 1

## Examples:

### Resume session with ID 123456 and last consumed message ID 30:

`wss://api-lv.oddsmarket.org/trading/resume_ws_session?sessionId=123456&lastConsumedMessageId=30`

# Handling errors:

If authentication is failed, the request would not be upgraded to WebSocket connection. The server will respond with
HTTP status code 401.

In some cases, the server may close the connection with a specific close code and message. The client should handle
these cases and reconnect to the server if needed.

## Close codes:

| Code | Message               | Description                                                          |
|------|-----------------------|----------------------------------------------------------------------|
| 1000 |                       | Normal close                                                         |
| 4000 | BAD REQUEST           | The server cannot parse the message or unknown command was received  |
| 4001 | AUTHENTICATION FAILED | Invalid api key                                                      |
| 4003 | SUBSCRIPTION FAILED   | Invalid subscription                                                 |
| 4004 | JSON ACCESS TIMEOUT   | JSON was last accessed more than 5 minutes ago                       |

# Commands (client -> server):

## Acknowledge message

The client can send an acknowledgment message to inform the server that the message was received and processed.

Message structure ([`Ack message (in oddsmarket-trading-dto.proto)`](https://github.com/AspiraLimited/oddsmarket_client/blob/master/api/src/main/resources/oddsmarket-trading-dto.proto#L42)):


```protobuf
message Ack {
  uint64 messageId = 1;
}
```
# Updates (server -> client):

## SessionId

Right after connecting to the server, the client will receive a message with sessionId. May be used to restore the connection in case of a disconnect.

Message structure ([`SessionStart message (in oddsmarket-trading-dto.proto)`](https://github.com/AspiraLimited/oddsmarket_client/blob/master/api/src/main/resources/oddsmarket-trading-dto.proto#L78)):

```protobuf
message SessionStart {
  string sessionId = 1;
}
```
## EventSnapshot
The server then sends existing event snapshots that match the required trading feed.

Message structure ([`EventSnapshot message (in oddsmarket-trading-dto.proto)`](https://github.com/AspiraLimited/oddsmarket_client/blob/master/api/src/main/resources/oddsmarket-trading-dto.proto#L96)):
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

## InitialSyncComplete
The server then sends this message when the initial snapshots of all events transmission is complete. 
Client may use this message to trigger data synchronization, for example start removing events that don't exist anymore.

Message structure ([`InitialSyncComplete message (in oddsmarket-trading-dto.proto)`](https://github.com/AspiraLimited/oddsmarket_client/blob/master/api/src/main/resources/oddsmarket-trading-dto.proto#L90)):

```protobuf
message InitialSyncComplete {
}
```

## EventPatch
Then, whenever any event data is updated (such as metadata, scores, or odds), an EventPatch message is sent. It contains 
only the fields that have changed. Also, if an odd is equal to zero, it means that the outcome has been removed. 
If the event is new, the server sends an EventSnapshot message first.

Message structure ([`EventPatch message (in oddsmarket-trading-dto.proto)`](https://github.com/AspiraLimited/oddsmarket_client/blob/master/api/src/main/resources/oddsmarket-trading-dto.proto#L191)):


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
## EventsRemoved

Events that have been removed are sent by the server in an EventsRemoved message. Removed outcomes are sent by the server 
with their odds set to zero within an EventPatch message.

Message structure ([`EventsRemoved message (in oddsmarket-trading-dto.proto)`](https://github.com/AspiraLimited/oddsmarket_client/blob/master/api/src/main/resources/oddsmarket-trading-dto.proto#L218)):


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
## Heartbeat

The server sends a heartbeat message every second for live events and every 3 seconds for prematch events 
and may be used for computing consumer lag.

Message structure ([`Heartbeat message (in oddsmarket-trading-dto.proto)`](https://github.com/AspiraLimited/oddsmarket_client/blob/master/api/src/main/resources/oddsmarket-trading-dto.proto#L52)):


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
## ErrorMessage

In case of errors, the server sends an ErrorMessage.

Message structure ([`ErrorMessage message (in oddsmarket-trading-dto.proto)`](https://github.com/AspiraLimited/oddsmarket_client/blob/master/api/src/main/resources/oddsmarket-trading-dto.proto#L62)):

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

Typical websocket session workflow is explained on the diagram below:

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


