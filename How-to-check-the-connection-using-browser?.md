This is the manual on how to check your connection using your browser.
This will allow excluding the potential negative influence of your client application integration.

Steps:
1. Open the following page in your browser window https://www.piesocket.com/websocket-tester
2. Location = `wss://api-pr.oddsmarket.org/v3/odds_ws`
    press Connect
3. Message = `{"msg":"your API key","cmd":"AUTHORIZATION"}`
    press Send
4. Message = `{"msg":{"bookmakerIds":[1]},"cmd":"SUBSCRIBE"}`
    press Send
5. Measure the connection uptime until it drops.

The connection uptime can be also checked in the developer's console in Chrome in the Network tab (the Development tools console should be openned before the start).