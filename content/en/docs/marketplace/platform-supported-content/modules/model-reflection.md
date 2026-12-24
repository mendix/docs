---
title: "Mx Model Reflection"
url: /appstore/modules/model-reflection/
description: "Describes the configuration and usage of the Mx Model Reflection module, which is available in the Mendix Marketplace."
#If moving or renaming this doc file, implement a temporary redirect and let the respective team know they should update the URL in the product. See Mapping to Products for more details.
---

## Introduction

The [Mx Model Reflection](https://marketplace.mendix.com/link/component/69/) module allows you to access information about the domain model and about microflows of your app from your app. For example, you can loop through all the attribute names of an entity type in a microflow.

{{% alert color="warning" %}}
If your application depends on assets located in the `_USE_ME/_DEPRECATED` directory (e.g., select pages), do not upgrade Mx Model Reflection to version 9.1.0 or later. From version 9.1.0, this directory has been removed. Before upgrading you will need to update your application to remove any use on these assets. If the usage originates from a marketplace module, contact the author and request that they remove the deprecated dependencies.
{{% /alert %}}

{{% alert color="info" %}}
To use the React client with versions of Mx Model Reflection before version 9.1.0, remove the folder `_USE_ME/_DEPRECATED`, bearing in mind the warning above. The assets in this folder are there only for backwards compatibility, and are not necessary to make full use of MxModel Reflection.
{{% /alert %}}

### Dependencies

The Mx Model Reflection module has the following dependencies:

* [Atlas Core](https://marketplace.mendix.com/link/component/117187)
* [Combo Box](https://marketplace.mendix.com/link/component/219304)
* [Data Widgets](https://marketplace.mendix.com/link/component/116540)

{{% alert color="info" %}}
Before importing the Mx Model Reflection module, import the latest versions of the [Data Widgets](https://marketplace.mendix.com/link/component/116540) and
[Combo Box](https://marketplace.mendix.com/link/component/219304) modules.
{{% /alert %}}

### React Readiness

Versions 8.0.3 and above of the module are compatible with the [Mendix React Client](/refguide/mendix-client/react/). For backwards compatibility, the select pages are still available inside the **\_USE_ME** > **\_DEPRECATED** > **ModelInformationSelectPages** folder. Those select pages are not used by the module anymore. When the React client is enabled, these pages should be removed.

### Typical Use Cases

The typical usage scenario is selecting and showing entities from your domain model to use for another configuration. 

## Configuration {#configuration}

After importing the module, add **\_USE_ME** > **MxObjects** to one of your pages (you can directly use **\_USE_ME** > **MxObjects_Overview** which contains **MxObjects**, and add the page to the navigation of your app). Run your application for the synchronization. You are able to enable synchronization for each module. For both security and performance purposes, you do not want your entire domain model structure available in your app.

{{% alert color="info" %}}
If you have a large app, the synchronization will take much longer.
{{% /alert %}}

If you want the synchronization to get triggered automatically after your app starts up, use the microflow **ASu_CheckMetamodel** from the **Private** > **Event flows** folder as your after startup microflow, or make sure this microflow gets triggered from your own after startup microflow.

### Token Configuration

A token is a named placeholder for the value of one attribute. When a module processes text that contains a token, it replaces the token with the attribute value of a specific object. For example, the [Email Connector](/appstore/modules/email-connector/) uses tokens in email templates to insert data from an object into an email.

Tokens use the model information that Mx Model Reflection synchronizes from your app. Synchronize the modules that contain the entities you want to use before you configure a token.

To configure tokens, you need to create access to the **\_USE_ME** > **Tokens** > **Pages** > **TokenOverview** page. For example, add the page to the navigation of your app. From this page, you create and edit tokens in the **Token details** dialog box.

{{< figure src="/attachments/appstore/platform-supported-content/modules/model-reflection/token-details.png" alt="Token details dialog box with the token {%OrderDate%}, type Attribute, object type MyFirstModule.Order, attribute OrderDate, and display pattern dd, MMMM yyyy" max-width="60%" >}}

The **Token details** dialog box contains the following settings:

* **Token** – Three fields that together form the placeholder as it appears in text: the prefix, the token name, and the suffix. For example, the prefix `{%`, the token name `OrderDate`, and the suffix `%}` form the placeholder `{%OrderDate%}`. All three are required. Choose a prefix and suffix that do not appear in your normal text.
* **Description** – A note that explains what the token returns, for example "The date of the order". If you leave it empty, the module uses the token name.
* **Type** – This is either **Attribute** or **Reference**:
    * An attribute token returns an attribute of the start entity.
    * A reference token returns an attribute of a related entity. It reaches the related entity through one association from the start entity.
* **Objecttype** – The entity the token starts from. In an attribute token, this is `MyFirstModule.Order`. In a reference token, this is `MyFirstModule.OrderLine`.
* **Reference** – Only for a reference token. The association to follow from the start entity, for example `MyFirstModule.OrderLine_Order`.
* **Objecttype** (second) – Only for a reference token. The entity at the other end of the association, for example `MyFirstModule.Order`.
* **Attribute** – The attribute that supplies the value. For an attribute token, it is an attribute of the start entity. For a reference token, it is an attribute of the second **Objecttype**. In both examples, it is `OrderDate` of `MyFirstModule.Order`.
* **Display Pattern** – An optional pattern that controls how the value is formatted. For details, see [Display Patterns](#display-patterns). To check a pattern, select **Test** next to the help text below the field. **Test** is plain text, not a button.
* **Required?** – A check box that is bound to the `IsOptional` attribute of the token.

{{% todo %}}
Confirm with the Runtime team what the **Required?** check box does. The page labels it "Required?", but it is bound to the `IsOptional` attribute, so the meaning may be reversed. Maia could not confirm from the model how the module uses the value (Maia session, 24 December 2026).
{{% /todo %}}

The module stores the selections as a path, for example `MyFirstModule.Order/OrderDate` for an attribute token. For a reference token, the path also contains the association and the second entity, in this order: start entity, association, second entity, attribute. For example, starting from `OrderLine`, the path is `MyFirstModule.OrderLine/MyFirstModule.OrderLine_Order/MyFirstModule.Order/OrderDate`.

When you save a token, the module sets its status to valid or invalid. A token is invalid if the token type is empty or if a selection it needs is missing. An attribute token needs a start entity and an attribute. A reference token needs a start entity, an association, a related entity, and an attribute of the related entity.

### Display Patterns {#display-patterns}

The display pattern in the token is optional. If you do not specify a value, the module will use a default behavior. 

For attributes of the decimal type, the display pattern `DecimalFormat` is used (for more information, see [Class DecimalFormat](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/text/DecimalFormat.html)).

For dates, the `SimpleDateFormat` is used (for more information, see [Class SimpleDateFormat](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/text/SimpleDateFormat.html)).

For all other attributes, the functions from *java.util.Formatter* are used (for details on the patterns, see [Class Formatter](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Formatter.html)).

All the patterns use the locale from the context. Based on the user's language, the pattern will change its behavior if necessary.

### Display Pattern Example (Using En_US Language)

* Long attribute with a thousand separator:
    * Pattern:  `%,8d%n`
    * Value: `12345678`
    * Result: `12,345,678` with a newline character at the end of the string
* Date attribute:
    * Pattern: `MM/dd/yyyy`
    * Value: `2nd of July 2016`
    * Result: `07/02/2016`
* Decimal attribute with a thousand separator and one decimal place:
    * Pattern: `#,##0.0`
    * Value: `12345.678`
    * Result: `12,345.7`

## Troubleshooting

### Error Message: Set On Click Action to "Do Nothing"

You get the following error:

* "On click action must be set to "Do nothing" when "Selection" is enabled"

#### Cause

You have an older version of the Data Widgets module.

#### Solution

Update the "Data Widgets" module to latest version then re-import Mx Model Reflection.

## Read More

* [How to Export to Excel](/howto/integration/using-the-excel-exporter/)
* [How to Import Excel Documents](/howto/integration/importing-excel-documents/)
