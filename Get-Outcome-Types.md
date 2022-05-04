1) Send REST request to the following endpoint: https://api-mst.oddsmarket.org/v1/bet_types.
2) Get the following response object:

{
         "changeSign":false,<br>
         "name":"ML1",<br>
         "reverseId":2,<br>
         "description":"Home team wins (with overtime)",<br>
         "id":1
}

|*Name*|*Description*|*Type*|*Example*|
|changeSign|???|bool|false|
|name|Short name of an outcome type|string|ML1|
|reverseId||integer|2|
|description|Full name of an outcome type|string|European Handicap|
|id|ID of an outcome type in our system|string|European Handicap|

3) Map all outcome types you are interested in.


