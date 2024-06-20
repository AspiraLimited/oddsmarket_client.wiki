MarketAndBetType parameter is a float number required for some parametrized markets.
Examples of such markets are Totals, Spread, Correct Score, Exact Goals, and so on.

This document covers logic of MarketAndBetType parameter usage on specific markets.

## Spread markets

```java
public static String formatSpreadParam(short betTypeId, float marketAndBetTypeParamValue) {
    if (marketAndBetTypeParamValue > 0 && (
            betTypeId == BetType._F1.id
                    || betTypeId == BetType._F2.id
                    || betTypeId == BetType._SET_F1.id
                    || betTypeId == BetType._SET_F2.id
    )) {
        return "+" + marketAndBetTypeParamValue;
    } else {
        return "" + marketAndBetTypeParamValue;
    }
}
```

## Exact Goals markets


Before Aug 1-st 2024: data consumers may expect only positive parameter values for Exact Goals markets.

After Aug 1-st 2024: data consumers must support positive and negative parameter values for Exact Goals markets.

After Sep 1-st 2024: only negative parameter values for Exact Goals markets will be used in realtime
data. Archive data may use positive and negative parameter values, depends on the date when data was recorded.

Examples of Exact Goals market value encoding are provided in the table below:

| Exact Goals display value | Positive value encoding method (before 01 Aug 2024) | Negative value encoding method (after 01 Aug 2024) |
|---------------------------|-----------------------------------------------------|----------------------------------------------------|
| 0                         | 0                                                   | 0                                                  |
| 1                         | 1                                                   | -1.001                                             |
| 1-2                       | 1.2                                                 | -1.002                                             |
| 1+                        | 1.1                                                 | -1.999                                             |
| 8-10                      | 8010                                                | -8.01                                              |
| 0-10                      | -                                                   | -0.01                                              |


The code for formatting Exact Goals display values is as follows:

```java
public static String formatExactGoalsValue(float marketAndBetTypeParamValue) {
    if (marketAndBetTypeParamValue < 0) {
        return formatNegativeExactGoalsValue(marketAndBetTypeParamValue);
    } else if (marketAndBetTypeParamValue == 0) {
        return "0";
    } else if (marketAndBetTypeParamValue > 1000) {
        int num1 = (int) marketAndBetTypeParamValue / 1000;
        int num2 = (int) marketAndBetTypeParamValue % 1000;
        return num1 + "-" + num2;
    } else {
        String[] numbers = (marketAndBetTypeParamValue + "").split("\\.");
        String num1 = numbers[0];
        String num2 = numbers[1];
        if (num1.equals(num2)) {
            num2 = "";
        }
        String result = num1 + "-" + num2;
        return result.replaceAll("-0", "")
                .replaceAll("-$", "+");
    }
}

public static String formatNegativeExactGoalsValue(float marketAndBetTypeParamValue) {
    if (marketAndBetTypeParamValue < -999.999f) {
        throw new IllegalArgumentException("marketAndBetTypeParamValue is out of allowed negative range: " + marketAndBetTypeParamValue);
    }
    float marketAndBetTypeParamValuePositive = -marketAndBetTypeParamValue;
    int param1 = (int) marketAndBetTypeParamValuePositive;
    int param2 = Math.round((marketAndBetTypeParamValuePositive - param1) * 1000f);
    if (param2 > 999) {
        throw new IllegalArgumentException("marketAndBetTypeParamValue decimal part is out of allowed 999 range: " + marketAndBetTypeParamValue);
    }
    if (param1 > param2) {
        throw new IllegalArgumentException("marketAndBetTypeParamValue first argument if greater than second argument: " + marketAndBetTypeParamValue);
    }
    if (param1 == param2) {
        return param1 + "";
    } else if (param2 == 999) {
        return param1 + "+";
    } else {
        return param1 + "-" + param2;
    }
}
```

## Correct score markets

Score values within 0–9 range are supported. Decoding logic is as follows:

```java
            int scoreLeft = (int) marketAndBetTypeParamValue;
int scoreRight = ((int) (10f * marketAndBetTypeParamValue + 0.5f)) % 10;
            return scoreLeft +":"+scoreRight;
```

## Other markets

For other markets, the parameter value is used as is, without an additional conversion.