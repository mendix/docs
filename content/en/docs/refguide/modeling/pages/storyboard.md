---
title: "Storyboard"
url: /refguide/storyboard/
weight: 11
description: "Describes storyboard in Studio Pro, which shows how the pages of your app are connected."
cascade:
    - beta: true
---

## Introduction

{{% alert color="warning" %}} This feature is in beta. For more information, see [Release Status](/releasenotes/release-status/). {{% /alert %}}

Storyboard gives you a visual overview of the pages in your app and how users can navigate between them:

{{< figure src="/attachments/refguide/modeling/pages/storyboard/storyboard-overview.png" alt="Storyboard showing two navigation profiles connected by arrows to page cards in the Finances module, with a minimap in the corner" >}}

Storyboard stays up to date while you work on your app. You can filter it by module, navigation profile, and user role, and search it for pages. You can also ask Maia to add pages, connect pages, or change a page.

## Opening Storyboard

To open storyboard, double-click **Storyboard** in the [App Explorer](/refguide/app-explorer/). Storyboard opens in its own tab.

## Reading Storyboard {#reading}

### Pages

Storyboard shows previews of pages as cards. These previews are screenshots, which are kept up to date as you make changes to your app.

The appearance of a card gives you extra information about the page:

* A green border indicates a page in a UI module
* A blue border indicates a page in a module from the Marketplace
* A thicker border with a home badge indicates a home page
* A warning badge indicates a page that cannot be reached from any home page or navigation menu (meaning end-users cannot get to the page by navigating)

Pages are grouped per module in a labeled area.

### Navigation Profiles

Each [navigation profile](/refguide/navigation/) of your app is shown as a small purple card, labeled with the profile type, for example **Responsive**. Arrows lead from the navigation profile to its home pages and menu items.

### Microflows and Nanoflows

By default, microflows and nanoflows are shown only as arrows going from page to page. You can hover these arrows to view more details, such as the name of the microflow or nanoflow, as well as any parameters.

To have a more detailed view of the app, microflows and nanoflows can be enabled by clicking the **Show microflows and nanoflows** button in the toolbar.

If you do this, microflows are displayed as small cards. Hovering over a card shows the name of the microflow or nanoflow. Clicking one of these cards expands it, showing even more details such as its module and its parameters. If you expand a microflow or nanoflow, everything that is not part of its chain of callers and called flows is dimmed, highlighting the flow from page to page.

### Connections

The arrows between cards show how end-users can navigate your app:

* A gray solid line indicates direct navigation, for example, a button that opens a page, a menu item, or a home page
* A blue line indicates navigation through a microflow
* A green dotted line indicates navigation through a nanoflow
* A gray dashed line indicates back navigation: navigation that leads back to a page earlier in the flow

When microflows and nanoflows are shown as cards, the arrows are gray by default. They only show their color when you hover over them or select a connected microflow or nanoflow.

Hover over an arrow to see the details of the connection. The details shown depend on the type of connection and how that connection has been configured:

* The element that triggers the navigation and its name, for example, **Button Save**
* The event, for example, **on Click**
* The action, for example, **Call microflow**, and whether it is back navigation
* The microflow or nanoflow
* The arguments that are passed

For a microflow or nanoflow, double-clicking the arrow or right-clicking it and select **Go to document** to open the microflow or nanoflow.

Storyboard shows the following types of navigation:

* Widget actions that open a page, create an object, call a microflow, or call a nanoflow
* Menu items and home pages in the navigation, including role-based home pages
* **Show page** activities in microflows and nanoflows
* Microflows and nanoflows calling other microflows and nanoflows
* Navigation in [snippets](/refguide/snippet/), which is shown on the pages that use the snippet

Other ways of navigating, such as opening a link, are not shown.

## Working with Storyboard {#working}

### Navigating the Canvas

You can do the following on the canvas:

* Double-clicking a page, microflow, or nanoflow card opens an editor for that document
* Click **Fit to screen** in the toolbar to show all content
* Use the minimap to see where you are on the canvas (clicking the minimap will take you to that part of the canvas)

The layout is automatic, meaning cards cannot be moved around.

### Working with Pages

When you hover over a page card, the following options appear:

