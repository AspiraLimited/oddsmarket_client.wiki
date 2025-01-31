This is the manual on how to check your connection using your browser.
This will allow to exclude the potential negative influence of poor connection quality on client application integration experience.

Steps:
1. Open browser-based websocket tester, for example this one: https://www.piesocket.com/websocket-tester. Alternatives: https://websocketking.com/, https://ws-playground.netlify.app/.
2. Location = `wss://api-pr.oddsmarket.org/v4/odds_ws`
    press Connect
3. Message = `{"msg":"your API key","cmd":"authorization"}`
    press Send
4. Message = `{"msg":{"bookmakerIds":[1]},"cmd":"subscribe"}`
    press Send
5. Measure the connection uptime until it drops.

The connection uptime can be also checked in the developer's console in Chrome in the Network tab (the Development 
tools console should be opened before the start).

If you experience websocket disconnects in your oddsmarket client application, but no (or much less) disconnects 
are experienced in the browser, then it's likely that your connection quality and server are good, and research 
scope may be reduced to client application. 
