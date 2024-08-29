## Countries

* Live: `https://api-lv.oddsmarket.org/v4/countries?sportId={sportId}`
* Prematch: `https://api-pr.oddsmarket.org/v4/countries?sportId={sportId}`

| Name    | Description                     | [Type](https://mariadb.com/kb/en/data-types/) | Required |
|---------|---------------------------------|-----------------------------------------------|----------|
| sportId | [Sport ID](Get-Sports-(API-v4)) | SMALLINT                                      | No       |

Response example:

```json lines
[
  {
    "id": 2,
    "name": "Italy",
    "code": "it",
    "slug": "italy"
  }
]
```

## Countries By IDs

* Live: `https://api-lv.oddsmarket.org/v4/countries/{countryIds}`
* Prematch: `https://api-pr.oddsmarket.org/v4/countries/{countryIds}`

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
    "slug": "italy"
  }
]
```
