---
title: "OpenTelemetry Settings"
url: /refguide/custom-settings/opentelemetry-settings/
description: "Describes the custom setting for configuring observability through OpenTelemetry in Mendix Runtime."
weight: 90
---

## Introduction

These are the OpenTelemetry settings that you can set.

## OpenTelemetry Settings {#tracing-settings}

The setting below configures observability (metrics, tracing, logs) through [OpenTelemetry](https://opentelemetry.io/docs). See [OpenTelemetry](/refguide/opentelemetry-in-runtime/) for information on setting up OpenTelemetry.

{{< expandable-table >}}

| Name | Description | Default Value |
| --- | --- | --- |
| <a id="OpenTelemetryMinimalMode" href="#OpenTelemetryMinimalMode">OpenTelemetry.MinimalMode</a> | Enable OpenTelemetry minimal tracing mode. <br />When true, only generates incoming or outgoing spans. <br />*Introduced in Mendix version 11.15.0* | false |

{{< /expandable-table >}}
