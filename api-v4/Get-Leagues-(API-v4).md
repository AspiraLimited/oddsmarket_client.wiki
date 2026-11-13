## Leagues

* Live: `https://api-lv.oddsmarket.org/v4/leagues?sportId={sportId}&countryId={countryId}`
* Prematch: `https://api-pr.oddsmarket.org/v4/leagues?sportId={sportId}&countryId={countryId}`

Responses are gzip-compressed: send the `Accept-Encoding: gzip` header and decompress the response body, see [HTTP compression (gzip)](HTTP-compression-(API-v4)).

| Name        | Description                                                                                                                                              | [Type](https://mariadb.com/kb/en/data-types/) | Required |
|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|----------|
| sportId     | [Sport ID](Get-Sports-(API-v4))                                                                                                                          | SMALLINT                                      | *No      |
| countryId   | [Country ID](Get-Countries-(API-v4))                                                                                                                     | SMALLINT                                      | *No      |
| bookmakerId | [Bookmaker IDs](Get-Bookmakers-(API-v4)). If this parameter is set, the API will return system leagues linked to the leagues of the specified bookmaker. | SMALLINT                                      | No       |

**&ast;** at least one of sportId or countryId parameter is required.

Returns ARRAY of [League](#League-object) objects.

Response example:

Without `bookmakerId` parameter:

```json lines
[
  {
    "id": 3994,
    "name": "Spain. Cup",
    "sportId": 7,
    "countryId": 7,
    "countryIso3Code": "ESP",
  }
]
```

With `bookmakerId` parameter:

```json lines
[
  {
    "id": 3994,
    "name": "Spain. Cup",
    "sportId": 7,
    "countryId": 7,
    "countryIso3Code": "ESP",
    "bookmakerLeagues": [
      {
        "id": 17725,
        "leagueId": 3994,
        "sportId": 7,
        "name": "Spain. Cup. 1/16",
        "woman": false,
        "youth": false,
        "skip": false
      }
    ]
  }
]
```

## Leagues By IDs

* Live: `https://api-lv.oddsmarket.org/v4/leagues/{leagueIds}`
* Prematch: `https://api-pr.oddsmarket.org/v4/leagues/{leagueIds}`

| Name        | Description                                                                                                                                              | [Type](https://mariadb.com/kb/en/data-types/) | Required |
|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|----------|
| leagueIds   | Comma-separated list of league IDs                                                                                                                       | SMALLINT[]                                    | Yes      |
| bookmakerId | [Bookmaker IDs](Get-Bookmakers-(API-v4)). If this parameter is set, the API will return system leagues linked to the leagues of the specified bookmaker. | SMALLINT                                      | No       |

Returns ARRAY of [League](#League-object) objects.

Response example:

Without `bookmakerId` parameter:

```json lines
[
  {
    "id": 3994,
    "name": "Spain. Cup",
    "sportId": 7,
    "countryId": 7,
    "countryIso3Code": "ESP",
  }
]
```

With `bookmakerId` parameter:

```json lines
[
  {
    "id": 3994,
    "name": "Spain. Cup",
    "sportId": 7,
    "countryId": 7,
    "countryIso3Code": "ESP",
    "bookmakerLeagues": [
      {
        "id": 17725,
        "leagueId": 3994,
        "sportId": 7,
        "name": "Spain. Cup. 1/16",
        "woman": false,
        "youth": false,
        "skip": false
      }
    ]
  }
]
```

## Search Bookmaker Leagues

**Base URL**

* **Live**: `https://api-lv.oddsmarket.org`
* **Prematch**: `https://api-pr.oddsmarket.org`

```http request
POST /v4/leagues/find_by_bk_league_names
```

**Request body**

| Name        | Description                                                     | [Type](https://mariadb.com/kb/en/data-types/) | Required |
|-------------|-----------------------------------------------------------------|-----------------------------------------------|----------|
| bookmakerId | [Bookmaker IDs](Get-Bookmakers-(API-v4))                        | SMALLINT                                      | Yes      |
| sportId     | [Sport ID](Get-Sports-(API-v4))                                 | SMALLINT                                      | Yes      |
| leagueNames | A list of bookmaker league names (maximum 1000) to be searched. | ARRAY OF TEXT                                 | Yes      |

**Request example**

```json lines
{
  "bookmakerId": 6,
  "sportId": 7,
  "leagueNames": [
    "AFC Challenge League. Group stage",
    "AFC Challenge League. Qualifying stage"
  ]
}
```

Returns ARRAY of [BookmakerLeagueWithLeague](#BookmakerLeagueWithLeague-object) objects.

**Response example**

```json lines
[
  {
    "bookmakerLeague": {
      "id": 126455672,
      "leagueId": 28710,
      "sportId": 7,
      "name": "AFC Challenge League. Group stage",
      "woman": false,
      "youth": false,
      "skip": false
    },
    "league": {
      "id": 28710,
      "name": "Asia. AFC Challenge League",
      "sportId": 7,
      "countryId": 32,
      "countryIso3Code": ""
    }
  },
  {
    "bookmakerLeague": {
      "id": 126096313,
      "leagueId": 28710,
      "sportId": 7,
      "name": "AFC Challenge League. Qualifying stage",
      "woman": false,
      "youth": false,
      "skip": false
    },
    "league": {
      "id": 28710,
      "name": "Asia. AFC Challenge League",
      "sportId": 7,
      "countryId": 32,
      "countryIso3Code": ""
    }
  }
]
```

### Response schema

#### League object:

| Name             | Description                                                                                                                                           | [Type](https://mariadb.com/kb/en/data-types/)       | Example                 |
|------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------|-------------------------|
| id               | Internal ID of a league in our system                                                                                                                 | INT                                                 | 3889                    |
| name             | Internal name of a league in our system                                                                                                               | VARCHAR                                             | England. Premier League |
| sportId          | [Sport ID](Get-Sports-(API-v4))                                                                                                                       | SMALLINT                                            | 7                       |
| countryId        | [Country ID](Get-Countries-(API-v4))                                                                                                                  | SMALLINT                                            | 5                       |
| countryIso3Code  | Country code as per [ISO 3166-1](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-3). Present only in case the league is limited to a specific country. | VARCHAR                                             | ENG                     |
| bookmakerLeagues | An optional array of bookmaker leagues linked to the system league                                                                                    | ARRAY of [BookmakerLeague](#BookmakerLeague-object) | []                      |

#### BookmakerLeague object:

| Name     | Description                                                                                                                                                      | [Type](https://mariadb.com/kb/en/data-types/) | Example          |
|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|------------------|
| id       | Internal ID of a bookmaker league in our system                                                                                                                  | INT8                                          | 17725            |
| leagueId | Internal ID of a [League](#League-object) in our system                                                                                                          | INT                                           | 3889             |
| sportId  | [Sport ID](../api-v3/Get-Sports-(API-v3))                                                                                                                        | SMALLINT                                      | 7                |
| name     | Bookmamer League name                                                                                                                                            | TEXT                                          | Spain. Cup. 1/16 |
| woman    | Specifies whether the league belongs to a women’s category.                                                                                                      | BOOLEAN                                       | FALSE            |
| youth    | Specifies whether the league belongs to a youth category.                                                                                                        | BOOLEAN                                       | TRUE             |
| skip     | Whether system events should be created from this bookmaker league or not. If set false - our system does not have events created based on this bookmaker league | BOOLEAN                                       | FALSE            |

#### BookmakerLeagueWithLeague object:

| Name            | Description                           | [Type](https://mariadb.com/kb/en/data-types/) | 
|-----------------|---------------------------------------|-----------------------------------------------|
| bookmakerLeague | Internal ID of a league in our system | [BookmakerLeague](#BookmakerLeague-object)    |
| league          | Nullable link to system league        | [League](#League-object)                      |
