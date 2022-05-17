### Include java client example:

```
<repositories>
  <repository>
    <id>oddsmarket_client-mvn-repo</id>
    <url>https://raw.github.com/AspiraLimited/oddsmarket_client/mvn-repo/</url>
    <snapshots>
      <enabled>true</enabled>
      <updatePolicy>always</updatePolicy>
    </snapshots>
  </repository>
</repositories>
<dependencies>
  <dependency>
      <groupId>com.aspiralimited.oddsmarket</groupId>
      <artifactId>client</artifactId>
      <version>0.8.3</version>
  </dependency>
</dependencies>
```

### Establish connection example:

```
client = OddsmarketClient.connect("wss://api-pr.oddsmarket.org/v3/odds_ws", "YOUR_API_KEY");
```
*wss://api-pr.oddsmarket.org/v3/odds_ws for prematch events*

*wss://api-lv.oddsmarket.org/v3/odds_ws for live events*

### Subscription example:

```
OddsmarketClient.Subscribe subscribe = new OddsmarketClient.Subscribe()
.bookmakerIds(2)
.sportIds(2);

client.subscribe(subscribe);
```

*Please read how to get a list of bookmakers from [here](https://github.com/AspiraLimited/oddsmarket_client/wiki/Get-bookmakers).*

*Please read how to get a list of sports from [here](https://github.com/AspiraLimited/oddsmarket_client/wiki/Get-Sports).*