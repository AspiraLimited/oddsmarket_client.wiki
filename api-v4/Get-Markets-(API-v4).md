1) Send REST request to the following endpoint: `https://api-mst.oddsmarket.org/v4/markets`.
2) The response is an array of Market objects. See the example below: 


```
{
    "response":
        [
            {
                "id":"1",
                "shortTitle":"1X2",
                "title":"1X2"
                "needsValue": false
            },
            ...
        ]
}
```


| Name     | Description  | [Type](https://mariadb.com/kb/en/data-types/) | Example         |
|------------|----------|-------------------|---------|
| id         | ID of the market in our system         | SMALLINT        | 1                 |
| shortTitle | Short name of the market in our system | VARCHAR         | EH                |
| title      | Full name of the market in our system  | VARCHAR         | European Handicap |
| needsValue | Whether this markets has [MarketAndBetType parameter](https://github.com/AspiraLimited/oddsmarket_client/wiki/MarketAndBetType-parameter-(API-v4)) | BOOLEAN | true |

3) Map all markets you are interested in.



