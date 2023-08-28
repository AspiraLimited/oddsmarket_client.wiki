# API v3 vs API v4 changes 

## Websocket data commands renamed

* `odds` -> `outcomes`
* `bookmakerevents` -> `bookmaker_events`
* `removed` -> `bookmaker_events_removed`

## Websocket `fields` message structure changed

Object `Odd` was renamed to`Outcome`

## `BookmakerEvent` message fields

* `eventHomeId`, `eventHome`, `eventAwayId`, `eventAway` fields added
* fields `players` added

## `Outcome` message fields

* `odd` renamed to `odds`
* `oddLay` renamed to `oddsLay`
* `marketAndBetTypeTitle`: removed
* `betCombination`: removed
* `betCombinationId`: removed
* `isLay`: new field
* `periodId`: removed
* `periodIdentifier`: new field (replaces periodId)

## Arbs request parameters added

* `minAge`: new field
* `maxAge`: new field
* `onlyTwoWayArbs`: new field
* `minMiddle`: new field
* `maxMiddle`: new field
* `arbAgeDesc`: new 'sortBy' parameter value
  
## Arbs response fields changed

* `koef` renamed to `odds`
* `koefLay` renamed to `oddsLay`
* `startedAt` renamed to `startDatetime`
* `periodId` field is replaced with `periodIdentifier` field
* `periods` map is indexed by `periodIdentifier` value (was indexed by `periodId` value)
* `createdAt`, `updatedAt`: unit changed from seconds to milliseconds
* more outcome-identifying fields were added to the Bet object:
  * marketAndBetTypeId
  * marketAndBetTypeParam
  * periodIdentifier
  * periodName
  * playerId1
  * playerName1
  * playerId2
  * playerName2
  

## API endpoints versioning

Before API v4 Oddsmarket API had individual endpoint versioning.
Starting from v4 all API endpoints have API version in URL.

## Client JAR versioning

Client version layout:

`API version`.`Major version`.`Minor version`

Where:

### `API version`

Version that is used in `/vX/` part of API endpoints.

### `Major version`

Set to 0 after API version change. Incremented on breaking changes.

### `Minor version`

Set to 0 after major version change. Incremented on non-breaking changes and bugfixes.