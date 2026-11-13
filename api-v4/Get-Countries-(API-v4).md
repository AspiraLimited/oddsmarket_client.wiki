## Countries

`https://api-mst.oddsmarket.org/v4/countries?sportId={sportId}`

Responses are gzip-compressed: send the `Accept-Encoding: gzip` header and decompress the response body, see [HTTP compression (gzip)](HTTP-compression-(API-v4)).

| Name    | Description                                                                                                 | [Type](https://mariadb.com/kb/en/data-types/) | Required |
|---------|-------------------------------------------------------------------------------------------------------------|-----------------------------------------------|----------|
| sportId | Filter countries by available [leagues](Get-Leagues-(API-v4)) for specified [Sport ID](Get-Sports-(API-v4)) | SMALLINT                                      | No       |

Response example:

```json lines
[
  {
    "id": 2,
    "name": "Italy",
    "code": "it",
    "iso3Code": "ITA",
    "slug": "italy"
  }
]
```

| Name     | Description                                                                                | [Type](https://mariadb.com/kb/en/data-types/) | Optional |
|----------|--------------------------------------------------------------------------------------------|-----------------------------------------------|----------|
| id       | Country ID                                                                                 | SMALLINT                                      | No       |
| name     | Country name                                                                               | VARCHAR(255)                                  | No       |
| code     | Country code as per [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) | VARCHAR(2)                                    | No       |
| iso3Code | Country code as per [ISO 3166-1 alpha-3](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-3) | VARCHAR(3)                                    | Yes      |
| slug     | Country name in lowercase with spaces replaced by dashes (e.g. "new-zealand")              | VARCHAR(255)                                  | Yes      |

## Countries By IDs

`https://api-mst.oddsmarket.org/v4/countries/{countryIds}`

| Name       | Description                         | [Type](https://mariadb.com/kb/en/data-types/) | Required |
|------------|-------------------------------------|-----------------------------------------------|----------|
| countryIds | Comma-separated list of country IDs | SMALLINT[]                                    | Yes      |

Response example:

```json lines
[
  {
    "id": 2,
    "name": "Italy",
    "code": "it",
    "iso3Code": "ITA",
    "slug": "italy"
  }
]
```
