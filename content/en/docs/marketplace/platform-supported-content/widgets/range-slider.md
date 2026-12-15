---
title: "Range Slider"
url: /appstore/widgets/range-slider/
description: "Describes the configuration and usage of the Range Slider widget, which is available in the Mendix Marketplace."
#If moving or renaming this doc file, implement a temporary redirect and let the respective team know they should update the URL in the product. See Mapping to Products for more details.
---

## Introduction

The [Range Slider](https://marketplace.mendix.com/link/component/52704/) allows the user to set a range using a slider. You need to configure a minimum value and a maximum value for the slider, which define the limits of the slider's track. The user can set a range within these limits by defining the lower bound value and the upper bound value of the range.

{{% alert color="info" %}}
If the user needs to set one value, instead of a range, you should use the [Slider](/appstore/widgets/slider/) widget instead.
{{% /alert %}}

### Features

* Configure the minimum value and the maximum value, which define the limits of the slider's track, and then the user can set the lower bound value and the upper bound value of a range within these limits:

    {{< figure src="/attachments/appstore/platform-supported-content/widgets/range-slider/sample-range.png" class="no-border" >}}

* Set a step size, which is the difference between two adjacent values on the slider:

    {{< figure src="/attachments/appstore/platform-supported-content/widgets/range-slider/step-value.png" class="no-border" >}}

* Set a microflow that is executed when the user changes the range value on the slider
* Show a tooltip when the user clicks or moves a slider handle
* Render the slider with different colors using the **Style** design property (**Brand Primary**, **Brand Success**, **Brand Warning**, or **Brand Danger**)

{{% alert color="warning" %}}
Range Slider version 3.0.0 updated the underlying slider library to a new major version. This might break custom styling that targets the widget's internal elements.
{{% /alert %}}

## Configuration

To configure this widget, follow these steps:

1. In Studio Pro, place the Range Slider widget in the context of an object that has Integer, Long, or Decimal attributes to store the lower bound value and the upper bound value of the range
1. Double-click the Range Slider widget to open the **Edit Range Slider** dialog box.
1. Configure the widget using the properties described in the sections below.

### General Tab

#### Data Source Section

* **Lower bound attribute** – Defines the attribute to store the lower bound value of the range.
* **Upper bound attribute** – Defines the attribute to store the upper bound value of the range.

#### General Section

* **Enable advanced options** – When set to **Yes**, shows the step size, tooltip, and **Track** tab properties in Studio Pro; when set to **No** (default), these properties are hidden and keep their current values.
* **Minimum value type** – Wets the type of the value source for the **Minimum value** property:
    * **Static** – If selected, the minimum value is a static value.
    * **Dynamic** – If selected, the minimum value is a dynamic value.
    * **Expression** – If selected, the minimum value is an [expression](/refguide/expressions/).
* **Minimum value** – Sets the minimum value of the slider (default static value: 0).
* **Maximum value type** – Sets the type of the value source for the **Maximum value** property:
    * **Static** – If selected, the maximum value is a static value.
    * **Dynamic** – If selected, the maximum value is a dynamic value.
    * **Expression** – If selected, the maximum value is an [expression](/refguide/expressions/).
* **Maximum value** – Sets the maximum value of the slider (default static value: 100).
* **Step size type** – Sets the type of the value source for the **Step size** property:
    * **Static** – If selected, the step size is a static value.
    * **Dynamic** – If selected, the step size is a dynamic value.
    * **Expression** – If selected, the step size is an [expression](/refguide/expressions/).
* **Step size** – Sets the difference between two adjacent values on the slider (default static value: 1); the step size must be greater than zero, and the difference between the maximum and minimum values should be evenly divisible by it.
* **Show tooltip**
    * **Yes** (default) – If selected, a tooltip is displayed when the user clicks or moves a slider handle
        * **Lower bound tooltip type** – Sets the tooltip type for the lower bound value.
            * **Value** (default) – If selected, the tooltip shows the current lower bound value of the range.
            * **Custom** – If selected, you can define a custom tooltip:
                * **Tooltip** – Defines the custom tooltip.
        * **Upper bound tooltip type** – Sets the tooltip type for the upper bound value:
            * **Value** (default) – If selected, the tooltip shows the current upper bound value of the range.
            * **Custom** – If selected, you can define a custom tooltip:
                * **Tooltip** – Defines the custom tooltip.
    * **No** – If selected, no tooltip is shown when the user clicks or moves a slider handle.
* **Tooltip always visible**:
    * **Yes** – If selected, the tooltip is always visible
    * **No** (default) – If selected, the tooltip is only shown when you click or move the slider handles.
* **Show label**:
    * **Yes** – If selected, you can define the label caption.
        * **Label caption** – Defines the label caption of the widget that is displayed on the page.
    * **No** (default) – If selected, there is no label for this widget on the page.

#### Editability Section

**Editable** – Determines if the widget can be edited.

{{% alert color="info" %}}For more information, see [Editability Section](/refguide/common-widget-properties/#editability) in *Properties Common in the Page Editor*.{{% /alert %}}

#### Visibility Section

**Visible** – Determines if the widget visible or not.

{{% alert color="info" %}}For more information, see [Visibility Section](/refguide/common-widget-properties/#visibility-properties) in *Properties Common in the Page Editor*.{{% /alert %}}

### Track Tab

The properties on this tab are shown when **Enable advanced options** is set to **Yes**.

* **Number of markers** – Sets the number of the markers that appear along the slider's track; markers are shown when the value is larger than 0 (default: 1).
* **Decimal places** – Sets the number of decimal places for marker values and tooltip values (default: 0); marker labels and tooltips use the decimal separator and digit grouping of the user's locale.
* **Orientation** – Determines the orientation of the slider:
    * **Horizontal** (default) – If selected, the orientation of the slider is horizontal.
    * **Vertical** – If selected, the orientation of the slider is vertical and you must set **Height unit** and **Height**.
        * **Height unit** – Specifies the type of unit which is used for the **Height** property:
            * **Percentage** (default) – If selected, the aspect ratio is used to specify the height.
            * **Pixels** – If selected, an absolute value is used to specify the height.
        * **Height** – The height in pixels or percentage based on the setting of **Height unit** (default: 100).

### Events Tab

**On change** – Sets the action to execute when the slider changes its value

{{% alert color="info" %}}For more information, see [Event Actions](/refguide/on-click-event/#actions) in *Properties Common in the Page Editor*.{{% /alert %}}

### Common Tab

For more information, see [Common Section](/refguide/common-widget-properties/#common-properties) in *Properties Common in the Page Editor*.

## Widgets Below Version 2.0.0

Features:

* Adjust lower bound and upper bound values on the slider
* Execute a microflow when a slider value is changed or clicked
* Show or hide a tooltip upon hover
* Render slider with different Bootstrap colors

Configuration:

* **Data source** tab
    * **Range minimum attribute** – The attribute that contains the minimum slider value; if not provided, the **Default minimum value** is used.
    * **Range maximum attribute** – The attribute that contains the maximum slider value; if not provided, the **Default maximum value** is used.
    * **Selected minimum attribute** – The attribute that contains the minimum bound slider value.
    * **Selected maximum attribute** – The attribute that contains the maximum bound slider value.

    {{% alert color="info" %}}The difference between the maximum value and the minimum value should be divisible by 2 (as in, `(maximumValue – minimumValue) % 2 = 0`).{{% /alert %}}
