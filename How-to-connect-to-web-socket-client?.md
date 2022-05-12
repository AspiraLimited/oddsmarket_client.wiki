Connect to the following URL: `wss://api-pr.oddsmarket.org/v3/odds_ws`

Authorize with the following message:

    {"msg":"API_KEY","cmd":"AUTHORIZATION"}

Subscribe to the feed with the following message:

    {"msg":{"bookmakerIds":[1,2,3,4...]},"cmd":"SUBSCRIBE"}