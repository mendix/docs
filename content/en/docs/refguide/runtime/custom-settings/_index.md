---
title: "Runtime Customization"
url: /refguide/custom-settings/
description: "Describes custom settings for server, log file, database, Amazon S3 storage service, IBM Cloud Object Storage, Microsoft Azure, IBM Bluemix object storage, web client, and proxy server in Mendix."
no_list: false
description_list: true
#If moving or renaming this doc file, implement a temporary redirect and let the respective team know they should update the URL in the product. See Mapping to Products for more details.
---

## Introduction

You can use custom server settings to configure Mendix Runtime beyond the standard possibilities offered by Studio Pro.

{{% alert color="warning" %}}
Only use this functionality if you know exactly what you are doing. Incorrect values can prevent Mendix Runtime from starting.
{{% /alert %}}

{{% alert color="warning" %}}
In a multi-node setup, use the same values for all settings (except `com.mendix.core.isClusterSlave`). If you do not, Mendix Runtime may behave incorrectly.
{{% /alert %}}

Each custom setting consists of a name and a value. For example, to set the hash algorithm to BCRYPT you add a custom setting with name `HashAlgorithm` and value `BCRYPT`. For a more detailed list of settings and example values, consult [full-documented-m2ee.yaml](https://github.com/mendix/m2ee-tools/blob/master/examples/full-documented-m2ee.yaml).

If you are running your app on Mendix Cloud or SAP Business Technology Platform, you can access these settings by opening your app in [Projects](https://projects.home.mendix.com/) and choosing **Environments** > **Environment Details** > **Runtime** > **Custom Runtime Settings**. For more information see:

* the [Runtime Tab](/developerportal/deploy/environments-details/#runtime-tab) section of *Environment Details* for information about Mendix Cloud
* the [Runtime tab](/developerportal/deploy/sap-cloud-platform/environments/#runtime-tab) section of *Environment Details on SAP BTP* for information about the SAP BTP

When you are running your app locally, you can set these values in a [Configuration](/refguide/configurations-tab/#custom).

There is more information on how this is done in the Cloud Foundry buildpack in [Custom Runtime Settings](https://github.com/mendix/cf-mendix-buildpack#custom-runtime-settings) in the GitHub repo.

For Docker-based deployments, runtime configurations are set using environment variables as explained in the [GitHub repo](https://github.com/mendix/docker-mendix-buildpack?tab=readme-ov-file#configuring-custom-runtime-settings)

For Windows-based deployments, runtime configurations are set from the Mendix Service Console under **Configuration** > **Advanced Settings** > **Custom Mendix settings**.

### Duration/Interval Settings {#duration-interval-settings}

Durations and intervals can be specified in the following formats:

* **ISO 8601 Periods**, such as `P7D`, `PT1H30M`, or `PT1S` (See https://en.wikipedia.org/wiki/ISO_8601#Durations for more information)
* **HOCON durations**, such as `7 days`, `90m`, or `1 second` (See https://github.com/lightbend/config/blob/main/HOCON.md#duration-format for more information)

## Documents in This Category
