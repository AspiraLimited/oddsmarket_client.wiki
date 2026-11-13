Responses are gzip-compressed: send the `Accept-Encoding: gzip` header and decompress the response body, see [HTTP compression (gzip)](HTTP-compression-(API-v4)).

1) Send REST request to the following endpoint: `GET https://api-mst.oddsmarket.org/v4/players/{playerIds}`.

Players' IDs should be taken from **Outcome** object from websocket feed.

Example: 'https://api-mst.oddsmarket.org/v4/players/2782231,2779116'

2) In the response you will get an array of requested players:
```
{
   "response": [
      {
         "sportId": "31",
         "name": "Dahlmeier, Laura",
         "id": "2782231"
      }
   ]
}
```

| Name | Description                 | [Type](https://mariadb.com/kb/en/data-types/) | Example  |
|------|---------|-----------------|----------|
| sportId   | [ID of a sport](Get-Sports-(API-v4)) in our system | SHORT | 31 |
| name | Name of a player | VARCHAR | Dahlmeier, Laura |
| id | Id of a player | BIGINT | 2782231 |

3) Map all players you are interested in.