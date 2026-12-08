---
title: "Import Visibility"
url: /refguide/import-visibility/
weight: 15
description: "Describes how to mark documents and domain model elements as private or public, and how private items are shown."
---

## Introduction

{{% alert color="info" %}}
Import visibility is available in Studio Pro 11.18 and above.
{{% /alert %}}

**Import visibility** defines whether a document or domain model element is meant to be used outside its own module. It has two values:

* **Public** *(default)* – the document or element is part of the module's interface, and other modules can use it.
* **Private** – the document or element is an internal part of the module.

You can set the import visibility for all documents, and for these domain model elements:

* [Entities](/refguide/entities/#export-level)
* [Attributes](/refguide/attributes/#export-level)
* [Associations](/refguide/association-properties/#export-level)
* [Annotations](/refguide/annotations/#import-visibility)

{{% alert color="info" %}}
For more information on add-on and solution modules, see [Configuring Add-on and Solution Modules for Publishing](/refguide/configure-add-on-and-solution-modules/#export-level).
{{% /alert %}}

## Marking Documents and Elements as Private or Public {#set-import-visibility}

To change the import visibility of a document, right-click it in the App Explorer and select **Set to private** or **Set to public**. You can select several documents at once.

{{< figure src="/attachments/refguide/modeling/app-explorer/modules/import-visibility/set-document-private.png" alt="Set to private in the context menu of a microflow in the App Explorer" width="450px" class="no-border" >}}

To change the import visibility of a domain model element, do one of the following:

* Right-click the entity, attribute, or association in the domain model and select **Set to private** or **Set to public**.
* Set the **Import visibility** property in the element's properties.

{{< figure src="/attachments/refguide/modeling/app-explorer/modules/import-visibility/set-element-private.png" alt="Set to private in the context menu of an association in the domain model" width="600px" class="no-border" >}}

{{% alert color="info" %}}
The import visibility cannot be changed for documents and elements of imported modules.
{{% /alert %}}

{{% alert color="info" %}}
The attributes of a private entity are always private, so their import visibility cannot be set separately.
{{% /alert %}}

## Showing and Hiding Private Documents {#show-private-documents}

Private documents are marked with the {{% icon name="view-off" %}} icon in the App Explorer.

By default, private documents are shown for the modules of your app and hidden for imported modules.

You can choose per module whether private documents are shown. Right-click the module in the App Explorer and select **Show private documents** or **Hide private documents**. This option is available when the module contains private documents. Your choice is stored per module in your local settings for the app, so it does not change the app for other team members.

{{< figure src="/attachments/refguide/modeling/app-explorer/modules/import-visibility/hide-private-documents.png" alt="Hide private documents in the context menu of a module that contains a private microflow" width="600px" class="no-border" >}}

The same choice also applies when you select a document, for example in a document selector or in the **Go To** dialog box. Hidden private documents are not offered.

## Showing and Hiding Private Elements in the Domain Model {#show-private-elements}

In the domain model editor, you can show or hide private elements with the **Private elements** option in the **View** menu of the toolbar. Private elements are marked with the {{% icon name="view-off" %}} icon.

{{< figure src="/attachments/refguide/modeling/app-explorer/modules/import-visibility/private-elements-view-option.png" alt="Private elements option in the View menu of the domain model editor" width="390px" class="no-border" >}}

When you open the domain model, this option follows the choice for private documents of the module. When you hide a private entity, its associations are hidden too. When you go to a private element, for example from **Find** results, private elements are shown automatically.

## Using Private Elements in Other Modules {#use-private-elements}

Private entities, attributes, and associations of a module cannot be used from another module. They are not offered in entity and attribute selectors, or in auto-complete in expressions, XPath constraints, and OQL queries.

Private elements can only be used in these cases:

* In the same module
* In [solution modules](/refguide/module-settings/#solution-module) of the same solution, which can use each other's private elements

## Upgrading Apps to Studio Pro 11.18 {#upgrading}

Before Studio Pro 11.18, the export level of documents and elements was only used in add-on and solution modules, and its default was **Hidden**. Studio Pro 11.18 renames the values: **Hidden** becomes **Private**, and **Usable** becomes **Public**. The default is now **Public**.

When you open an app in Studio Pro 11.18, all documents and elements in the modules of your app are set to **Public**. In add-on and solution modules that you develop, the existing values are kept. Because the stored value changes, the affected documents appear in the **Changes** pane.
