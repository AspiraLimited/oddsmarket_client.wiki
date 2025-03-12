This is the manual on how to check your connection using your browser.
This will allow to exclude the potential negative influence of poor connection quality on client application integration experience.

Steps:
1. Open browser-based websocket tester, for example this one: https://www.piesocket.com/websocket-tester. Alternatives: https://websocketking.com/, https://ws-playground.netlify.app/, https://websocketking.com/ (works quite fast)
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

### Performance issues with UI-clients

Please pay attention to the fact that using UI clients (including browser ones) is associated with a risk of delays while having heavy inbound traffic. For example, some subscribe requests (sports, bookmakers with lots of events, or subscriptions at prime time) produce a lot of inbound traffic. Most UI clients can not correctly handle it; usually, they render received messages with quite noticeable delays (it could take more than 30 seconds for the message to be rendered after it was received).

So, if you would like to test API using a browser and you are expecting or event just suspecting the presence of large incoming traffic, it is better to use CLI tools.


### Basic CLI testing in browser

You can test heavy inbound traffic using DevTools tab in your browser. 

1. Establishing connection
```
const ws = new WebSocket('wss://api-pr.oddsmarket.org/v4/odds_ws');
ws.onmessage = function (e) { console.log(e.data) };
```

2. Authorize

```
ws.send('{"msg":"put-your-api-key-here","cmd":"authorization"}');
```

3. Subscribe

```
ws.send('{"msg":{"bookmakerIds":[217]},"cmd":"subscribe"}');
```

4. Ping

```
ws.send('{"msg":"1","cmd":"ping"}');
```

5. Unsubscribe

```
ws.send('{"msg":"1","cmd":"unsubscribe"}');
```

![image](https://github.com/user-attachments/assets/c655adee-157c-4848-a154-d14d29e5780c)

