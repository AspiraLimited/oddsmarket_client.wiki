This endpoint deals with `marketAndBetTypeId` and `marketAndBetTypeParam`. For more information about these concepts, see the [MarketAndBetType dictionary](MarketAndBetType-dictionary-(API-v4)) and [MarketAndBetType parameter](MarketAndBetType-parameter-(API-v4)) documentation.

**Note:** The response examples include comments in the format `// MarketCode(Parameter)` to help identify the specific market and bet type being referenced (e.g., `F2(2.5)` represents a specific formatted outcome).

Responses are gzip-compressed: send the `Accept-Encoding: gzip` header and decompress the response body, see [HTTP compression (gzip)](HTTP-compression-(API-v4)).

## One direct opposite

Get one direct opposite (marketAndBetTypeId, marketAndBetTypeParam) pair by given marketAndBetTypeId,
marketAndBetTypeParam

```http request
GET https://api-mst.oddsmarket.org/v4/outcomes/single_opposite?marketAndBetTypeId=17&marketAndBetTypeParam=-2.5
```

### Response:

```json5
// F2(2.5)
{
  "marketAndBetTypeId": 18,
  "marketAndBetTypeParam": 2.5
}
```

| Name        | Description             | [Type](https://mariadb.com/kb/en/data-types/) |
|-------------|-------------------------|-----------------------------------------------|
| root object | MarketAndBetType object | [MarketAndBetType](#MarketAndBetType)         |

## Multiple opposite

Get multiple opposite pairs (marketAndBetTypeId, marketAndBetTypeParam) by given marketAndBetTypeId,
marketAndBetTypeParam

```http request
GET https://api-mst.oddsmarket.org/v4/outcomes/multi_opposite?marketAndBetTypeId=5&marketAndBetTypeParam=1
```

### Response:

```json5
[
  // EHX(1)
  {
    "marketAndBetTypeId": 6,
    "marketAndBetTypeParam": 1
  },
  // EH2(-1)
  {
    "marketAndBetTypeId": 7,
    "marketAndBetTypeParam": -1
  }
]
```

| Name        | Description                      | [Type](https://mariadb.com/kb/en/data-types/) |
|-------------|----------------------------------|-----------------------------------------------|
| root object | List of MarketAndBetType objects | [MarketAndBetType](#MarketAndBetType)[]       |

## Outcomes grouped by market

Given outcomes and their multi-opposite outcomes grouped by market with extra market properties.
Input parameter is a batch of (marketAndBetTypeId, marketAndBetTypeParam) pairs.

```http request
POST https://api-mst.oddsmarket.org/v4/outcomes/group_by_market
Content-Type: application/json

[
    {
        "marketAndBetTypeId": 1
    },
    {
        "marketAndBetTypeId": 5,
        "marketAndBetTypeParam": 1
    },
    {
      "marketAndBetTypeId": 17,
      "marketAndBetTypeParam": -2.5
    }
]
```

### Response:

```json5
{
  // marketTitle[/marketParam]
  "F/-2.5": {
    "marketId": 3,
    "marketParam": -2.5,
    "winningOutcomesCount": 1,
    "outcomes": [
      // F1(-2.5)
      {
        "marketAndBetTypeId": 17,
        "marketAndBetTypeParam": -2.5
      },
      // F2(2.5)
      {
        "marketAndBetTypeId": 18,
        "marketAndBetTypeParam": 2.5
      }
    ]
  },
  // marketTitle[/marketParam]
  "EH/1.0": {
    "marketId": 6,
    "marketParam": 1.0,
    "winningOutcomesCount": 1,
    "outcomes": [
      // EH1(1)
      {
        "marketAndBetTypeId": 5,
        "marketAndBetTypeParam": 1.0
      },
      // EHX(1)
      {
        "marketAndBetTypeId": 6,
        "marketAndBetTypeParam": 1.0
      },
      // EH2(-1)
      {
        "marketAndBetTypeId": 7,
        "marketAndBetTypeParam": -1.0
      }
    ]
  },
  // marketTitle[/marketParam]
  "ML": {
    "marketId": 5,
    "winningOutcomesCount": 1,
    "outcomes": [
      // ML1
      {
        "marketAndBetTypeId": 1
      },
      // ML2
      {
        "marketAndBetTypeId": 2
      }
    ]
  }
}
```

| Name        | Description                            | [Type](https://mariadb.com/kb/en/data-types/) |
|-------------|----------------------------------------|-----------------------------------------------|
| root object | Map from market title to Market object | Map from VARCHAR to [Market](#Market)         |

## Types

## Market

| Name                 | Description                                                             | [Type](https://mariadb.com/kb/en/data-types/) | Optional |
|----------------------|-------------------------------------------------------------------------|-----------------------------------------------|----------|
| marketId             | ID of [Market](Get-Markets-(API-v4))                                    | SMALLINT                                      | No       |
| marketParam          | Parameter value for some outcome types (such as handicaps, totals, etc) | FLOAT                                         | Yes      |
| winningOutcomesCount | Number of winning outcomes in the market (2 for Double Chance market)   | TINYINT                                       | No       |
| outcomes             | List of MarketAndBetType objects                                        | [MarketAndBetType](#MarketAndBetType)[]       | No       |

### MarketAndBetType

| Name                  | Description                                                             | [Type](https://mariadb.com/kb/en/data-types/) | Optional |
|-----------------------|-------------------------------------------------------------------------|-----------------------------------------------|----------|
| marketAndBetTypeId    | ID of [MarketAndBetType](MarketAndBetType-dictionary-(API-v4))          | TINYINT                                       | No       |
| marketAndBetTypeParam | Parameter value for some outcome types (such as handicaps, totals, etc) | FLOAT                                         | Yes      |

