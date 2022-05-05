1) Send REST request to the following endpoint: https://api-mst.oddsmarket.org/v1/periodName?identifier={identifier}&sportId={sportId}.<br>

2) Identifier value should be taken from the following dictionary:

3) Get the following response object:

{
         "name":"Baseball",<br>
         "id":"1"
}

|*Name*|*Description*|*Type*|*Example*|
|name|Name of a sport|string|Baseball|
|id|ID of a sport in our system|integer|1|

3) Map all periodIds you are interested in.