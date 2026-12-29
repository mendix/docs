---
title: "Parse and Format Date Function Calls"
url: /refguide10/parse-and-format-date-function-calls/
weight: 160
description: "Describes the functions for parsing Date and time values from strings using a specified pattern or producing a string from a Date and time value in Mendix."
---

## Introduction 

This document describes functions that are used to parse Date and time values from strings using a specified pattern, or to produce a string from a Date and time value.

The following pattern letters can be used to parse and format Date and time values:

{{< expandable-table >}}

| Letter | Date or Time Component                           | Examples                  |
| ------ | ------------------------------------------------ | ------------------------- |
| `M`      | Month in year, digit                             | 1                         |
| `MM`     | Month in year, digit with leading zero           | 01                        |
| `MMM`    | Month in year, abbreviated (context sensitive)   | Nov                       |
| `MMMM`   | Month in year (context sensitive)                | November                  |
| `L`      | Month in year, digit (standalone), digit         | 1                         |
| `LL`     | Month in year, digit with leading zero           | 01                        |
| `LLL`    | Month in year, abbreviated (standalone)          | Nov                       |
| `LLLL`   | Month in year (standalone)                       | November                  |
| `yy`     | Calendar year, two digits                        | 01                        |
| `yyyy`   | Calendar year, four digits                       | 2022                      |
| `YYYY`   | ISO week-numbering year, four digits: <br/>`YYYY` shows the year based on the ISO week the date falls in, where week 1 is the first week containing at least four days of the new year. For example, 2024-12-31 is in ISO week 1 of 2025, so `YYYY` returns 2025, while `yyyy` returns 2024. | 2022 |
| `G`      | Era designator                                   | AD                        |
| `E`      | Day name in week, abbreviated                    | Tue                       |
| `EEEE`   | Day name in week                                 | Tuesday                   |
| `u`      | Day of week (1 = Monday, ..., 7 = Sunday)        | 5                         |
| `w`      | Week in year                                     | 11                        |
| `W`      | Week in month                                    | 2                         |
| `D`      | Day in year                                      | 133                       |
| `d`      | Day in month                                     | 7                         |
| `F`      | Day of week in month                             | 1                         |
| `a`      | Am/pm marker                                     | PM                        |
| `H`      | Hour in day (0-23)                               | 0                         |
| `k`      | Hour in day (1-24)                               | 24                        |
| `K`      | Hour in am/pm (0-11)                             | 0                         |
| `h`      | Hour in am/pm (1-12)                             | 12                        |
| `m`      | Minute in hour                                   | 24                        |
| `s`      | Second in minute                                 | 50                        |
| `S`      | Millisecond                                      | 201                       |

{{< /expandable-table >}}

The following pattern letters are only available for microflows:

{{< expandable-table >}}

| Letter | Date or Time Component                    | Examples                              |
| ------ | ----------------------------------------- | ------------------------------------- |
| `z`      | Time zone                                 | Pacific Standard Time; PST; GMT-08:00 |
| `Z`      | Time zone                                 | -0800                                 |
| `X`      | Time zone                                 | -08; -0800; -08:00                    |

{{< /expandable-table >}}

{{% alert color="info" %}}
For some parse and format functions, there are UTC variants. Do not use these UTC variants (for example, `parseDateTimeUTC`) in client-side expressions if you want to assign the output to (or compare the output with) an attribute of type **Date and time** where **Localize** is disabled. In the client, the localization functionality is built into the attribute type itself, and using UTC functions causes the time zone conversion to be handled twice.
{{% /alert %}}

### Issues with Pattern letters `M` and `L` in Nanoflows

{{% alert color="info" %}}
The issues have been resolved in Mendix 10.22, in patch versions of Mendix 10.18 starting from 10.18.7, Mendix 10.12 starting from 10.12.17, and Mendix 10.6 starting from 10.6.24.
{{% /alert %}}

In microflows, both pattern letters `M` and `L` are supported and work completely as expected.

However, in nanoflows, the pattern letter `M` usually should NOT be used, given that it is not properly supported in nanoflows. One exception is that you can use `MM` since it gives a numerical representation of a month name.

