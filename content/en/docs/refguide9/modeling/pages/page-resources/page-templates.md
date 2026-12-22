---
title: "Page Template"
url: /refguide9/page-templates/
weight: 20
aliases:
    - /refguide9/page-template.html
    - /refguide9/page-template
#If moving or renaming this doc file, implement a temporary redirect and let the respective team know they should update the URL in the product. See Mapping to Products for more details.
---

## Introduction

Page templates are the starting point for creating new pages. Every time you create a new page, you must first select a page template to base it off of (or make a blank page). Once you select a specific template as a baseline, the individual page is made, which can then be edited further to match that specific page's needs. 

When creating a new page, the user is presented with an overview of all the compatible page templates in the app. Page templates as document types allow users to edit existing page templates and even create entirely new ones.

## Custom Page Templates

By mapping out the common design patterns of an app in a custom page template, a great deal of the initial work involved in creating new pages can be mitigated. We recommend making a custom page template for any often-used page type your app's use case requires. Then, with every new page you make, you save development time as you leverage the templates' convienence. 

Generally, page templates are stored in the app's [UI resources package](/refguide9/ui-resources-package/). This keeps them in sync with the app theme, as well as providing a handy place to consolidate all design-related data. 

To create a page template, right-click a page in either the **App Explorer** or an empty section of the working area and select **Create page template**. The page will be added as a new page template, which will automatically make it available in the **Create Page** wizard.

As the purpose of page templates is to facilitate design rather than functionality, page templates should be devoid of references to other documents. This is to prevent users from facing confusing errors when creating a new page. It also mitigates the chance of errors when importing page templates from a different app.

Page template properties are described in the sections below.

## Common Properties

{{% snippet file="/static/_includes/refguide9/common-section-link.md" %}}

## Designer Properties

{{% snippet file="/static/_includes/refguide9/designer-properties.md" %}}

## General Properties

### Display Name

The display name determines by what name the page template will appear in the **Create Page** wizard.

### Image

The image selected will appear in the **Create Page** wizard. Selecting a representative image will allow users to easily distinguish between page templates. If left blank, the template will display an empty white field. Any image selected will be scaled down to 200x200 pixels.

### Category

The category is used to group page templates in the **Create Page** dialog box.

### Category Weight

The category weight determines the order of categories inside the **Create Page** dialog box (in ascending order). If page templates with the same category have different category weights, the lowest is used to determine the position.

### Shown When

Depending on the context in which a page is created, the user is presented with a different set of page templates to choose from. This setting determines which set the page template belongs to.

{{< expandable-table >}}

| Value | Description |
| --- | --- |
| Creating new pages *(default)* | The page template is available when creating new pages from most contexts, such as from the App Explorer. |
| Generating edit pages | The page template is available when a user generates a new page from a new or edit button. |
| Generating select pages | The page templates is available when the user generates a new page from a select button. |

{{< /expandable-table >}}

This setting may also place extra restrictions on the template. Page templates intended as new or edit pages require exactly one top-level data view be present. Page templates intended as Select pages require exactly one list view, data grid, or template grid. 

### Layout Type

[Layouts](/refguide9/layout/) are all assigned a type in their properties. This type determines in which profiles the layout can be used. To ensure that a user can always map a page template to a compatible layout during page creation, a page template must be assigned one of these same layout types. In practice, this setting will affect in which profile tab of the **Create Page** wizard the page template is displayed. Additionally, it will automatically restrict the default layout setting to layouts of the same type.

### Preview Layout

Although page templates and layouts can be mixed and matched, this setting will determine which layout will be used to display the template in the editor. It also has a minor effect on the page creation process: if the template describes contents for layout [placeholders](/refguide9/placeholder/) that are not present in the previously selected layout, the first compatible layout will be pre-selected in the **Create Page** wizard. For a full description of the interaction between a page template and its preview layout, see [Layout](/refguide9/layout/).

The options available for this setting are regulated by the layout type setting. If you are having trouble finding the layout you are looking for, check if the layout type of the template and the desired layout match.
