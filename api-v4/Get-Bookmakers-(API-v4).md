The `/v4/bookmakers` endpoint allows you to get a list of bookmakers available in the system.

1) Send REST request to the following endpoint: `https://api-mst.oddsmarket.org/v4/bookmakers`.
2) The response is an array of Bookmaker objects. See example below:


```
{
    "response":
        [
            {
                "id":"1",
                "name":"bookmaker1"
            },
            ...
        ]
}
```


| Name     | Description  | [Type](https://mariadb.com/kb/en/data-types/) | Example         |
|------------|----------|-------------------|---------|
| id         | ID of the bookmaker in our system         | SMALLINT        | 1                 |
| name | Name of the bookmaker in our system | STRING | Bookmaker1 |

3) Sign up to the odds feed of all bookmakers you are interested in.