In nanoflows, the pattern letter `L` works properly except when it is used for some languages where the month name changes depending on the context (languages with the genitive case). For those languages, Mendix recommends that the character limit is `LL`, given that with more characters (for instance, `LLL` or `LLLL`), the pattern letter `L` might not work properly. For example, `LLL` does work for Russian but not for Catalan. `LLLL` is not recommended for any of those languages. 

Here is a full collection of such languages that are available in Studio Pro: Armenian, Belarusian, Catalan, Croatian, Czech, Finnish, Greek, Lithuanian, Polish, Russian, Slovak, and Ukrainian.

In Mendix 10.22 and above, in patch versions of Mendix 10.18 starting from 10.18.7, Mendix 10.12 starting from 10.12.17, and Mendix 10.6 starting from 10.6.24, both pattern letters `M` and `L` are also properly supported in nanoflows. Here are some examples of using `LLLL`, `MMMM`, `LLL`, and `MMM` in languages that support the genitive case:

* Ukrainian:
    * `LLLL` returns `квітень`
    * `MMMM` returns `квітня`
    * `LLL` returns `квіт.`
    * `MMM` returns `квіт.`
* Polish:
    * `LLLL` returns `kwiecień`
    * `MMMM` returns `kwietnia`
    * `LLL` returns `kwi`
    * `MMM` returns `kwi`

## `parseDateTime[UTC]` {#parseDateTime}

Takes a string and parses it. If it fails and a default value is specified, it returns the default value. Otherwise, an error occurs. The function `parseDateTime` uses the user's time zone and `parseDateTimeUTC` uses the UTC calendar.

{{% alert color="info" %}}
When using `yy` date format in microflows, the century guessing by proximity follows the rule of **80/20**. Specifically, it adjusts dates to be within 80 years before and 20 years after the time the date format instance is created:

* `25` {{< icon name="arrow-narrow-right" >}} `2025`
* `68` {{< icon name="arrow-narrow-right" >}} `1968`
  
When using it in nanoflows, it follows the rule of **50/50**:

* `25` {{< icon name="arrow-narrow-right" >}} `2025`
* `88` {{< icon name="arrow-narrow-right" >}} `1988`
  
{{% /alert %}}

### Input Parameters

The input parameters are described in the table below:

{{< expandable-table >}}

| Value                        | Type                                                         |
| ---------------------------- | ------------------------------------------------------------ |
| Date                         | A string which contains the textual representation of a date—for example `dd/MM/yyyy` or `MM/dd/yyyy` |
| Format                       | String                                                       |
| Default value (**optional**) | Date and time                                                |

{{< /expandable-table >}}

### Output

The output is described in the table below:

{{< expandable-table >}}

| Value                                                        | Type          |
| ------------------------------------------------------------ | ------------- |
| The parsed date or the default value if a date could not be parsed. | Date and time |

{{< /expandable-table >}}

{{% alert color="info" %}}
If the `Date` string is date-like, but not a valid date, the function will be able to parse it and will return a valid `Date and time` value.

For example `parseDateTime('35-11-2015', 'dd-MM-yyyy', dateTime(2015))` will return `05 December 2015 12:00 AM`.
{{% /alert %}}

### Example

The examples below illustrate which value the expression returns:

* If you use the following input:

    ```java
    parseDateTime('2022-04-30T22:00:00.000', 'yyyy-MM-dd''T''HH:mm:ss.SSS')
    ```

    the output is:

    ```java
    Apr 30 2022 22:00:00
    ```

    The time will be 00:00, if it is not specified.
    
* If you use the following input:

    ```java
    parseDateTime('noDateTime', 'dd-MM-yyyy', dateTime(2007))
    ```

    the output is:

    ```java
    Mon Jan 01 00:00:00 CET 2007
    ```

## `formatDateTime[UTC]` {#formatDateTime}

