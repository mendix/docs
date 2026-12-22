---
title: "Constants"
url: /refguide/constants/
weight: 70
#If moving or renaming this doc file, implement a temporary redirect and let the respective team know they should update the URL in the product. See Mapping to Products for more details.
---

## Introduction

Constants are used to define configuration values. These can differ per environment.

When running the application on a licensed Mendix Cloud environment, SAP BTP, or Mendix on Kubernetes, you can configure the constant values for each environment separately using the [Model Options](/developerportal/deploy/environments-details/#model-options) tab of the **Environment Details** page to set your constants.

For other cloud environments (for example, Siemens [Insights Hub](/appstore/industry/mindsphere/)), the constants can be accessed as **Environment Variables** in, for instance, Cloud Foundry. The constant is exposed with the name *module* + *.* + *constant* (for example, `mymodule.myconstant`).

When running the application locally or in a Free App environment, the values defined in Studio Pro are used.

{{% alert color="info" %}}
The value for a constant can also be overridden in a [configuration](/refguide/configuration/). This allows you to run locally using different values for one or more constants, without having to change the default value for the constant every time.
{{% /alert %}}

Constants can be used in the following:

* [Expressions](/refguide/expressions/) – by prefixing the full name of the constant with `@`
* [Consumed web services](/refguide/consumed-web-services/) – in this case, the constant is a URL that specifies where the web service is located; this can vary based on the environment in which the application is running, so that you can, for example use different web services for development and production

## Common Properties

### Name

The name of the constant. This name is used to refer to it.

### Import Visibility {#export-level}

**Import visibility** defines whether the constant is meant to be used outside its module. For more information, see [Import Visibility](/refguide/import-visibility/).

{{< expandable-table >}}

| Value              | Description                                             |
| ------------------ | ------------------------------------------------------- |
| Public *(default)* | Other modules can use the constant. In an add-on or solution module, consumers can see the constant and use it in their app. |
| Private            | The constant is internal to its module. It is hidden from consumers of an add-on or solution module. |

{{% alert color="info" %}}
In add-on and solution modules, this property is shown in the properties. In other modules, right-click the constant in the App Explorer and select **Set to private** or **Set to public**. In Studio Pro 11.17 and below, this property is called **Export level**, and its values are **Hidden** (the default) and **Usable**.
{{% /alert %}}

{{< /expandable-table >}}

### Documentation

This field is for documentation purposes only. End-users will never see it, and it does not influence the behavior of your application.

## Type Properties

### Type

The [data type](/refguide/data-types/) of the constant. This determines what kind of values a constant can hold. Supported data types are string, Boolean, date and time, decimal, and integer/long.

## Value Properties

### Default Value {#default-value}

This property is the default value of the constant. This value is used when running locally or in a Free App environment. When running locally, the value can be overridden in the currently selected [configuration](/refguide/configuration/).

### Exposed to Client

This property defines whether the constant is accessible from client-side expressions (expressions in [nanoflows](/refguide/nanoflows/) and [pages](/refguide/pages/)).

{{< expandable-table >}}

| Option | Description |
| --- | --- |
| Yes | The constant will be sent to the client and will be accessible from client-side expressions |
| No *(default)* | The constant will not be sent to the client and will be only accessible from [microflow](/refguide/microflows/) expressions |

{{< /expandable-table >}}

{{% alert color="warning" %}}
When a constant is exposed to the client, the Mendix Runtime sends its value to the client so that in addition to microflow expressions, it will also be accessible from nanoflows and page expressions. This means you should not use sensitive data or secrets such as passwords when a constant is exposed to the client.

For a web app, changes to a constant's values are reflected when the end-user refreshes the browser or restarts the app. For an offline-first PWA or native application, the app stores the constants' values for offline use. The app updates the constant's values in the following cases:

* When an end-user logs in or logs out in the app
* When you deploy a new version of the app that contains domain model changes used in the offline-first app
{{% /alert %}}
