## Leagues

* Live: `https://api-lv.oddsmarket.org/v4/leagues?sportId={sportId}&countryId={countryId}`
* Prematch: `https://api-pr.oddsmarket.org/v4/leagues?sportId={sportId}&countryId={countryId}`

| Name      | Description                          | [Type](https://mariadb.com/kb/en/data-types/) | Required |
|-----------|--------------------------------------|-----------------------------------------------|----------|
| sportId   | [Sport ID](Get-Sports-(API-v4))      | SMALLINT                                      | *No      |
| countryId | [Country ID](Get-Countries-(API-v4)) | SMALLINT                                      | *No      |

**&ast;** at least one of these parameters is required.

Response example:

```json lines
[
  {
    "id": 3889,
    "name": "England. Premier League",
    "sportId": 7,
    "countryId": 5,
    "countryIso3Code": "ENG"
  }
]
```

## Leagues By IDs

* Live: `https://api-lv.oddsmarket.org/v4/leagues/{leagueIds}`
* Prematch: `https://api-pr.oddsmarket.org/v4/leagues/{leagueIds}`

| Name      | Description                        | [Type](https://mariadb.com/kb/en/data-types/) | Required |
|-----------|------------------------------------|-----------------------------------------------|----------|
| leagueIds | Comma-separated list of league IDs | SMALLINT[]                                    | Yes      |

Response example:

```json lines
[
  {
    "id": 3889,
    "name": "England. Premier League",
    "sportId": 7,
    "countryId": 5,
    "countryIso3Code": "ENG"
  }
]
```

| Name            | Description                                                                                                                                           | [Type](https://mariadb.com/kb/en/data-types/) | Example                 |
|-----------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|-------------------------|
| id              | Internal ID of a league in our system                                                                                                                 | INT                                           | 3889                    |
| name            | Internal name of a league in our system                                                                                                               | VARCHAR                                       | England. Premier League |
| sportId         | [Sport ID](Get-Sports-(API-v4))                                                                                                                       | SMALLINT                                      | 7                       |
| countryId       | [Country ID](Get-Countries-(API-v4))                                                                                                                  | SMALLINT                                      | 5                       |
| countryIso3Code | Country code as per [ISO 3166-1](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-3). Present only in case the league is limited to a specific country. | VARCHAR                                       | ENG                     |
