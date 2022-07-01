The `/v1/bookmakers` endpoint allows you to return the list of bookmakers available in the system.

1) Send REST request to the following endpoint: `https://api-mst.oddsmarket.org/v1/bookmakers`.
2) The response is an array of Bookmaker objects. See example below:


```
{
    "response":
        [
            {
                "id":"1",
                "name":"BookmakerName"
            },
            ...
        ]
}
```


| Name     | Description  | [Type](https://mariadb.com/kb/en/data-types/) | Example         |
|------------|----------|-------------------|---------|
| id         | ID of the bookmaker in our system         | SMALLINT        | 1                 |
| name | Name of the bookmaker in our system | STRING | BookmakerName |

3) Sign up to the odds feed of all bookmakers you are interested in.


