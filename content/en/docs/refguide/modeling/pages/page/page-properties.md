---
title: "Page Properties"
url: /refguide/page-properties/
weight: 10
---

## Introduction

This document describes page properties. For details on what pages are for and what kind of widgets can be placed on them, see [Pages](/refguide/pages/).

## Properties Pane {#properties-pane}

The properties pane is divided into two major sections by a toggle at the top of the pane: **Properties** and **Styling**. Page properties consist of the following sections:

Properties:

* [General](#general)
* [Common](#common)
* [Data](#data)
* [Designer](#designer)
* [Usage](#usage)
* [Navigation](#navigation)
* [Pop-up](#pop-up)

Styling:

* [Common](#common-styling)

## Properties {#properties}

### General Section {#general}

#### Platform

The values for the **Platform** property are:

* Web *(default)* – pages which are going to be displayed in a browser or web app
* Native – pages which are going to be displayed in a native mobile app

#### Layout Type {#layout-type}

The **Layout type**, determines the purpose of the page and how it is opened.

{{< expandable-table >}}

| Layout Type         | Description                                                  |
| ------------------- | ------------------------------------------------------------ |
| **Responsive**      | Pages that will work fine on all types of devices.           |
| **Tablet specific** | Pages to be displayed on a tablet because the responsive option does not provide a good user interface on a tablet. |
| **Phone specific**  | Pages to be displayed on a phone because the responsive option does not provide a good user interface on a phone. |
| **Modal pop-up**    | Pages that appear as [modal pop-up windows](https://www.wikiwand.com/en/Modal_window). |
| **Pop-up**          | Pages that appear as *modeless* pop-up windows.              |

{{< /expandable-table >}}

#### Layout

The [layout](/refguide/layout/) on which this page is based.

#### Title {#title}

The title of the page that is shown using the [page title widget](/refguide/page-title/). If the page is shown in a pop-up window, the title appears in the title bar of the pop-up. 

The title can be overridden. For example, the [Create button](/refguide/control-bar/) and the [Edit button](/refguide/control-bar/) of a data grid can refer to the same page, but they override the titles to **New** and **Edit**, respectively.

#### Autofocus {#autofocus}

The **Autofocus** property determines which element (if any) receives focus when users first arrive on a page. When enabled, it automatically sets focus to the first interactive element on the page, such as a text field, button, or dropdown menu. When an element receives focus, it typically shows a visible outline and can be immediately interacted with using keyboard controls. This feature is particularly beneficial for deterministic UX scenarios such as login forms.

However, autofocus can interfere with accessibility tools (particularly screen readers) and may disorient users by unexpectedly moving their focus position. Therefore, we recommended disabling it on most pages. Note that even with autofocus disabled, users can still navigate through interactive elements using the **Tab** key for keyboard navigation. You can choose to enable autofocus only for desktop platforms or across all devices, depending on your specific needs.

{{< expandable-table >}}

| Value | Behavior |
|-------|----------|
| Off | No autofocus |
| Desktop only | Autofocus is only enabled on desktop devices (computers/laptops) |
| All platforms | Autofocus is enabled on all devices (desktop, mobile, tablets) |

{{< /expandable-table >}}

By default, **Autofocus** is set to "Off" for any newly created pages. For backwards compatibility, pages created in versions prior to Mendix 11.1 **Autofocus** default to "Desktop only", as this was the autofocus behavior in earlier versions.

#### URL {#url}

A page's URL allows end users to directly navigate to the page (for example, from external links or bookmarks). It will be shown in the address bar of the browser when you visit the page. When navigating to a page without a URL configured, the last visited URL is shown. Note that the full URL of the page will be the base URL of your application followed by `/p/` and then by the configured URL of the page (for example, `http://example.mendixcloud.com/p/home_page`).

{{% alert color="info" %}}
The `/p/` URL prefix can be configured in [runtime settings](/refguide/runtime-tab/#url-prefix).
{{%/alert %}}

Pages with parameters can also have URLs. For those pages, all page parameters must be present in the URL. The URL syntax depends on the type of parameter:

* **Entity parameters** – Use the parameter name, a `/`, and then the attribute name enclosed in curly brackets: `{ParameterName/Attribute}`. Any attribute of type `Boolean`, `Decimal`, `Enumeration`, `Integer`, `Long`, or `String` can be used. For example, in the URL `product/{Product/Name}`, the `Name` attribute of the page parameter `Product` will be used (in a browser, the URL appears as `http://example.mendixcloud.com/p/product/hammer`).
* **Primitive parameters** – Primitive parameters are page parameters of a simple type (such as `String` or `Integer`) rather than an entity type. Use the parameter name enclosed in curly brackets: `{ParameterName}`. For example, in the URL `product/{ProductName}`, the value of the primitive page parameter `ProductName` will be used.

Additionally, you can use `Id` as an attribute to include the identifier of the entity in the URL. This would appear as `product/{Product/Id}`, for example. In the page URL dialog box, the configured URL is shown together with an example URL (with example values filled in for the parameters), and also shows which XPath queries the runtime will use to retrieve the page parameters. See this example URL in a dialog box:

{{< figure src="/attachments/refguide/modeling/pages/page/page-url-dialog.png" alt="page url dialog" class="no-border" >}}

{{% alert color="warning" %}}
Page URLs are not supported for pages that have non-persistable entities as parameters, or have optional parameters.
{{%/alert %}}

In simple e-commerce applications, the URLs can be configured as follows:

* *orders/* – the URL for a page with a data grid for `Orders` (in a browser, the URL will look like `http://example.mendixcloud.com/p/orders/`)

* *order/{Order/Id}* – the URL for a page with data from a particular `Order` (in a browser, the URL will look like `http://example.mendixcloud.com/p/order/3212449487634321`, where `3212449487634321` is the unique identifier of the `Order`)

* *category/{Category/Code}/product/{Product/Name}* - the URL for a page that shows a product and a category (in a browser, the URL will look like `http://example.mendixcloud.com/p/category/tools/product/hammer` where `tools` is used to retrieve the `Category` by its `Code`, and `hammer` is used to retrieve the `Product` by its `Name`)

{{% alert color="warning" %}}
Mendix does not recommend configuring page URLs for pages that are displayed as a pop-up. Navigating to such a URL will result in layout issues.
{{%/alert %}}

{{% alert color="info" %}}
Page and microflow URL patterns must be unambiguous. If two patterns match the same URL, the Mendix Runtime cannot determine which page or microflow to open. For best practices on structuring URLs and resolving conflicts, see the [Page and Microflow URLs](/refguide/general-best-practices/#page-and-microflow-urls) section in *General Development Best Practices*.
{{% /alert %}}

### Common Section {#common}

{{% snippet file="/static/_includes/refguide/common-section-link.md" %}}

### Data Section {#data}

#### Parameters {#parameters}

The list of [parameters](/refguide/page-parameter/) that this page expects. These parameters can be used by widgets on the page.

A page parameter is an input that needs to be passed from the calling page, microflow, or nanoflow to the current page. Page parameters determine information that can be reused on the page. For example, if you want to build an **Employee_Details_Edit** page, the page will have a parameter **Employee**. Thus when this page is called an Employee object needs to be passed to it to show the corresponding Employee data.

You can also use multiple page parameters. Multiple page parameters allow you to easily use multiple objects on a page that are not associated with each other. Using multiple page parameters, you can pass multiple arguments when opening a page, the same as with microflows and nanoflows.

#### Variables {#variables}

The list of variables defined on this page. The variables can be used by widgets directly without the need for a [data view](/refguide/data-view/).

Variables represent non-persistent, primitive values that are available to widgets on a page. Widgets can read and write to them as they were attributes, supporting features like formatting and validation. Variables are also available in expressions, so you can use them for page logic, such as conditional visibility, editability, text template parameters, XPath constraints, and as arguments to microflows and nanoflows.

You can also define a default value for variables. The expression is used to instantiate the variable at runtime and can make use of page parameters. 

Note that the default value is only set once for the lifetime of the page. Thus, a variable using the attribute of a page parameter will not receive updates made to the attribute as long as the page is open.

{{% alert color="info" %}}
For apps with [React Client](/refguide/mendix-client/react/) set to **Yes** or **Migration mode**, all widgets can use variables. When set to **No**, widgets built with Dojo cannot use variables. If present, unsupported widgets will be listed on the variables dialog.  

Note that Dojo widgets may affect neighboring widgets as well. For example, they may lose their ability to use variables in conditional visibility expressions. To counteract this, the affected widget can be wrapped in a container.
{{% /alert %}}

### Usage Section {#usage}

#### Mark as Used

You can search for unused items in Studio Pro by pressing <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>F</kbd>. Pages that are only used from Java code will be listed as unused, because Studio Pro cannot look inside Java source code.

By setting the property **Mark as used** to *Yes*, you specify that the document is used implicitly and Studio Pro will no longer list it when searching for unused items.

*Default value*: No

### Designer Section {#designer}

{{% snippet file="/static/_includes/refguide/designer-properties.md" %}}

### Navigation Section {#navigation}

#### Visible For

This property defines for what module roles the page is visible. This has an effect on [menus and navigation widgets](/refguide/menu-widgets/) and on buttons that are visible only if allowed (for example, an [action button](/refguide/button-widgets/) for editing).

For more information, see [Module Security](/refguide/module-security/).

### Pop-Up Section {#pop-up}

The **Pop-up** section is only displayed for pop-up pages. For more information on what pop-up pages are, see the [Layout Type](#layout-type) section.

#### Width (in Pixels)

This property specifies the pop-up page width in pixels. When set to 0, the width is determined automatically.

Default: *0*

#### Height (in Pixels)

This property specifies the pop-up page height in pixels. When set to 0, the height is determined automatically.

Default: *0*

#### Resizable

This property specifies whether the end-user can resize the pop-up or not.

Default: *Yes*

#### Close Action Type {#close-action-type}

This property determines how you configure the behavior that runs when an end-user closes the pop-up, for example by clicking the **Close** button in the title bar or by pressing <kbd>Esc</kbd>. The values are:

* **Action** *(default)* – You configure a client action on the page itself, in the same way as for a button.
* **Button (deprecated)** – You point to a button on the page.

Default: *Action*

{{% alert color="info" %}}
The **Close action type** property was introduced in Mendix 11.17.0. Pop-up pages that were configured with a close button in an earlier version are converted automatically when the referenced button uses the **Do nothing**, **Cancel changes**, **Close page**, **Save changes**, or **Sign out** action. All other pop-up pages keep the deprecated button reference until you switch them to **Action** yourself.
{{% /alert %}}

#### Close Action {#close-action}

This property configures the behavior that runs when an end-user closes the pop-up. What you can select depends on the [close action type](#close-action-type).

##### Action {#close-action-action}

When **Close action type** is set to **Action**, you select the client action that runs when the pop-up is closed. Configuring the action works the same as configuring the [on click event](/refguide/on-click-event/) of a button, except that you cannot make a microflow call asynchronous or abort it on validation errors.

The following actions are supported:

* [Do nothing](/refguide/on-click-event/#do-nothing)
* [Cancel changes](/refguide/on-click-event/#cancel-changes)
* [Call a microflow](/refguide/on-click-event/#call-microflow)
* [Call a nanoflow](/refguide/on-click-event/#call-nanoflow)
* [Close page](/refguide/on-click-event/#close-page)
* [Save changes](/refguide/on-click-event/#save-changes)
* [Delete object(s)](/refguide/on-click-event/#delete-objects)
* [Sign out](/refguide/on-click-event/#sign-out)

The other client actions cannot be used, because they either need a context object that the page does not provide, or do not make sense while a pop-up is closing.

Default: *Cancel changes*

##### Button (Deprecated) {#close-action-button}

When **Close action type** is set to **Button (deprecated)**, you point to a button on the page. When an end-user closes the pop-up, the app acts as if the selected button is clicked. If the selected button is not available, the pop-up rolls back any changes and closes the pop-up window.

Default: *Default (cancel)*

{{% alert color="warning" %}}
Pointing to a button is deprecated and results in a deprecation warning. Configure an action instead.

If you use the conditional visibility of the referenced button to run different close behaviors, that logic is not carried over when you switch to **Action**, because the close action is no longer a button reference. To keep conditional behavior, set the close action to call a nanoflow that contains the conditional logic.
{{% /alert %}}

#### Existing Pop-Ups

Existing pop-ups that use the legacy button reference continue to work after you update the project. They are automatically converted to the new action model only when the referenced button uses one of the following client actions:

* `DoNothingClientAction`
* `CancelChangesClientAction`
* `ClosePageClientAction`
* `SaveChangesClientAction`
* `SignOutClientAction`

#### Manual Conversion

If an existing pop-up cannot be converted automatically, switch its **Close action type** from the deprecated button reference to the new action configuration.

If you used the conditional visibility of the referenced close button to run different close behaviors, that logic is not carried over when you switch to the new action-based behavior. The close action is now a direct client action, so visibility conditions on the old button no longer affect it. To preserve conditional close behavior, configure the close action to call a nanoflow that contains the conditional logic.

## Styling {#styling}

### Common Section {#common-styling}

{{% snippet file="/static/_includes/refguide/common-section-link.md" %}}
