1) Send REST request to the following endpoint: `https://api-mst.oddsmarket.org/v1/periodName?identifier={identifier}&sportId={sportId}`.

2) Identifier value should be taken from the Odd object in the WebSocket feed. SportId value should be taken from bookmakerEvent.

3) You will get the periodName value in the response.