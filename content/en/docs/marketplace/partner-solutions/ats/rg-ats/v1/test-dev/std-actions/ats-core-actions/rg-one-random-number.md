---
title: "Random Number"
url: /appstore/partner-solutions/ats/rg-one-random-number/
---

## Description

Creates a random Integer using:
Math.floor(Math.random() * (max - min)) + min;

## Usage

Pass the lower/min and upper/max bound for the generated number, to limit the outcome.
You have to define the min(included) and max (excluded).

## Input Parameters

{{< expandable-table >}}

| Name | Datatype | Required | Description |
| --- | --- | --- | --- |
| Min | Integer | yes | The lower bound for the outcome |
| Max | Integer | yes | The upper bound for the outcome |

{{< /expandable-table >}}

## Return Value

{{< expandable-table >}}

| Name | Datatype | Description |
| --- | --- | --- |
| Random integer | Integer | The generated random number. |

{{< /expandable-table >}}
