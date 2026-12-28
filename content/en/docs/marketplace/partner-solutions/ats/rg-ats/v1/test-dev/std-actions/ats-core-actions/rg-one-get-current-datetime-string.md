---
title: "Get Current DateTime String"
url: /appstore/partner-solutions/ats/rg-one-get-current-datetime-string/
---

## Description

Returns the current date and time in supplied format (Java date format) (for example, `yyyy-MM-dd HH:mm:ss`).

## Usage

Pass the format for the datetime. For more information about formatting datetime in Java, see the [SimpleDateFormat](https://docs.oracle.com/javase/7/docs/api/java/text/SimpleDateFormat.html) Java reference.

## Input Parameters

{{< expandable-table >}}

| Name | Datatype | Required | Description |
| --- | --- | --- | --- |
| Datetime Format | String | yes | The Java datetime format definition to format the datetime (for example, `dd.MM.yyyy`). |

{{< /expandable-table >}}

## Return Value

{{< expandable-table >}}

| Name | Datatype | Description |
| --- | --- | --- |
| CurrentDateTime | String | A string representation of the current datetime formatted accordingly (for example, `27.07.2020`). |

{{< /expandable-table >}}
