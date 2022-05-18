1) Send REST request to the following endpoint: 
* Prematch data: `https://api-pr.oddsmarket.org/v1/internal_events/{eventIds}`
* Live data: `https://api-lv.oddsmarket.org/v1/internal_events/{eventIds}`

  where `{eventIds}` is a comma-separated list of IDs

EventId value should be taken from bookmakerEvent.eventId from the [websocket feed](https://github.com/AspiraLimited/oddsmarket_client/wiki/Push-contract-(Odds-and-bookmakerEvent-updates)).

2) Get the array of the following response objects:

Event object example:

    {
        "id": 41322029,
        "name": "UCAM Murcia - CAI Zaragoza",
        "sportId": 2,
        "leagueId": 4729,
        "startDatetime": 1652553900000
    }

| Name     | Description                                     | [Type](https://mariadb.com/kb/en/data-types/) | Example                    |
|----------|-------------------------------------------------|---|------|
| id       | Internal ID of a sports event in our system     | LONG         | 41322029                   |
| name     | Internal name of a sports event in our system   | VARCHAR      | UCAM Murcia - CAI Zaragoza |
| sportId  | [Sport ID](Get-Sports)                         | SHORTINT     | 2                          |
| leagueId | Internal [league ID](Get-Leagues) in our system | INT          | 4729                        |
| startDatetime  | Planned date/time of match start                | LONG (milliseconds from epoch)                  | 1652553900000 |

3. Query example:

```
https://api-pr.oddsmarket.org/v1/internal_events/361424334,373768726,373761742
```