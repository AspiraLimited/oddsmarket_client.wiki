1) Send REST request to the following endpoint: https://api-mst.oddsmarket.org/v1/bet_types.
2) Get the following response object:
<pre>
{
         "changeSign":"false",
         "name":"ML1",
         "reverseId":"2",
         "description":"Home team wins (with overtime)",
         "id":"1"
}
</pre>

| *Name*      | *Description*                       | [*Type*](https://mariadb.com/kb/en/data-types/) | *Example*         |
|-------------|-------------------------------------|-------------------------------------------------|-------------------|
| id          | ID of an outcome type in our system | SHORTINT                                        | European Handicap |
| changeSign  | ???                                 | BOOLEAN                                         | false             |
| name        | Short name of an outcome type       | VARCHAR                                         | ML1               |
| reverseId   || SHORTINT                            | 2                                               |
| description | Full name of an outcome type        | VARCHAR                                         | European Handicap |

3) Map all outcome types you are interested in.


