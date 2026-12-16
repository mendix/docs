---
title: "Pie Chart"
url: /appstore/widgets/charts-pie-chart/
weight: 160
description: "Describes the properties of the Pie Chart widget in the Charts module."
---

## Introduction

A pie chart shows the values of one data source as slices of a circle. With a hole in the middle, it becomes a doughnut chart.

For the **Dimensions** and **Advanced** settings, which all charts share, see [Common Chart Properties](/appstore/widgets/charts/#common-properties). This page describes the properties that are specific to the pie chart.

The pie chart does not use a series list. It uses one data source, and each object in it becomes one slice.

## Data Source Section

### Series

This required property is the data source for the slices of the pie chart.

### Series Name

This required property is a text template that returns a unique name for each slice:

{{< figure src="/attachments/appstore/platform-supported-content/widgets/charts/pie-chart-series-name-example.png" alt="Data source section of a pie chart with a microflow data source and the Series name text template {1}" width="450px" class="no-border" >}}

### Value Attribute

This required property is the attribute used to get the value for each slice.

### Sort Attribute and Sort Order

The attribute used to sort the slices, and the sort order: **Ascending** or **Descending**.

### Slice Color

An expression that returns the color of each slice. You can use attributes of the object in the expression.

### Selection Type

Set to **Single** to let users select a slice. Other widgets can then listen to the selection.

### Refresh Time (in Seconds)

This property reloads the pie chart data automatically. For more information, see [Refresh Time (in Seconds)](/appstore/widgets/charts/#refresh-time).

## General Section

### Hole Radius

A percentage between 0 and 100 that sets the radius of the hole in the middle of the chart, relative to the chart itself. Set to **0** for a pie chart, or to a higher value for a doughnut chart. The default value is **0**.

The pie chart also has the **Enable advanced options**, **Show playground slot**, and **Show legend** properties described in [General Section](/appstore/widgets/charts/#general), and a **Tooltip hover text** property for the message shown when the user hovers over a slice.

## Events Section

* **On click action** – The action that runs when the user clicks a slice.

## Advanced Section

In addition to the common [Advanced](/appstore/widgets/charts/#advanced) properties, the **Advanced** tab of the pie chart has a **Custom series options** property. It holds a JSON object with advanced configuration for the pie chart series. For more information, see [Custom Series Settings](/appstore/widgets/charts/#custom-series-settings). This property is visible only when [Enable advanced options](/appstore/widgets/charts/#enable-advanced-options) is set to **Yes**.

## Read More

* [Charts](/appstore/widgets/charts/)
* [Fine-Tune a Chart with Chart Playground](/appstore/widgets/chart-advanced-tuning/)
