---
title: "Date Picker"
url: /refguide/date-picker/
weight: 60
#If moving or renaming this doc file, implement a temporary redirect and let the respective team know they should update the URL in the product. See Mapping to Products for more details.
---

## Introduction

A **date picker** is used to display and, optionally, allow the end-user to edit the value of an attribute or a variable of [data type](/refguide/data-types/) *Date and Time*. It uses the values set in the **Languages** tab of **App Settings** to display a correctly localized value to the end-user, using the **Language** object associated with the end-user.

A date picker must be placed within a data context to display or edit the intended value:

* A [data container](/refguide/data-widgets/) widget containing an object
* A snippet containing one or more [parameters](/refguide/page-properties/#parameters)
* A page or a snippet containing one or more [variables](/refguide/page-properties/#variables)

The name of the configured value is shown inside the date picker widget, between square brackets, and colored blue.

For example, the following date picker allows the end-user to see, and set, the **LastContacted** date of a customer.

{{< figure src="/attachments/refguide/modeling/pages/input-widgets/date-picker/date-picker.png" class="no-border" >}}

## Properties Pane

The properties pane is divided into two major sections by a toggle at the top of the pane: **Properties** and **Styling**. Date picker properties consist of the following sections:

Properties:

* [General](#general)
* [Data Source](#data-source)
* [Label](#label)
* [Editability](#editability)
* [Visibility](#visibility)
* [Validation](#validation)
* [Accessibility](#accessibility)
* [Common](#common)
* [Events](#events)

Styling:

* [Design Properties](#design-properties)
* [Common](#common-styling)

## Properties

### General Section{#general}

#### Date Format

The date format determines whether the date picker displays the values as a date, time, date and time, or in a custom format.

The format chosen here does not affect how data is stored; in all cases both a date and a time will be recorded. It merely affects how the data is displayed. The date and/or time formats also depend on the localization (language) of the end-user viewing the data.

The possible values for date format are shown below:

* **Date** *(default)*
* **Time**
* **Date and time**
* **Custom** (see below for more details)

#### Custom Date Format

If you choose **Custom** as the date format (see above), this property determines how the value is formatted. The custom date format is a string that allows for any combination of symbols found in the table below. Any punctuation will be rendered literally.

Custom date formats, as well as date handling in general, are tricky technologies with real business ramifications. Be aware of the following behaviors when using this widget:

* When the custom date format uses `yyyy`, the date picker also accepts a two-digit year (`yy`).
* The date picker uses a reference date for parsing partial date inputs (for example `mm/dd` or `yy/mm/dd`) into complete date inputs `yyyy/mm/dd`. The reference date is the date from the value already in the field. If the field is empty, the current date is the reference date.
* For two-digit year input, the date picker chooses the century that places the entered year closest to the reference year. If two years are equally close, it chooses the earlier year.
    * For example, with `2026` as the reference year (if the field previously contained a date in `1970`, entering `24` results in `1924`):
        * `24` {{< icon name="arrow-narrow-right" >}} `2024`
        * `75` {{< icon name="arrow-narrow-right" >}} `2075`
        * `76` {{< icon name="arrow-narrow-right" >}} `1976`
        * `97` {{< icon name="arrow-narrow-right" >}} `1997`
* Even though a date picker with a custom date format is editable, the calendar drop-down button will only be shown if the custom format represents a full date (that is, the year [`y`–`yyyy`], month [`M`–`MMMM`], and day of month [`d`–`dd`] tokens are all present in the custom format).

{{% snippet file="/static/_includes/refguide/custom-date-format-tokens.md" %}}

#### Placeholder Text

The placeholder text is shown if the date value is empty. It can be used to give the end-user a hint as to the expected format.

{{% alert color="warning" %}}
Placeholder text will not be displayed if a native date picker is available (that is, for iOS and Android versions 4.0 and above).
{{% /alert %}}

### Data Source Section{#data-source}

{{% snippet file="/static/_includes/refguide/data-source-section-link.md" %}}

### Label Section{#label}

{{% snippet file="/static/_includes/refguide/label-section-link.md" %}}

### Editability Section{#editability}

{{% snippet file="/static/_includes/refguide/editability-section-link.md" %}}

### Visibility Section{#visibility}

{{% snippet file="/static/_includes/refguide/visibility-section-link.md" %}}

### Validation Section{#validation}

{{% snippet file="/static/_includes/refguide/widget-validation-link.md" %}}

### Accessibility Section{#accessibility}

#### Aria Required

In a date picker widget, when **Aria required** is set to **Yes** then assistive technologies will read out the field that is required. When set to **No** then assistive technologies will not read the field out.

### Common Section{#common}

{{% snippet file="/static/_includes/refguide/common-section-link.md" %}}

### Events Section{#events}

#### On Change{#on-change}

The on-change property specifies an action that will be executed when leaving the widget, either by using the <kbd>Tab</kbd> key or by clicking another widget, after the value has been changed.

{{% snippet file="/static/_includes/refguide/events-section-link.md" %}}

#### On Enter

The on-enter property specifies an action that will be executed when the widget is entered, either by using the <kbd>Tab</kbd> key or by clicking it with the mouse.

{{% snippet file="/static/_includes/refguide/events-section-link.md" %}}

#### On Leave

The on-leave property specifies an action that will be executed when leaving the widget, either by using the <kbd>Tab</kbd> key or by clicking another widget.

This differs from the [On change](#on-change) property in that the event will always be triggered, even if the value has not been changed.

{{% snippet file="/static/_includes/refguide/events-section-link.md" %}}

## Styling

### Design Properties Section{#design-properties}

{{% snippet file="/static/_includes/refguide/design-section-link.md" %}} 

### Common Section{#common-styling}

{{% snippet file="/static/_includes/refguide/common-section-link.md" %}}

## Keyboard Support {#keyboard-support}

End-users can reach the input field of the date picker with <kbd>Tab</kbd> and type a date in it. The calendar button next to the input field is not in the tab order, because it is meant for mouse and touch input. Keyboard users open the calendar from the input field instead.

The following keys work in the input field:

| Key | Action |
| --- | --- |
| <kbd>Down Arrow</kbd> | Opens the calendar and moves focus to the selected date, or to today if no date is selected. |
| <kbd>Enter</kbd> | Confirms the typed date. |

The following keys work in the calendar:

| Key | Action |
| --- | --- |
| <kbd>Left Arrow</kbd> / <kbd>Right Arrow</kbd> | Moves to the previous or next day. In right-to-left languages, the direction is reversed. |
| <kbd>Up Arrow</kbd> / <kbd>Down Arrow</kbd> | Moves to the same day in the previous or next week. |
| <kbd>Page Up</kbd> / <kbd>Page Down</kbd> | Moves to the same day in the previous or next month. |
| <kbd>Alt</kbd> + <kbd>Page Up</kbd> / <kbd>Alt</kbd> + <kbd>Page Down</kbd> | Moves to the same day in the previous or next year. |
| <kbd>Home</kbd> / <kbd>End</kbd> | Moves to the first or last day of the month. |
| <kbd>Enter</kbd> / <kbd>Space</kbd> | Selects the date, closes the calendar, and returns focus to the input field. |
| <kbd>Escape</kbd> | Closes the calendar without selecting a date and returns focus to the input field. |

{{% alert color="info" %}}
The calendar is not available when a native date picker is used (see [Placeholder Text](#placeholder-text)), or when a custom date format does not represent a full date (see [Custom Date Format](#custom-date-format)).
{{% /alert %}}

## Read More

* [Data View](/refguide/data-view/)
* [Attributes](/refguide/attributes/)
* [Variables](/refguide/page-properties/#variables)
