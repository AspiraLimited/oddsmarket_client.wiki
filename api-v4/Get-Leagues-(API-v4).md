1) Send REST request to the following endpoint: 
* Prematch data: `https://api-pr.oddsmarket.org/v1/leagues/{leagueIds}`
* Live data: `https://api-lv.oddsmarket.org/v1/leagues/{leagueIds}`

  where `{leagueIds}` is a comma-separated list of league IDs

2) The response is an array of League objects. See example below: 

```
[
    {
        "id": 3889,
        "name": "England. Premier League",
        "sportId": 7,
        "countryIso3Code": "ENG"
    }
]
```

| Name | Description   | [Type](https://mariadb.com/kb/en/data-types/) | Example        |
|--------|-----------|-------------------|--------|
| id     | Internal ID of a league in our system   | INT             | 3889                |
| name   | Internal name of a league in our system | VARCHAR         | England. Premier League |
| sportId   | [Sport ID](Get-Sports-(API-v3)) | SHORTINT         | 7 |
| countryIso3Code   | Country code as per [ISO 3166-1](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-3). Present only in case the league is limited to a specific country. | VARCHAR         | ENG |

3) Map all leagues you are interested in.