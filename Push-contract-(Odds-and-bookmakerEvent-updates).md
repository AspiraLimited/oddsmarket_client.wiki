
BookmakerEvent is the object that contains information about the sports event on a site of a specific bookmaker.

"BookmakerEvent" fields:


| *Name*       | *Description*                                                                                          | [*Type*](https://mariadb.com/kb/en/data-types/) | *Example*            |
|--------------|--------------------------------------------------------------------------------------------------------|-------------------------------------------------|----------------------|
| id           | Internal ID of the URL of the page on bookmaker's website                                              | BIGINT                                          ||
| bookmakerId  | ID of the bookmaker in our system.                                                                     | SMALLINT                                        ||
| active       | Status of the event. True means that the event is running, and false means that the event is finished. | BOOLEAN                                         ||
| eventId      | Internal ID of the event in our system                                                                 | BIGINT                                          ||
| name         | Event name taken from the bookmaker                                                                    | VARCHAR                                         ||
| nameRu       | Event name in Russian taken from the bookmaker (if exists)                                             | VARCHAR                                         ||
| swapTeams    | Returns true if team names are swapped in a fixture event (mostly valid for some American sports).     | BOOLEAN                                         ||
| currentScore | Returns scores for Live events                                                                         | VARCHAR                                         | "1:0 (6:2, 1:2) 0:0" |
| startedAt    | Event start timestamp                                                                                  | LONG (milliseconds from epoch)                  | 1652250600000        |
| sportId      | ID of a sport in our system                                                                            | SMALLINT                                        ||
| sportName    | Name of a sport in our system                                                                          | VARCHAR                                         | Baseball             |
| leagueName   | Name of a league in our system                                                                         | VARCHAR                                         | Champions league     |
| rawId        | ID of the event in bookmaker's system                                                                  | VARCHAR                                         ||
| directLink   | Shows the id of the event that can be used to form a URL that leads to an event                        | VARCHAR                                         ||
| updatedAt    | Shows the timestamp when the last update was made                                                      | LONG (milliseconds from epoch)                  | 1652250598516        |


"Odd" is the object that contains information about an outcome (selection).


"Odd" fields:

| *Name*                         | *Description*                                                                                                                                                     | [*Type*](https://mariadb.com/kb/en/data-types/) | *Example*     |
|--------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------|---------------|
| id                             | ID of the outcome in our system                                                                                                                                   | VARCHAR                                         ||
| bookmakerEventId               | ID of the event in bookmaker's system                                                                                                                             | BIGINT                                          ||
| periodIdentifier               | Identifies different groups of period names. One can create own period names or do translations with use of this property. See detailed example under this table. | SMALLINT                                        | 2             |
| periodName                     | Returns the period name how it is defined in our system.                                                                                                          | VARCHAR                                         | match         |
| betCombinationId               | being deprecated                                                                                                                                                  |||
| betCombination                 | being deprecated                                                                                                                                                  |||
| marketAndBetTypeId             || SMALLINT                                                                                                                                                          ||
| marketAndBetTypeTitle          || VARCHAR                                                                                                                                                           ||
| marketAndBetTypeParameterValue || FLOAT                                                                                                                                                             ||
| playerId1                      | Id of the first player/team in our system                                                                                                                         | INT                                             ||
| playerName1                    | Name of the first player/team in our system                                                                                                                       | VARCHAR                                         ||
| playerId2                      | Id of the second player/team in our system                                                                                                                        | INT                                             ||
| playerName2                    | Name of the second player/team in our system                                                                                                                      | VARCHAR                                         ||
| active                         | If true, identifies that this selection/outcome is closed                                                                                                         | BOOLEAN                                         ||
| odd                            | Odds value of this outcome. Decimal format.                                                                                                                       | FLOAT                                           ||
| oddLay                         | Lay odds value of this outcome. Valid only for betting exchanges                                                                                                  | FLOAT                                           ||
| marketDepth                    | Amount of best bid/ask position on exchange                                                                                                                       | FLOAT                                           ||
| directLink                     | Link to the selection/outcome at the sportsbook's/exchange's website                                                                                              | VARCHAR                                         ||
| updatedAt                      | Update date/time                                                                                                                                                  | LONG (milliseconds from epoch)                  | 1652250598516 |

*periodIdentifier examples:

Example identifier=0 for<br>
- football: periodName = "match"<br>
- hockey: periodName = "regular time"<br>

Example identifier=2 for<br>
- football: periodName = "2 time"<br>
- hockey: periodName = "2 period"