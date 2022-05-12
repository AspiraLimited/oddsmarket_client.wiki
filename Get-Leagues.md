1) Send REST request to the following endpoint: 
Prematch data: `https://api-pr.oddsmarket.org/v1/leagues/1,2,3`
Live data: `https://api-lv.oddsmarket.org/v1/leagues/1,2,3`

2) Get the following response object:

League object example:
    {
        TBD
    }

| *Name* | *Description*                           | [*Type*](https://mariadb.com/kb/en/data-types/) | *Example*        |
|--------|-----------------------------------------|-------------------------------------------------|------------------|
| id     | Internal ID of a league in our system   | INT                                             | 5                |
| name   | Internal name of a league in our system | VARCHAR                                         | Champions league |

3) Map all leagues you are interested in.