## Final Statuses API

All requests must be authenticated using an API key in the `apiKey` query parameter. Please contact your account
manager to receive your personal API key.

We strongly recommend using gzip or deflate compression for all requests. It will reduce traffic usage and response
time. To enable compression, add `Accept-Encoding: gzip, deflate` header to your requests. Before adding this header,
make sure your HTTP client supports compression.

### Base URL

* **Live**: `https://api-lv.oddsmarket.org`
* **Prematch**: `https://api-pr.oddsmarket.org`

### URL examples

* `https://api-lv.oddsmarket.org/v4/final-statuses/batch/poll?apiKey=YOUR_API_KEY`
* `https://api-pr.oddsmarket.org/v4/final-statuses/batch/poll?apiKey=YOUR_API_KEY`

## Retrieve Final Statuses by Event IDs (polling)

```http request
POST /v4/final-statuses/batch/poll?apiKey=YOUR_API_KEY

{
  "eventIds": [69668584],
  "minEffectiveSince": 1738200544000
}
```

* Initial request should not include `minEffectiveSince` parameter or must be set to `0`.
* Use the `effectiveSince` value from the last response as `minEffectiveSince` in the subsequent request.
* We recommend polling updates for **24 hours** after the event start time to ensure all updates are received.

| Field             | Description                                                | [Type](https://mariadb.com/kb/en/data-types/) | Required |
|-------------------|------------------------------------------------------------|-----------------------------------------------|----------|
| eventIds          | List of event IDs (maximum: 10,000 per request)            | BIGINT[]                                      | Yes      |
| minEffectiveSince | Filter by effective since value (milliseconds since epoch) | BIGINT                                        | No       |

### Response

```json
{
  "finalStatuses": {
    "69668584": {
      "status": "FINISHED",
      "effectiveSince": 1738200544000
    }
  },
  "effectiveSince": 1738200544000
}
```

| Field          | Description                                                       | [Type](https://mariadb.com/kb/en/data-types/)            |
|----------------|-------------------------------------------------------------------|----------------------------------------------------------|
| finalStatuses  | Map of event ID to [EventFinalStatus](#EventFinalStatus) object   | Map from BIGINT to [EventFinalStatus](#EventFinalStatus) |
| effectiveSince | Timestamp of the last effective update (milliseconds since epoch) | BIGINT                                                   |

### EventFinalStatus

| Field          | Description                                                           | [Type](https://mariadb.com/kb/en/data-types/) |
|----------------|-----------------------------------------------------------------------|-----------------------------------------------|
| status         | Final status of the event                                             | [FinalMatchStatus](#FinalMatchStatus)         |
| effectiveSince | Timestamp when the status was last updated (milliseconds since epoch) | BIGINT                                        |

### FinalMatchStatus

| Status    | Description                                                           |
|-----------|-----------------------------------------------------------------------|
| UNKNOWN   | The final status of the match is currently undetermined               |
| FINISHED  | The match has been completed, and the final result is recorded        |
| CANCELLED | The match was cancelled before it started                             |
| VOID      | The match was abandoned before completion, resulting in a void status |
