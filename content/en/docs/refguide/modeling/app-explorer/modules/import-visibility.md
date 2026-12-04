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

When you develop an [add-on or solution module](/refguide/configure-add-on-and-solution-modules/), the import visibility also decides what consumers of the module can use: only **Public** documents and elements are exposed.

## Marking Documents and Elements as Private or Public {#set-import-visibility}

To change the import visibility of a document, right-click it in the App Explorer and select **Set to private** or **Set to public**. You can select several documents at once.

{{< figure src="/attachments/refguide/modeling/app-explorer/modules/import-visibility/set-document-private.png" alt="Set to private in the context menu of a microflow in the App Explorer" width="450px" class="no-border" >}}

To change the import visibility of a domain model element, do one of the following:

* Right-click the entity, attribute, or association in the domain model and select **Set to private** or **Set to public**.
* Set the **Import visibility** property in the element's properties.

{{< figure src="/attachments/refguide/modeling/app-explorer/modules/import-visibility/set-element-private.png" alt="Set to private in the context menu of an association in the domain model" width="600px" class="no-border" >}}

{{% alert color="info" %}}
The import visibility cannot be changed for documents and elements of imported modules. The attributes of a private entity are always private, so their import visibility cannot be set separately.
{{% /alert %}}

## Showing and Hiding Private Documents {#show-private-documents}

Private documents are marked with the {{% icon name="view-off" %}} icon in the App Explorer.

You can choose per module whether private documents are shown. Right-click the module in the App Explorer and select **Show private documents** or **Hide private documents**. This option is available when the module contains private documents.

{{< figure src="/attachments/refguide/modeling/app-explorer/modules/import-visibility/hide-private-documents.png" alt="Hide private documents in the context menu of a module that contains a private microflow" width="600px" class="no-border" >}}

By default, private documents are shown for the modules of your app and hidden for imported modules and add-on modules. Your choice is stored per module in your local settings for the app, so it does not change the app for other team members.

The same choice also applies when you select a document, for example in a document selector or in the **Go To** dialog: hidden private documents are not offered.

## Showing and Hiding Private Elements in the Domain Model {#show-private-elements}

In the domain model editor, you can show or hide private elements with the **Private elements** option in the **View** menu of the toolbar. Private elements are marked with the {{% icon name="view-off" %}} icon.

{{< figure src="/attachments/refguide/modeling/app-explorer/modules/import-visibility/private-elements-view-option.png" alt="Private elements option in the View menu of the domain model editor" width="390px" class="no-border" >}}

When you open the domain model, this option follows the choice for private documents of the module. When you hide a private entity, its associations are hidden too. When you go to a private element, for example from **Find** results, private elements are shown automatically.

## Using Private Elements in Other Modules {#use-private-elements}

Private entities, attributes, and associations of a module are not suggested when you work in another module. This applies to entity and attribute selectors, and to auto-complete in expressions, XPath constraints, and OQL queries.

Private elements are still suggested in these cases:

* In their own module
* When they belong to the System module
* In other solution modules of the same solution

## Upgrading Apps to Studio Pro 11.18 {#upgrading}

Before Studio Pro 11.18, the export level of documents and elements was only used in add-on and solution modules, and its default was **Hidden**. The values have been renamed: **Hidden** is now **Private**, and **Usable** is now **Public**. The default is now **Public**.

When you open an app in Studio Pro 11.18, all documents and elements in the modules of your app are set to **Public**. In add-on and solution modules that you develop, the existing values are kept. Because the stored value changes, you will see the affected documents in the **Changes** pane.

{{% alert color="warning" %}}
New documents and elements in an add-on or solution module are now **Public** by default, so consumers can use them. Set the documents and elements that consumers should not use to **Private** before you publish the module.
{{% /alert %}}
