Data health request:
* Live: `GET https://api-lv.oddsmarket.org/v4/data_health?apiKey={apiKey}&bookmakerId={bookmakerId}`
* Prematch: `GET https://api-pr.oddsmarket.org/v4/data_health?apiKey={apiKey}&bookmakerId={bookmakerId}`

Responses are gzip-compressed: send the `Accept-Encoding: gzip` header and decompress the response body, see [HTTP compression (gzip)](HTTP-compression-(API-v4)).

## Request parameters
|Parameter|Description|[Type](https://mariadb.com/kb/en/data-types/)|Required|
|---|---|---|---|
|apiKey|Your secret oddsmarket API key|VARCHAR|true|
|bookmakerId|Bookmaker ID to calculate data health values|SMALLINT|true|

## URL example

`https://api-lv.oddsmarket.org/v4/data_health?apiKey=YOUR_API_KEY&bookmakerId=1`

## Response example

```json
{
    "bookmakerEventsCount": 65,
    "bookmakerEventsWithActiveOutcomesCount": 53,
    "outcomesCount": 1244
}
```

## Response schema

|Field|Description|[Type](https://mariadb.com/kb/en/data-types/)|
|---|---|---|
|bookmakerEventsCount|Number of active bookmaker events for the requested bookmaker|INT|
|bookmakerEventsWithActiveOutcomesCount|Number of active bookmaker events with active outcomes for the requested bookmaker|INT|
|outcomesCount|Number of active outcomes for the requested bookmaker|INT|

*It is recommended to pull this endpoint no more than once every 10 seconds (prematch) and 2 seconds (live)