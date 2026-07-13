The **Trading feed WebSocket API** provides real‑time updates for odds and sports‑event attributes. 
It is a push‑based stream: updates are delivered immediately as they occur.
This API is intended for consuming synthetic Avgline-alike feeds.

---

## Main concepts

- **Auth:** pass the same API key you use for REST as the `apiKey` query parameter.
- **Transport & encoding:** messages are serialized in binary format using [Protocol Buffers (proto3)](https://developers.google.com/protocol-buffers). For manual testing, you can enable a temporary JSON serialization mode (see **JSON test mode**).
- **State model:** the server sends full objects first and later **patches** (diffs). Clients **must maintain local state** to apply patches correctly.
- **Ordering & consistency:** each server message carries a strictly increasing `messageId` (no gaps). Patch messages only reference events/markets/outcomes previously sent in full. Websocket protocol guarantees to preserve messages order.
- **Required compression:** websocket client must use the `permessage-deflate` extension for data compression.

---

## Endpoints

### New session
- **Live:** `wss://api-lv.oddsmarket.org/trading/new_ws_session`
- **Prematch:** `wss://api-pr.oddsmarket.org/trading/new_ws_session`

### Resume session
- **Live:** `wss://api-lv.oddsmarket.org/trading/resume_ws_session`
- **Prematch:** `wss://api-pr.oddsmarket.org/trading/resume_ws_session`

All parameters are supplied via the WebSocket URL query string. No additional “subscribe” message is required.

---

## Connection parameters

| Name                       | Type                         | Required | Description                                                                                                                                                      |
|----------------------------|------------------------------|:--------:|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `apiKey`                   | string                       |    +     | Your API key for authentication.                                                                                                                                 |
| `tradingFeedId`            | integer                      |    +     | Identifier of the trading feed to subscribe to.                                                                                                                  |
| `sportIds`                 | comma‑separated integers     |          | Filter by sport IDs. Empty → all sports.                                                                                                                         |
| `locales`                  | comma‑separated strings      |          | ISO 639‑1 language codes to include localized titles (e.g., `en,es`).                                                                                            |
| `rawIdOriginBookmakerId`   | integer                      |          | Use IDs from this bookmaker as the origin for `rawEventId` / `rawOutcomeId`.                                                                                     |
| `fillRawOutcomeId`         | `false` / `0` / `true` / `1` |          | Populate `rawOutcomeId` when origin bookmaker is set.                                                                                                            |
| `fillDirectLink`           | `false` / `0` / `true` / `1` |          | Populate `directLink` for EventMetaData and OutcomeData.                                                                                                         |
| `resumeBufferLimitSeconds` | integer (seconds)            |          | Max buffer size for storing pending session messages. Enables session resumption. If omitted or ≤ 0, resume is **disabled**. **Max:** 60 (live), 240 (prematch). |
| `json`                     | `false` / `0` / `true` / `1` |          | **JSON test mode.** Serializes messages to JSON for manual/debugging use; **max session: 5 minutes**.                                                            |

### Examples
- Subscribe to feed **123**, all sports:
  ```text
  wss://api-lv.oddsmarket.org/trading/new_ws_session?apiKey=YOUR_API_KEY&tradingFeedId=123
  ```
- Subscribe to feed **123**, sports **1** and **2**:
  ```text
  wss://api-lv.oddsmarket.org/trading/new_ws_session?apiKey=YOUR_API_KEY&tradingFeedId=123&sportIds=1,2
  ```

---

## Session resumption

To resume after a disconnect, you must:
1. **Enable buffering** by setting `resumeBufferLimitSeconds` when creating the session.
2. **Send ACKs** (see below) while consuming.
3. On reconnect, call the **resume endpoint** with:
    - `sessionId` – the ID you received from the server, and
    - `lastConsumedMessageId` – the last processed `messageId` (resume starts from `messageId = lastConsumedMessageId + 1`).

**Resume example:**
```text
wss://api-lv.oddsmarket.org/trading/resume_ws_session?sessionId=123456&lastConsumedMessageId=30
```

### ACKs (client → server)
- **When required:** If you requested resumption via `resumeBufferLimitSeconds`, you **must** send ACKs.
- **Initial ACK deadline:** send your first ACK **within 10 seconds** after receiving the first server message.
- **Ongoing ACK cadence:** continue sending ACKs while new messages arrive. Choose an interval **between 100–1000 ms**; each ACK should contain the **highest** `messageId` you have fully processed. Duplicate or regressive ACKs may be ignored.
- **If ACKs are missing:** the server may signal an error (`ACK_NOT_RECEIVED`) and resume may be unavailable for that session.

**ACK payload (JSON test mode example):**
```json
{ "ack": { "messageId": 30 } }
```

---

## Message envelopes

All server messages are wrapped in a **ServerMessage** with a monotonically increasing `messageId`. Client messages are wrapped in **ClientMessage**.

```protobuf
// Server -> Client
message ServerMessage {
  uint64 messageId = 1; // strictly increasing, no gaps
  oneof payload {
    SessionStart sessionStart = 2;
    EventSnapshot eventSnapshot = 3;
    EventPatch eventPatch = 4;
    EventsRemoved eventsRemoved = 5;
    InitialSyncComplete initialSyncComplete = 6;
    Heartbeat heartbeat = 7;
    ErrorMessage errorMessage = 8;
  }
}

// Client -> Server
message ClientMessage {
  oneof payload {
    Ack ack = 1;
  }
}

message Ack { uint64 messageId = 1; }
```

Refer to the full [proto schema](https://github.com/AspiraLimited/oddsmarket_client/blob/master/api/src/main/resources/oddsmarket-trading-dto.proto) for message fields and enums.

---

## Server → Client messages

### 1) `SessionStart`
Sent immediately after a successful connection. Contains the `sessionId` you can use to resume.

**Example (JSON test mode):**
```json
{ "sessionStart": { "sessionId": "8c1c2c49-0c9b-4bde-9d4a-2a2a3b8a2f90" } }
```

### 2) `EventSnapshot`
Full initial state for an event (match) including metadata, optional live info, and the full list of markets (each with outcomes).

**Notes**
- Expect **many** `EventSnapshot` messages during initialization (one per matching event).
- Maintain them in your local store keyed by `eventId`.

**Skeleton (JSON test mode):**
```json
{
  "eventSnapshot": {
    "eventId": 10101,
    "eventMetadata": {
      "sportId": 7,
      "names": [{"languageIso2Code":"en","name": "Team A - Team B"}],
      "home": { "id": 501, "names": [{"languageIso2Code":"en","name":"Team A"}] },
      "away": { "id": 502, "names": [{"languageIso2Code":"en","name":"Team B"}] },
      "league": { "id": 301, "names": [{"languageIso2Code":"en","name":"Premier League"}] },
      "plannedStartTimestamp": 1733930400000
    },
    "liveEventInfo": { "matchStatus": "LIVE", "currentSecond": 1234 },
    "markets": [
      {
        "marketKey": { "marketId": 1, "marketParam": 0.0, "periodIdentifier": 0 },
        "marketInfo": { "shortMarketTitle": "1X2" },
        "outcomes": [
          {
            "outcomeKey": { "marketAndBetTypeId": 9, "marketAndBetTypeParam": 0.0, "periodIdentifier": 0 },
            "outcomeData": { "odds": 1.95, "shortOutcomeTitle": "Home" }
          }
        ]
      }
    ],
    "players": [
      {
        "player": { "id": 1001, "names": [{ "languageIso2Code": "en", "name": "Player One"}] },
        "active": true,
        "home": true
      }
    ]
  }
}
```

### 3) `InitialSyncComplete`
Signals that all initial snapshots for your subscription have been sent. Use it to trigger reconciliation (e.g., remove locally cached events that did not arrive).

```json
{ "initialSyncComplete": {} }
```

### 4) `EventPatch`
Delta update for a previously sent event.

**Apply rules**
- If `updatedEventMetadata` is present → replace eventMetaData with updatedEventMetadata.
- If `updatedLiveEventInfo` is present → replace liveEventInfo with updatedLiveEventInfo.
- For each `updatedMarkets` item:
    - Identify the market by its `marketKey`.
    - If the **outcomes list is empty**, **remove** the market.
    - Otherwise, **replace** the market’s state with the provided snapshot.
- For each `updatedPlayers` item:
    - Identify the player by its `player.id`.
    - If `active` is `false`, **remove** the player.
    - Otherwise, **add or update** the player state.

**Skeleton (JSON test mode):**
```json
{
  "eventPatch": {
    "eventId": 10101,
    "updatedLiveEventInfo": { "matchStatus": "LIVE", "currentSecond": 1305 },
    "updatedMarkets": [
      {
        "marketKey": { "marketId": 1, "marketParam": 0.0, "periodIdentifier": 0 },
        "outcomes": [
          {
            "outcomeKey": { "marketAndBetTypeId": 1001, "marketAndBetTypeParam": 0.0, "periodIdentifier": 0 },
            "outcomeData": { "odds": 1.88, "shortOutcomeTitle": "Home" }
          }
        ]
      }
    ],
    "updatedPlayers": [
      {
        "player": { "id": 1001, "names": [{ "languageIso2Code": "en", "name":"Player One" }] },
        "active": true,
        "home": true
      }
    ]
  }
}
```

### 5) `EventsRemoved`
Instructs you to delete events by ID.

```json
{ "eventsRemoved": { "eventIds": [10101, 10102] } }
```

### 6) `Heartbeat`
Sent at a fixed cadence — **every 1 s (live)**, **every 3 s (prematch)** — with the server timestamp.

**Consumer lag (ms)** ≈ `now() - heartbeat.serverTimestamp`.

```json
{ "heartbeat": { "serverTimestamp": 1733930454321 } }
```

### 7) `ErrorMessage`
Indicates an error condition. Inspect `code` and optional `details`.

```json
{ "errorMessage": { "code": "AUTHENTICATION_FAILED", "details": "Invalid apiKey" } }
```

---

## Error handling

### HTTP upgrade
If authentication fails, the HTTP request will **not** be upgraded to WebSocket and the server responds **401**.

### WebSocket close codes

| Code | Message               | Meaning                                                                    |
|-----:|-----------------------|----------------------------------------------------------------------------|
| 1000 |                       | Normal closure.                                                            |
| 4000 | BAD REQUEST           | The server could not parse the message or an unknown command was received. |
| 4001 | AUTHENTICATION FAILED | Invalid `apiKey`.                                                          |
| 4003 | SUBSCRIPTION FAILED   | Invalid subscription.                                                      |
| 4004 | SESSION NOT FOUND     | Invalid `sessionId` on resume.                                             |
| 4005 | JSON ACCESS TIMEOUT   | JSON mode was used for more than 5 minutes.                                |
| 4006 | SLOW CONSUMER         | Client is not consuming messages fast enough to catch up with the feed.    |
| 4007 | ACK NOT RECEIVED      | Client is not sending Ack messages                                         |


---

## High‑availability & best practices

### Dual‑endpoint strategy
To ensure uninterrupted service during service redeployment or single (of two) server outage, client should implement failover switch strategy.

Each service server has direct sub-domain which are used for WS connections:

| Service                                | Server 1                   | Server 2                   |
|----------------------------------------|----------------------------|----------------------------|
| **Live** - `api-lv.oddsmarket.org`     | `wsapi1‑lv.oddsmarket.org` | `wsapi2‑lv.oddsmarket.org` | 
| **Prematch** - `api-pr.oddsmarket.org` | `wsapi1‑pr.oddsmarket.org` | `wsapi2‑pr.oddsmarket.org` |

Primary server should be chosen randomly when initiating new session.

Redeployment restarts wsapi1-xx and wsapi2-xx with a two-minute gap. Client has two minutes to fetch 
initial state from wsapi1-xx after wsapi1-xx restart to have both consumer instances in healthy state before wsapi2-xx restart initiated.
Backend guarantees sending complete initial state in 2 minutes (prematch) or 30 seconds (live).

**Failover rule:** switch to fallback when **primary** connection is disconnected _or_ its lag exceeds **maxLag** (4 s live / 10 s prematch), 
**and** fallback lag < **maxLag / 2**.

### Outage playbook

| Scenario                       | Client action                                                                                        |
|--------------------------------|------------------------------------------------------------------------------------------------------|
| Transient drop (< 3 s)         | Attempt **one** resume immediately.                                                                  |
| Short outage (< resume buffer) | Continue resume attempts every 1 s; if resume fails (4xxx), start a **new session**.                 |
| Long outage                    | Stop accepting bets; consider deactivating live events after **30 s (live)** / **120 s (prematch)**. |

---

## JSON test mode (manual/debugging only)
Enable by adding `json=1` (or `true`) to the query string. Messages are then serialized to JSON. The session will be closed after **5 minutes** (close code **4005**). Do not use JSON for production consumption.

---

## Raw IDs

`rawEventId` and `rawOutcomeId` allow matching Oddsmarket's event ID and outcome ID (OutcomeKey) with an external 
bookmaker's IDs (specified by `rawIdOriginBookmakerId`).
`rawOutcomeId` is unique **within the origin bookmaker’s event** and is only populated when `fillRawOutcomeId` is `true`/`1`.

---

## Sequence diagram

```mermaid
sequenceDiagram
  autonumber
  participant C as Client
  participant S as Server

  C->>S: Connect (apiKey + params)
  S-->>C: SessionStart(sessionId)
  loop Per Event Initialization
    S-->>C: EventSnapshot(full state)
    C->>S: Ack(messageId)
  end
  S-->>C: InitialSyncComplete
  loop Continuous Updates
    S-->>C: EventPatch(delta)
    S-->>C: EventsRemoved(when needed)
    S-->>C: Heartbeat(interval)
    C->>S: Ack(messageId)
  end
  S-->>C: ErrorMessage(if any)
```

---

## Messages schema
The full messages proto3 schema is published here:
- https://github.com/AspiraLimited/oddsmarket_client/blob/master/api/src/main/resources/oddsmarket-trading-dto.proto

It defines all message types, keys, enums (e.g., `LiveMatchStatus`, `MarketGroup`, `ScoreType`), and error codes used in this API.


### State verification

You may want to check from time to time if your internal state is up to date and matches with the internal state in our system.
For this purpose [Feed Snapshots REST API](Feed-Snapshots-Endpoint-(API-v4)) was created. You can get a current state of event
an event in our system and compare it with your internal state to make sure everything is in sync.