* **Change with Maia** – Opens the page preview, where you can change the page with Maia. See [Changing a Page with Maia](#change-page-with-maia).
* **Open in tab** – Opens the page in the page editor.

{{< figure src="/attachments/refguide/modeling/pages/storyboard/page-card-hover.png" alt="Hovered page card showing the Change with Maia and Open in tab buttons, and the + handle below the card" width="500" >}}

When you right-click a page card, you can choose from the following options:

* **Change with Maia** – Opens the page preview, where you can change the page with Maia,
* **Go to document** – Opens the page in the page editor.
* **Regenerate preview** – Creates a new preview of the page, useful in cases where you think the preview screenshot is not entirely up to date.
* **Delete** – Deletes the page from the app. This requires additional confirmation.

### Filtering and Searching {#filtering}

Use the toolbar to choose which part of your app is shown:

* **Modules** – Chooses which modules are shown. The list shows how many pages each module contains. By default, the **System** module and modules from the Marketplace are hidden.
* **User roles** – Shows only the pages that the selected user roles can open, and only the home pages for these roles. This filter is only available if security is enabled for your app.
* **Navigation profiles** – Shows only the pages that can be reached from the selected navigation profiles. Select **Unreachable pages** to also show pages that cannot be reached from any navigation profile.
* **Search** – Types (part) of the name of a page and matching pages are highlighted. If there is a matching page outside of the currently visible area, indicators appear on the edge of the screen. Clicking one of these takes you to the matching page.

## Page Previews {#page-previews}

Storyboard takes a screenshot that acts as a preview for each page. This happens in the background while you work on your app. In large apps, it can take a while before all previews are ready.

The previews are kept up to date automatically:

* When you change a page, a new preview is created (the old preview stays visible, with a loading indicator, until the new one is ready)
* When you switch to another language in your app, all previews are created again in that language

You can also create previews again manually: right-click a page and select **Regenerate preview** for one page, or click **Refresh all previews** in the toolbar for all pages.

## Using Maia in storyboard {#maia}

You can ask Maia to add pages, connect pages, and change pages directly from storyboard. In each case, you describe what you want in a short prompt. Storyboard then sends your request to Maia, together with the pages involved. The **Maia** pane opens and shows Maia's progress, answers, and any follow-up questions. When Maia changes your app, storyboard is updated automatically.

In all prompts, press <kbd>Enter</kbd> to send your request. To close a prompt without sending it, press <kbd>Esc</kbd> or click outside the prompt.

### Adding a Page {#add-page}

To add a page that can be reached from an existing page, do the following:

1. Hover over the page card. A **+** handle appears at the bottom of the card (or on the right, in a **Left to right** layout).
1. Click the **+** handle.
1. Describe the page you want to add, and how end-users should get to it from the existing page.
1. Press <kbd>Enter</kbd>.

Maia creates the new page and connects it to the existing page. Maia may ask follow up questions, for example if it is not clear how the navigation should work. After the new page has been created, it appears automatically in storyboard.

To add a page that is not connected to any other page, right-click an empty part of the canvas, select **Add page with Maia**, and describe the page you want to add.

### Connecting Two Pages {#connect-pages}

To connect two existing pages, do the following:

1. Hover over the page you want to navigate from.
1. Drag the **+** handle onto the page you want to navigate to.
1. Describe how the pages should be connected, for example, *add a button to the header that opens the page*.
1. Press <kbd>Enter</kbd>.

Maia adds the navigation between the pages. When the change has been made, the new connection appears in storyboard.

### Changing a Page with Maia {#change-page-with-maia}

To edit a page, hover over its card and click **Change with Maia**, or right-click the card and select **Change with Maia**. The page opens in a preview window.

The page in the preview cannot be edited directly. Instead, you can ask Maia to change any widget on the page: hover over or select a widget, click the Maia button that appears next to the widget's name, and describe the change. This works in the same way as in the page editor. For more information, see the [Editing Elements with Maia](/refguide/page/#edit-with-maia) section in *Page*.

To close the preview, click **Close**, press <kbd>Esc</kbd>, or click outside the preview window.

## Read More

* [Pages](/refguide/pages/)
* [Page](/refguide/page/)
* [Navigation](/refguide/navigation/)
* [Mendix AI Assistance (Maia)](/refguide/mendix-ai-assistance/)
