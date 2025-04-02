## What is DirectLink?

DirectLink is a feature of the Oddsmarket API that provides data which can be used to construct URLs to specific betting
selections (outcomes) or events at bookmakers' and exchanges' websites. This allows for direct navigation to the
relevant betting page on the bookmaker's platform.

## API Context

DirectLink appears in several contexts within the Oddsmarket APIs:

### BookmakerEvent Object

The directLink property in a BookmakerEvent object encodes data about the event that can be used to construct a URL that
leads to that event on the bookmaker's website.

### Outcome/Odd Object

The directLink property in an Outcome/Odd object encodes data about the selection/outcome that can be used to construct
a link to the specific selection/outcome at the sportsbook's/exchange's website or betting request.

## Format and Parsing

The DirectLink format varies depending on the bookmaker and context. It typically contains identifiers and parameters
needed to construct the full URL to a specific betting selection or event.

There are several formats:

#### Pipe-separated values

Parameters are separated by the pipe character `|`. The parameters are individual for each bookmaker.

#### URL-encoded parameters

Parameters are URL-encoded and separated by the ampersand character `&`.
There may be parameters that are common for all bookmakers, as well as bookmaker-specific parameters.

### Non-breaking format changes

Your parser must tolerate following directLink format changes:

* adding new value to pipe-separated values at the end of the directLink string;
* adding new key-value pair to URL-encoded parameters;
* changing order of key-value pairs in URL-encoded parameters.

You **must** tolerate non-breaking format changes explained above, because such
changes will be performed without additional notice.
