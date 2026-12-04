---
title: "Configuring Add-on and Solution Modules for Publishing"
linktitle: "Configuring Add-on and Solution Modules"
url: /refguide/configure-add-on-and-solution-modules/
weight: 20
---

## Introduction

Add-on and solution modules are special types of modules that are developed to add functionality to an app. They have intellectual property (IP) protection enabled and have the *.mxmodule* extension. For more information on IP protection, see [Applying Intellectual Property Protection](/appstore/creating-content/sol-ip-protection/). 

The main difference between an add-on and a solution module is their purpose. An add-on module is developed to be a standalone functionality that other users can consume in the their apps (for example, an add-on can be a connector). 

Solution modules are always part of a solution, which is any Mendix app that is suitable to be sold to multiple different customers. Solution modules are dependent on each other and are inseparable. Solutions modules form the solution core of the solution. 

## Configuring Add-on and Solution Modules

You can mark a standard module (app module) as an add-on or solution module at any time, but it is recommended to do so right as you start developing. Mendix also recommends changing the module version for add-on and solution modules every time you make changes to them. 

Documents and elements in add-on and solution modules have an [import visibility](/refguide/import-visibility/). Only **Public** documents and elements are available to consumers. For example, you can allow consumers to use certain entities and attributes.

{{% alert color="warning" %}}
In Studio Pro 11.18 and above, new documents and elements are **Public** by default. In Studio Pro 11.17 and below, all content of add-on and solution modules was hidden from consumers by default. Set everything that consumers should not use to **Private** before you export the module.
{{% /alert %}}

### Changing the Import Visibility of a Document/Element {#export-level}

The **Import visibility** defines whether consumers are able to use a certain document or element in their app. For details on which documents and elements can be made available to consumers, see the [Supported Documents](#supported-documents) section below.

The **Import visibility** has two values:

* **Public** – consumers are able to use the document or element in their apps (for example, you can mark some entities and their attributes as public)
* **Private** – the document or element is hidden from consumers

To change the import visibility of a document or element, do the following:

1. In the **App Explorer**, double-click **Settings** for the module you would like to set as an add-on or solution module.
2. In the **Module settings** dialog box, select the type of the module and click **OK**.
3. Do one of the following:
    * Right-click the document in the **App Explorer**, or the element in the domain model, and select **Set to private** or **Set to public**.
    * Open the document or element, and set its **Import visibility** property.

        {{< figure src="/attachments/refguide/modeling/app-explorer/modules/configure-add-on-and-solution-modules/export-level-property.png" alt="Import visibility of an entity and its attributes in the entity properties" width="795px" class="no-border" >}}

Public documents and elements have an eye icon ({{% icon name="view" %}}), which means they are part of the API. Private documents and elements have the {{% icon name="view-off" %}} icon. The domain model gets an eye icon if any entity is public.

{{% alert color="info" %}}
In Studio Pro 11.17 and below, the property is called **Export level**, and its values are **Usable** and **Hidden**. When you open the module in Studio Pro 11.18, usable documents and elements become public, and hidden ones become private.
{{% /alert %}}

### Supported Documents {#supported-documents}

Not all documents and elements can be made available to consumers of add-on and solution modules.

Below is the list of documents and elements that consumers can use when they are **Public**:

* Domain model:
    * Entity and attributes (including external entities)
    * Association
* Microflow
* Rules
* Enumeration
* Constants (when a constant is hidden, a consumer is not able to configure its value in the app settings)
* Java Action
* Regular expressions
* Image collections
* Custom widgets

{{% alert color="info" %}}
Pages cannot be made available to consumers. Instead, make a navigation microflow that opens the page **Public**.
{{% /alert %}}

## Exporting Add-on Modules and Solutions {#export}

{{% alert color="info" %}}
Before exporting an add-on module or a solution to customers, note that only English (US) is shipped by default. This may be important if your app is in another language (meaning, not English (US)) and your customers decide to translate the consumed solution or add-on to other languages. To avoid confusion, open the[Language menu > **Language Operations** and select the **Delete** operation for English (US). For details on performing a certain operation, see [Language Operations](/refguide/language-operations/).
{{% /alert %}}

### Exporting Add-on Module Package

To export the add-on module, right-click it in the **App Explorer** and select **Export add-on module package**: 

{{< figure src="/attachments/refguide/modeling/app-explorer/modules/configure-add-on-and-solution-modules/export-add-on.png" class="no-border" >}}

It is possible to add files in an add-on module package. You can select them during export, and they will be imported. 

{{< figure src="/attachments/refguide/modeling/app-explorer/modules/configure-add-on-and-solution-modules/select-depencencies-add-on-export.png" class="no-border" >}}

{{% alert color="info" %}}
The selection made above is not saved when exporting the module again. You need to select the files for every subsequent export.
{{% /alert %}}

The add-on module gets an *.mxmodule* extension.

### Exporting Solution Package

A solution package is an app package that can be sold as an out-of-the-box solution and can be used by multiple customers. It has a solution core that consists of solution modules. It can also consists of app modules and add-on modules. For more information, see [How to Create Solutions](/appstore/creating-content/sol-solutions-guide/) in the *Marketplace Guide*.

To export the solution package, right-click the name of the app in the **App Explorer** and select **Export app package**, or open **File** > **Export App Package**. For more information, see [Export App Package](/refguide/export-app-package-dialog/).

The solution package gets an *.mxsolution* extension.

## Updating Add-on and Solution Modules

When you update an individual add-on or a solution module to another version, you can export this module and distribute the new module package to your consumers. 

{{% alert color="warning" %}}
If for some reason you switch the add-on and solution module to an app module (for example, to provide the source code to customers), their module data is lost once they upload a new version of this module to their app.
{{% /alert %}}

## Read More

* [Create Solutions](/appstore/creating-content/sol-solutions-guide/)
* [IP Protection](/appstore/creating-content/sol-ip-protection/)
* [How to Use Marketplace Content](/appstore/use-content/)
* [Import and Export Apps, Modules, Widgets, and Documents](/refguide/import-and-export/)
