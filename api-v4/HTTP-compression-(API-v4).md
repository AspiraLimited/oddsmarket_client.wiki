## HTTP compression (gzip)

Oddsmarket REST API responses are gzip-compressed. Every HTTP client that calls the REST API **must**:

1. send the `Accept-Encoding: gzip` request header;
2. decompress the response body according to the `Content-Encoding` response header.

Compressed responses are 8 to 30 times smaller depending on the endpoint, so downloads are faster and you use less
bandwidth. Response content and the API itself do not change.

### Timeline

Today the API returns a compressed response only when the request contains the `Accept-Encoding` header.

Starting from **1 December 2026** (planned date) the API will return gzip-compressed responses by default for all HTTP
requests, including requests without an `Accept-Encoding` header. A client that does not decompress the response body
will not be able to parse responses after that date. You can switch now: compressed responses are already available.

### How to enable gzip in popular HTTP clients

In most HTTP libraries this is a one-line setting, and several of them have compression enabled by default.

| HTTP client                         | What to do                                                                                                                                                      |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| curl (command line)                 | `curl --compressed ...`                                                                                                                                         |
| PHP cURL                            | `curl_setopt($ch, CURLOPT_ENCODING, "");`                                                                                                                       |
| PHP Guzzle                          | `'headers' => ['Accept-Encoding' => 'gzip'], 'decode_content' => true`                                                                                          |
| Python `requests`, `httpx`          | Enabled by default, no changes needed                                                                                                                           |
| Node.js `axios`                     | Send the `Accept-Encoding: gzip` header (recent versions do it by default) and check that the response body is decompressed                                     |
| Node.js `fetch` / `undici`          | Enabled by default, no changes needed                                                                                                                           |
| Java 11+ `java.net.http.HttpClient` | Send the `Accept-Encoding: gzip` header and wrap the body in `GZIPInputStream` when `Content-Encoding` is `gzip`: the client does not decompress by itself       |
| Java OkHttp                         | Enabled by default, no changes needed                                                                                                                           |
| Java Apache HttpClient 4.x / 5.x    | Enabled by default (`HttpClients.createDefault()`), unless content compression was disabled explicitly                                                          |
| Go `net/http`                       | Enabled by default, unless you set the `Accept-Encoding` header yourself or use `DisableCompression`                                                            |
| .NET `HttpClient`                   | `new HttpClientHandler { AutomaticDecompression = DecompressionMethods.GZip }`                                                                                  |
| Oddsmarket Java client library      | Supported since `client` version 4.8.6, see [Odds feed Java client integration example](Odds-feed-Java-client-integration-example-(API-v4))                     |

### How to check that your integration receives compressed responses

Check it inside your application: log the `Content-Encoding` header of a response and make sure the body is
parsed correctly. Note that some libraries remove the `Content-Encoding` header after decompressing the body
transparently (for example OkHttp and Go `net/http`); for them rely on the library setting from the table above
or capture the traffic with a debugging proxy and look at the raw response headers.

If in doubt, ask your account manager: we can see on our side whether requests made with your API key receive
compressed responses.

### WebSocket feeds

WebSocket feeds are not affected: they already use the `permessage-deflate` extension, see
[Odds feed WS API](Odds-feed-WS-API-(API-v4)) and [Trading feed WS API](Trading-feed-WS-API-(API-v4)).
