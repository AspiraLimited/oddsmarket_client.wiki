# Endpoint - download team logo image

1. Send GET request to the following URL: `https://api-mst.oddsmarket.org/v4/team/{teamId}/logo`
2. File download will start shortly

### Status Codes & Response Examples
#### 200 OK
There is logo in our system, file download will start shortly

#### 404 NOT FOUND
Either there is no such a team
```
{
  "type": "about:blank",
  "title": "404 NOT_FOUND",
  "status": 404,
  "detail": "Team not found",
  "instance": "/v4/team/0/logo"
}
```
_(response example when there is no team)_


or the team exists but there is no logo image for the team


```
{
  "type": "about:blank",
  "title": "404 NOT_FOUND",
  "status": 404,
  "detail": "Logo not found",
  "instance": "/v4/team/9/logo"
}
```
_(response example when the team exists, but there is no logo image_


