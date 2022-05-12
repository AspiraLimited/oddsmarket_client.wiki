1) Send REST request to the following endpoint: https://api-mst.oddsmarket.org/v1/markets.
2) Get the following response object:

    {
        "id":"1",
        "shortTitle":"1X2",
        "title":"1X2"
    }

| *Name*     | *Description*                          | [*Type*](https://mariadb.com/kb/en/data-types/) | *Example*         |
|------------|----------------------------------------|-------------------------------------------------|-------------------|
| id         | ID of the market in our system         | SMALLINT                                        | 1                 |
| shortTitle | Short name of the market in our system | VARCHAR                                         | EH                |
| title      | Full name of the market in our system  | VARCHAR                                         | European Handicap |

3) Map all markets you are interested in.


