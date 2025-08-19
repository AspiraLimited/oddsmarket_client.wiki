The `MarketAndBetType` parameter is a float required for some parametrized markets. Examples of such markets include Totals, Spread, Correct Score, and Exact Goals.

This document covers the logic of MarketAndBetType parameter usage on specific markets. **Important:** Consumers need to handle different encoding methods for Exact Goals (negative encoding from Aug 1, 2024 onward) and Correct Score (negative encoding from Feb 1, 2025 onward) based on the timeline specified in each section.

## Spread markets

The following code demonstrates how to format the Spread parameter:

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


### Before August 1, 2024

Data consumers may expect only positive parameter values for Exact Goals markets.

### After August 1, 2024

Data consumers must support both positive and negative parameter values for Exact Goals markets.
The negative value encoding method employs both integer and fractional parts to generate two 
integer parameters, N1 and N2, ranging from 0 to 999, which can be used to evaluate Exact Goals outcomes using condition `N1 <= goals <= N2`.

### After September 1, 2024

Only negative parameter values for Exact Goals markets will be used in realtime
data. Archive data may use both positive and negative parameter values, depending on the recording date.

### Examples of Exact Goals value encoding

| Exact Goals display value | Positive value encoding method (before 01 Aug 2024) | Negative value encoding method (after 01 Aug 2024) |
|---------------------------|-----------------------------------------------------|----------------------------------------------------|
| 0                         | 0                                                   | 0                                                  |
| 1                         | 1                                                   | -1.001                                             |
| 1-2                       | 1.2                                                 | -1.002                                             |
| 1+                        | 1.1                                                 | -1.999                                             |
| 8-10                      | 8010                                                | -8.01                                              |
| 0-10                      | `not available`                                       | -0.01                                              |


### Code for formatting Exact Goals display value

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

## Correct Score markets

### Before February 1, 2025

Data consumers may expect non-negative parameter values for Correct Score markets.

Score values within 0...9 range are supported. The decoding logic is as follows:

```java
int home = (int) marketAndBetTypeParamValue;
int away = ((int) (10f * marketAndBetTypeParamValue + 0.5f)) % 10;
return home + ":" + away;
```

### After February 1, 2025

Data consumers must support both positive and negative parameter values for Correct Score markets.
The negative value encoding method can encode two integer parameters N1 and N2 ranging from 0 to 999, using formula `-(N1 * 1000 + N2)`.


### After March 1, 2025

Only non-positive parameter values for Correct Score markets will be used in realtime
data. Archive data may use both positive and negative parameter values, depending on the recording date.

### Examples of Correct Score value encoding

| Correct Score display value | Positive value encoding method (before 01 Feb 2025) | Negative value encoding method (after 01 Feb 2025) |
|---------------------------|-----------------------------------------------------|----------------------------------------------------|
| 0:0                       | 0                                                   | 0                                                  |
| 1:0                       | 1                                                   | -1000.0                                            |
| 1:9                       | 1.9                                                 | -1009.0                                            |
| 0:1                       | 0.1                                                 | -1.0                                               |
| 25:20                     | `not available`                                     | -25020.0                                           |


### Code for formatting Correct Score display value

```java
public static String decodeCorrectScoreParam(float marketAndBetTypeParamValue) {
    if (marketAndBetTypeParamValue < 0) {
        // score up to 999:999 supported
        int marketAndBetTypeParamValuePositiveInt = -(int) marketAndBetTypeParamValue;
        int home = marketAndBetTypeParamValuePositiveInt / 1000;
        int away = marketAndBetTypeParamValuePositiveInt % 1000;
        return  home + ":" + away;
    } else if (marketAndBetTypeParamValue == 0) {
        return "0:0";
    } else {
        // only score up to 9:9 supported
        // encoding into positive values is deprecated since 2025-02-01
        int home = (int) marketAndBetTypeParamValue;
        int away = ((int) (10f * marketAndBetTypeParamValue + 0.5f)) % 10;
        return home + ":" + away;
    }
}
```


## Other markets

For other markets, the parameter value is used as is, without an additional conversion.
