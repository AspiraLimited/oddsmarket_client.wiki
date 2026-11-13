# Getting sport periods structure using REST endpoint
1) Send REST request to the following endpoint: `https://api-mst.oddsmarket.org/v4/periods?sportId=1,7`

Parameter `sportId` supports multiple comma-separated values, so periods structure of several sports could be retrieved by a single API call.
This endpoint supports both XML and JSON format, e.g. you can set query parameter `format=json` or `format=xml`

Responses are gzip-compressed: send the `Accept-Encoding: gzip` header and decompress the response body, see [HTTP compression (gzip)](HTTP-compression-(API-v4)).

## Examples

`sportId=2` (Basketball)

```json
{
   "sports":[
      {
         "sportId":2,
         "periods":[
            {
               "periodIdentifier":-200,
               "name":"To Win Outright"
            },
            {
               "periodIdentifier":-100,
               "name":"To Qualify"
            },
            {
               "periodIdentifier":-20,
               "name":"2nd Half + OT"
            },
            {
               "periodIdentifier":-1,
               "name":"Full time with overtimes"
            },
            {
               "periodIdentifier":0,
               "name":"Regular time"
            },
            {
               "periodIdentifier":1,
               "name":"1st Quarter",
               "nextPeriodIdentifier":2,
               "upperLevelPeriodIdentifier":10
            },
            {
               "periodIdentifier":2,
               "name":"2nd Quarter",
               "nextPeriodIdentifier":3,
               "upperLevelPeriodIdentifier":10
            },
            {
               "periodIdentifier":3,
               "name":"3rd Quarter",
               "nextPeriodIdentifier":4,
               "upperLevelPeriodIdentifier":20
            },
            {
               "periodIdentifier":4,
               "name":"4th Quarter",
               "upperLevelPeriodIdentifier":20
            },
            {
               "periodIdentifier":10,
               "name":"1st Half",
               "nextPeriodIdentifier":20
            },
            {
               "periodIdentifier":20,
               "name":"2nd Half"
            }
         ]
      }
   ]
}
```

# Getting period name using REST endpoint 
1) Send REST request to the following
   endpoint: `https://api-mst.oddsmarket.org/v4/periodName?identifier={periodIdentifier}&sportId={sportId}`.

2) periodIdentifier value should be taken from the Outcome object in the WebSocket feed. SportId value should be taken from
   bookmakerEvent.

3) You will get the periodName value in the response as plain response body text.

## Examples

| Input: periodIdentifier | Input: sportId | Result: periodName |
|-------------------------|----------------|--------------------|
| 0                       | 7 (Soccer)     | **match**          |
| 0                       | 6 (Hockey)     | **regular time**   |
| 2                       | 7 (Soccer)     | **2 time**         |
| 2                       | 6 (Hockey)     | **2 period**       |

## Table of period names and identifiers by each sport

Up-to-date table of periods is maintained in the document below:

https://docs.google.com/spreadsheets/d/1m_o1cPBYmoifL9hVRDzGeFsR07AC7yncuokSK-DGQxc/edit?usp=sharing
