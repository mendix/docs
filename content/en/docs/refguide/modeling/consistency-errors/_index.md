---
title: "Consistency Errors"
url: /refguide/consistency-errors/
weight: 17
description: "Describes consistency errors in Mendix Studio Pro and the way to fix them."
---

## Introduction 

To make sure that your app is always consistent and properly built, Studio Pro does consistency checks when you build your app. 

When a consistency check is not met, Studio Pro will notify you about this via consistency errors on the [Errors pane](/refguide/errors-pane/). The errors in pages, microflows, domain models, and document templates will be highlighted:

{{< figure src="/attachments/refguide/modeling/consistency-errors/errors-pane.png" alt="Errors Pane" class="no-border" >}}

If you cannot see the **Errors** pane, you can enable it from the menu option **View > Error list**.

To enable you to find your errors quickly, each error will show you:

* A unique **Error Code** for the error
* A **Message** describing the error
* The name of the page **Element** causing the error
* The **Document** where this element is
* The **Module** where the document is

Double-clicking the error will take you directly to the element causing the error.

Errors need to be solved before your app can be deployed. A consistency error can occur in the following editors or functionalities of Studio Pro:

* [Pages](/refguide/consistency-errors-pages/) 
* [Navigation](/refguide/consistency-errors-navigation/) 
* [Microflows](/refguide/microflows/)
* [Testflows](/refguide/testflows/) (beta)
* [Workflows](/refguide/workflows/)
* [Data in the Domain Model](/refguide/domain-model/)
* [Integration](/refguide/integration/)
* [Security](/refguide/security/)

{{% alert type="info" %}}
Consistency errors only flag issues within the Mendix model. Errors in code actions (for example, Java, JavaScript, or styling) are not included.
{{% /alert %}} 

## Testflows {#testflows}

If a testflow contains an element that is not allowed, Studio Pro shows a consistency error. For more information on what a testflow can contain, see the [Testflow Elements](/refguide/testflows/#elements) section in *Testflows*.

## Read More

* [Page Editor Consistency Errors](/refguide/consistency-errors-pages/)
* [Navigation Consistency Errors](/refguide/consistency-errors-navigation/)
* [Offline-First Consistency Errors](/refguide/consistency-errors-offline/)
* [Errors Pane](/refguide/errors-pane/)
* [Pages](/refguide/pages/)
* [Microflows](/refguide/microflows/) 
* [Workflows](/refguide/workflows/)
* [Navigation in Mendix](/refguide/navigation/)
