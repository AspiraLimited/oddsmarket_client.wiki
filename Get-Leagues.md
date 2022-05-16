1) Send REST request to the following endpoint: 
* Prematch data: `https://api-pr.oddsmarket.org/v1/leagues/{eventIds}`
* Live data: `https://api-lv.oddsmarket.org/v1/leagues/{eventIds}`

  where `{eventIds}` is a comma-separated list of IDs

2) Get the following response object:

League object example:

    {
        "id": 1,
        "name": "Premier League",
        "sportId": 7,
        "countryIso3Code": "GBR"
    }

| Name | Description   | [Type](https://mariadb.com/kb/en/data-types/) | Example        |
|--------|-----------|-------------------|--------|
| id     | Internal ID of a league in our system   | INT             | 5                |
| name   | Internal name of a league in our system | VARCHAR         | Champions league |
| sportId   | [Sport ID](Get-Sports) | SHORTINT         | 7 |
| countryIso3Code   | Country code as per [ISO 3166-1](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-3). Present only in case the league is limited to a specific country. | VARCHAR         | GBR |

3) Map all leagues you are interested in.