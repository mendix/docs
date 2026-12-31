---
title: "Metrics Settings"
url: /refguide/custom-settings/metrics-settings/
description: "Describes the custom settings for configuring Mendix Runtime metrics through Micrometer."
weight: 80
---

## Introduction

These are the metrics settings that you can set.

## Metrics Settings {#metrics-settings}

The settings below configure metrics through [micrometer](https://micrometer.io/docs). See [Metrics](/refguide/metrics/) for more information and the specification of the settings format.

{{< expandable-table >}}

| Name | Description | Default Value |
| --- | --- | --- |
| <a id="commendixmetricsType" href="#commendixmetricsType">com.mendix.metrics.Type</a> | Enable access to Micrometer metrics through Java APIs | micrometer |
| <a id="MetricsRegistries" href="#MetricsRegistries">Metrics.Registries</a> | Registries to send metrics to | |
| <a id="MetricsApplicationTags" href="#MetricsApplicationTags">Metrics.ApplicationTags</a> | Common tags used for every meter | |

{{< /expandable-table >}}
