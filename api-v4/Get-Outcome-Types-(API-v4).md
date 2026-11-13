Responses are gzip-compressed: send the `Accept-Encoding: gzip` header and decompress the response body, see [HTTP compression (gzip)](HTTP-compression-(API-v4)).

1) Send REST request to the following endpoint: https://api-mst.oddsmarket.org/v4/bet_types.
2) The response is an array of BetType objects. See the example below:
```
{
    "response":
        [
            {
                 "changeSign":"false",
                 "name":"ML1",
                 "reverseId":"2",
                 "description":"Home team wins (with overtime)",
                 "id":"1"
            },
            ...
        ]
}
```

| Name      | Description                       | [Type](https://mariadb.com/kb/en/data-types/) | Example         |
|---|-----------------|-------------------|---------|
| id          | ID of an outcome type in our system | SHORTINT        | 1 |
| changeSign  | When constructing a reverse outcome: change sign of the marketAndBetTypeParam value | BOOLEAN         | false             |
| name        | Short name of an outcome type       | VARCHAR         | ML1               |
| reverseId   | When constructing a reverse outcome: ID of a reverse betType | SHORTINT    | 2               |
| description | Full name of an outcome type        | VARCHAR         | Home team wins (with overtime) |

3) Map all outcome types you are interested in.


