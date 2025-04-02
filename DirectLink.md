## Overview

DirectLink is a specialized feature of the Oddsmarket API that provides encoded data necessary for constructing URLs to specific betting selections (outcomes) or events at bookmakers' and exchanges' websites. This functionality enables direct navigation to relevant betting pages on bookmaker platforms.

## Implementation Context

The DirectLink property appears in multiple contexts throughout the Oddsmarket APIs:

### BookmakerEvent Object

In a `BookmakerEvent` object, the `directLink` property contains encoded data that enables the construction of a URL directing to the specific event on the bookmaker's website.

### Outcome/Odd Object

In an `Outcome/Odd` object, the `directLink` property contains encoded data that enables the construction of a URL directing to the specific selection or outcome at the sportsbook's/exchange's website, or for forming a betting request.

## Format Specifications

The DirectLink format varies by bookmaker and context. It contains identifiers and parameters required to construct a complete URL to a specific betting selection or event. The following formats are commonly used:

### 1. Non-encoded Single Value

This format consists of a single identifier with no additional encoding.

**Example:**
```
1555947309
```

### 2. Pipe-separated Values

In this format, parameters are separated by the pipe character (`|`). The meaning and position of each parameter is bookmaker-specific.

**Example:**
```
1555947309/1757929096||M|0/0/1/0/1.763?line=
```

### 3. URL-encoded Parameters

This format uses URL-encoded parameters separated by the ampersand character (`&`). Some parameters may be common across all bookmakers, while others are bookmaker-specific.

**Example:**
```
sportId=5&league=cile-doppi&countryId=8358&sport=tennis&eventName=kirkov-v-soto-m-britto-l-dutra-da-silva-d&country=Challenger&eventId=12965043&leagueId=537805
```

## Compatibility Requirements

### Handling Format Changes

Your parsing implementation **must** be designed to tolerate the following non-breaking format changes:

* Addition of new values at the end of pipe-separated directLink strings
* Conversion of non-encoded single values to pipe-separated values
* Addition of new key-value pairs to URL-encoded parameters
* Changes in the order of key-value pairs in URL-encoded parameters

**Important:** These format changes can occur without prior notification, making robust parsing implementation essential for maintaining compatibility with the Oddsmarket API.
