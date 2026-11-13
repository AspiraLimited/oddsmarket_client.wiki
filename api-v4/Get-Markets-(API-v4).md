Responses are gzip-compressed: send the `Accept-Encoding: gzip` header and decompress the response body, see [HTTP compression (gzip)](HTTP-compression-(API-v4)).

1) Send REST request to the following endpoint: `https://api-mst.oddsmarket.org/v4/markets`.
2) The response is an array of Market objects. See the example below:

```
{
  "response": [
    {
      "id": 1,
      "title": "1X2",
      "shortTitle": "1X2",
      "needsValue": false,
      "deprecated": false
    },
    ...
  ]
}
```

| Name       | Description                                                                                                                                                          | [Type](https://mariadb.com/kb/en/data-types/) | Example           |
|------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|-------------------|
| id         | ID of the market in our system                                                                                                                                       | SMALLINT                                      | 1                 |
| shortTitle | Short name of the market in our system                                                                                                                               | VARCHAR                                       | EH                |
| title      | Full name of the market in our system                                                                                                                                | VARCHAR                                       | European Handicap |
| needsValue | Whether this markets has [MarketAndBetType parameter](https://github.com/AspiraLimited/oddsmarket_client/wiki/MarketAndBetType-parameter-(API-v4))                   | BOOLEAN                                       | true              |
| deprecated | Whether this market is deprecated. A deprecated market is no longer used. It is kept in this dictionary so that historical odds referencing it can still be decoded. | BOOLEAN                                       | false             |

3) Map all markets you are interested in.



