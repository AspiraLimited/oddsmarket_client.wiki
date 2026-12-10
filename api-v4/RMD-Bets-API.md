## RMD Bets API

RMD Bets API allows a bookmaker's system to send each accepted bet to RMD (Risk MD) in real time, instead of
uploading bets files. One request carries one single bet.

All requests must be authenticated using an API key in the `X-API-Key` HTTP header. Please contact your account
manager to receive your personal API key. This key is issued for RMD only: it is not the Oddsmarket `apiKey` used by
the other APIs of this wiki, and it is never sent as a query parameter.

RMD Bets API is versioned separately from Oddsmarket API v4. Its current version is `v1`.

### Base URL

* `https://rmd.oddsmarket.org`

### OpenAPI

* Swagger UI: `https://rmd.oddsmarket.org/swagger-ui.html`
* OpenAPI document (JSON): `https://rmd.oddsmarket.org/v3/api-docs`

## Send a bet

```http request
POST /api/v1/bets
X-API-Key: YOUR_API_KEY
Content-Type: application/json

{
  "betId": "B-1001",
  "playerId": "P-77",
  "placedAt": 1794492207000,
  "rawEventId": "ev-55012",
  "rawOutcomeId": "oc-9931",
  "eventMode": "LIVE",
  "stake": 25.0,
  "marketOutcomes": [
    {
      "rawOutcomeId": "oc-9931",
      "odds": 1.95
    },
    {
      "rawOutcomeId": "oc-9932",
      "odds": 3.4
    },
    {
      "rawOutcomeId": "oc-9933",
      "odds": 4.1
    }
  ]
}
```

| Field          | Description                                                                                                                                   | [Type](https://mariadb.com/kb/en/data-types/) | Required |
|----------------|-----------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|----------|
| betId          | ID of the bet in your system, unique among your bets. Maximum 255 characters                                                                  | VARCHAR                                       | Yes      |
| playerId       | ID of the player (your customer) who placed the bet. Maximum 50 characters                                                                    | VARCHAR                                       | Yes      |
| placedAt       | Time when you accepted the bet (milliseconds since epoch)                                                                                     | BIGINT                                        | Yes      |
| rawEventId     | ID of the event in your system. Maximum 255 characters                                                                                        | VARCHAR                                       | Yes      |
| rawOutcomeId   | ID of the outcome the bet was placed on, in your system. Maximum 255 characters                                                               | VARCHAR                                       | Yes      |
| eventMode      | Either `LIVE` or `PREMATCH`, in capital letters: whether the bet was accepted on a live or on a prematch event                                | VARCHAR                                       | Yes      |
| marketOutcomes | Outcomes of the bet's market with the odds you offered when you accepted the bet. Must contain at least the outcome the bet was placed on     | [MarketOutcome](#marketoutcome)[]             | Yes      |
| stake          | Stake of the bet. Must be `0` or greater, use `0` for a free bet. May be omitted if you do not share stakes                                   | FLOAT                                         | No       |

* Only single bets are accepted. Split a combo bet into its single bets and send each of them with its own `betId`.
* Send each bet right after you accept it. The API is designed for real-time delivery, one bet per request.
* Send in `marketOutcomes` every outcome of the market the bet was placed on, including the outcome of the bet itself
  (`rawOutcomeId`). For example, for a bet on the home win in a 1X2 market send the home win, the draw and the away
  win. A request without the bet's own outcome is rejected. The API does not detect other missing outcomes, so make
  sure that the list is complete.
* The odds of the bet are the `odds` of its own outcome in `marketOutcomes`. There is no separate field for them.
* Each `rawOutcomeId` may appear in `marketOutcomes` only once.
* A blank string in a required field is rejected like a missing value.
* Fields that are not listed in the table above are ignored.

### Response

A successfully stored bet is confirmed with HTTP status `200` and an empty response body.

A bet is stored only once per `betId`. When you send a `betId` that RMD has already stored for you, the response is
the same `200`, and the bet stored first stays unchanged, even if the new request carries other data. This makes
retries safe: if you received no response, or received `500`, send the same request again. `betId` values are compared
ignoring letter case, so `aB1` and `Ab1` are the same bet.

### Errors

Every error response has a JSON body with the [Error](#error) object.

| HTTP status | Description                                                                                          | What to do                                                           |
|-------------|------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|
| 400         | The request cannot be read as a bet, or some of its fields are missing or invalid. Nothing is stored | Fix the request. Sending the same request again gives the same error |
| 401         | The `X-API-Key` header is missing, or the API key is unknown. Nothing is stored                      | Check your API key                                                   |
| 500         | The bet was not stored because of an internal error                                                  | Send the same request again later                                    |

Invalid fields (HTTP status `400`). All invalid fields of the request are listed in one response:

```json
{
  "message": "Bet validation failed",
  "fieldErrors": {
    "eventMode": [
      "value must be one of LIVE, PREMATCH"
    ],
    "marketOutcomes": [
      "must be greater than 1"
    ],
    "playerId": [
      "must not be blank"
    ]
  }
}
```

* A value of a wrong JSON type (for example, `placedAt` sent as `"2026-11-12T14:03:27Z"`) is reported alone. The
  other invalid fields of the same request are reported after this value is fixed.
* Errors of any element of `marketOutcomes` are reported under the `marketOutcomes` key.
* The texts in `message` and `fieldErrors` are intended for a developer. Do not parse them in your code.

Empty body, invalid JSON or a `Content-Type` other than `application/json` (HTTP status `400`):

```json
{
  "message": "Request cannot be read as a bet"
}
```

Missing or unknown API key (HTTP status `401`):

```json
{
  "message": "Missing or unknown API key"
}
```

Internal error (HTTP status `500`):

```json
{
  "message": "Something went wrong. Please try again later."
}
```

## curl example

```bash
curl -X POST 'https://rmd.oddsmarket.org/api/v1/bets' \
  -H 'X-API-Key: YOUR_API_KEY' \
  -H 'Content-Type: application/json' \
  -d '{
    "betId": "B-1001",
    "playerId": "P-77",
    "placedAt": 1794492207000,
    "rawEventId": "ev-55012",
    "rawOutcomeId": "oc-9931",
    "eventMode": "LIVE",
    "stake": 25.0,
    "marketOutcomes": [
      {"rawOutcomeId": "oc-9931", "odds": 1.95},
      {"rawOutcomeId": "oc-9932", "odds": 3.4},
      {"rawOutcomeId": "oc-9933", "odds": 4.1}
    ]
  }'
```

## Types

### MarketOutcome

| Field        | Description                                                | [Type](https://mariadb.com/kb/en/data-types/) | Required |
|--------------|------------------------------------------------------------|-----------------------------------------------|----------|
| rawOutcomeId | ID of the outcome in your system. Maximum 255 characters   | VARCHAR                                       | Yes      |
| odds         | Decimal odds of the outcome. Must be greater than `1`      | FLOAT                                         | Yes      |

### Error

| Field       | Description                                                                                     | [Type](https://mariadb.com/kb/en/data-types/) | Optional |
|-------------|-------------------------------------------------------------------------------------------------|-----------------------------------------------|----------|
| message     | Description of the error                                                                        | VARCHAR                                       | No       |
| fieldErrors | Reasons why the fields are invalid. Present only when the request has missing or invalid fields | Map from field name (VARCHAR) to VARCHAR[]    | Yes      |
