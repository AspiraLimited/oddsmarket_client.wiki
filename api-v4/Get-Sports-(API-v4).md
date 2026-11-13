Responses are gzip-compressed: send the `Accept-Encoding: gzip` header and decompress the response body, see [HTTP compression (gzip)](HTTP-compression-(API-v4)).

1) Send REST request to the following endpoint: `https://api-mst.oddsmarket.org/v4/sports`.
2) The response is an array of Sport objects. See the example below:
```
{
    "response":
        [
            {
                "name":"Baseball",
                "id":"1"
            },
            ...
        ]
}
```

| Name | Description                 | [Type](https://mariadb.com/kb/en/data-types/) | Example  |
|------|---------|-----------------|----------|
| id   | ID of a sport in our system | SMALLINT      | 1        |
| name | Name of a sport             | VARCHAR       | Baseball |

3) Map all sports you are interested in.