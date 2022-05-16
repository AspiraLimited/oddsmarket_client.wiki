1) Send REST request to the following endpoint: 
Prematch data: `https://api-pr.oddsmarket.org/v1/internal_events/1,2,3`
Live data: `https://api-lv.oddsmarket.org/v1/internal_events/1,2,3`

2) Get the following response object:

League object example:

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
| sportId  | Sport ID                                        | SHORTINT     | 2                          |
| leagueId | Internal [league ID](Get-Leagues) in our system | INT          | 4729                        |
| startDatetime  | Planned date/time of match start                | LONG (milliseconds from epoch)                  | 1652553900000 |

3) Map all leagues you are interested in.