Converts the Date and time value to a string, formatted according to the format parameter. Without the format parameter, a standard format is used, which depends on the [Java version](/refguide10/java-version-migration/#date-locale-dutch) and user locale. The function `formatDateTime` uses the users calendar and `formatDateTimeUTC` uses the UTC calendar.

### Input Parameters

The input parameters are described in the table below:

{{< expandable-table >}}

| Value                 | Type          |
| --------------------- | ------------- |
| Date                  | Date and time |
| Format (**optional**) | String        |

{{< /expandable-table >}}

### Output

The output is described in the table below:

{{< expandable-table >}}

| Value                                       | Type   |
| ------------------------------------------- | ------ |
| A formatted representation of the Date and time value. | String |

{{< /expandable-table >}}

### Example

If you use the following input:

```java
formatDateTime($object/Date1,'EEE, d MMM yyyy HH:mm:ss Z')
```

the output is:

```java
'Sun, 8 Jun 2008 10:12:01 +0200'
```

To get a format like `'2008-06-08T10:12:01'`, you can escape the T with `''`:

```java
formatDateTime($object/Date1,'yyyy-MM-dd''T''HH:mm:ss')
```

## `formatTime[UTC]` {#formatTime}

Converts the time part of Date and time value to a string in a standard format, which depends on the Java version and user locale. `formatTime` uses the users calendar and `formatTimeUTC` uses the UTC calendar.

### Input Parameters

The input parameters are described in the table below:

{{< expandable-table >}}

| Value | Type          |
| ----- | ------------- |
| Date  | Date and time |

{{< /expandable-table >}}

### Output

The output is described in the table below:

{{< expandable-table >}}

| Value                                                        | Type   |
| ------------------------------------------------------------ | ------ |
| A formatted representation of the time part of the Date and time value. | String |

{{< /expandable-table >}}

### Example

If you use the following input:

```java
formatTime(dateTime(1974, 7, 2, 9, 50, 10))
```

the output is:

```java
'9:50 AM'
```

## `formatDate[UTC]` {#formatDate}

Converts the date part of Date and time value to a string in a standard format, which depends on the [Java version](/refguide10/java-version-migration/#date-locale-dutch) and user locale. `formatDate` uses the users calendar and `formatDateUTC` uses the UTC calendar.

### Input Parameters

The input parameters are described in the table below:

{{< expandable-table >}}

| Value | Type          |
| ----- | ------------- |
| Date  | Date and time |

{{< /expandable-table >}}

### Output

The output is described in the table below:

{{< expandable-table >}}

| Value                                                        | Type   |
| ------------------------------------------------------------ | ------ |
| A formatted representation of the date part of the Date and time value. | String |

{{< /expandable-table >}}

### Example

If you use the following input:

```java
formatDate(dateTime(1974, 7, 2, 9, 50, 10))
```

the output is:

```java
'7/2/74'
```

## `dateTimeToEpoch` {#dateTimeToEpoch}

Returns the number of milliseconds since January 1, 1970, 00:00:00 GMT to the date.

### Input Parameters

The input parameters are described in the table below:

{{< expandable-table >}}

| Value | Type          |
| ----- | ------------- |
| Date  | Date and time |

{{< /expandable-table >}}

### Output

The output is described in the table below:

{{< expandable-table >}}

| Value                                                        | Type   |
| ------------------------------------------------------------ | ------ |
| The number of milliseconds since January 1, 1970, 00:00:00 GMT to the date. | Integer/Long |

{{< /expandable-table >}}

### Example

If you use the following input:

```java
dateTimeToEpoch(dateTime(1974, 7, 2, 9, 50, 10))
```

The output is:

```java
141990610000
```

## `epochToDateTime` {#epochToDateTime}

Creates a Date and time that represents the specified number of milliseconds since January 1, 1970, 00:00:00 GMT.

### Input Parameters

The input parameters are described in the table below:

{{< expandable-table >}}

| Value | Type          |
| ----- | ------------- |
| Epoch | Integer/Long |

{{< /expandable-table >}}

### Output

The output is described in the table below:

{{< expandable-table >}}

| Value                                                        | Type   |
| ------------------------------------------------------------ | ------ |
| A Date and time that represents the specified number of milliseconds since January 1, 1970, 00:00:00 GMT. | Date and time |

{{< /expandable-table >}}

### Example

If you use the following input:

```java
epochToDateTime(141990610000)
```

The output is:

```java
dateTime(1974, 7, 2, 9, 50, 10)
```
