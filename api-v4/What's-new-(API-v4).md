# API v3 vs API v4 changes 

## Websocket data commands renamed

* `odds` -> `outcomes`
* `bookmakerevents` -> `bookmaker_events`
* `removed` -> `bookmaker_events_removed`

## Websocket `fields` message structure changed

Object `Odd` was renamed to`Outcome`

## `Outcome` message fields

* `odd` renamed to `odds`
* `oddLay` renamed to `oddsLay`
* `marketAndBetTypeTitle`: removed
* `betCombination`: removed
* `betCombinationId`: removed
* `isLay`: new field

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