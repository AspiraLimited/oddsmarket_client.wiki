1) Send REST request to the following endpoint: `GET https://api-mst.oddsmarket.org/v1/players/{playerIds}?format={format}`.

Players' IDs should be taken from **Odd** object from websocket feed.
Format should be json (default) or xml (should be added to the request URL).

Example: 'https://api-mst.oddsmarket.org/v1/players/64,31'

2) In the response you will get the array of requested players:
```
[
   {
      "sportId": "31",
      "name": "Dahlmeier, Laura",
      "id": "4"
   }
]
```

| Name | Description                 | [Type](https://mariadb.com/kb/en/data-types/) | Example  |
|------|---------|-----------------|----------|
| sportId   | [ID of a sport](Get-Sports) in our system | LONG | 31 |
| name | Name of a player | string | Dahlmeier, Laura |
| id | Id of a player | LONG | 4 |

3) Map all players you are interested in.