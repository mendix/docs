---
title: "Change List"
url: /refguide10/change-list/
weight: 2
#If moving or renaming this doc file, implement a temporary redirect and let the respective team know they should update the URL in the product. See Mapping to Products for more details.
---

{{% alert color="info" %}}
This activity works differently in microflows and in nanoflows. In nanoflows, changes done to the lists in a sub-nanoflow are not reflected in the original nanoflow, whereas in microflows, such changes are reflected.
{{% /alert %}}

## Introduction

The **Change list** activity allows you to change a list by adding objects to, and removing objects from, it. The activity works directly on the list provided, in contrast to the [List operation](/refguide10/list-operation/) activity.

## Properties

An example of change list properties is represented in the image below:

{{< figure src="/attachments/refguide10/modeling/application-logic/microflows-and-nanoflows/activities/list-activities/change-list/change-list-properties.png" alt="change list properties" width="700px" class="no-border" >}}

There are two sets of properties for this activity, those in the dialog box on the left, and those in the properties pane on the right.

The change list properties pane consists of the following sections:

* [Action](#action)
* [Common](#common)

## Action Section{#action}

The **Action** section of the properties pane shows the action associated with this activity.

You can open a dialog box to configure this action by clicking the ellipsis (**…**) next to the action.

You can also open the dialog box by double-clicking the activity, or right-clicking the activity and selecting **Properties**.

### List

The name of the list to be changed.

### Type

Defines the type of change that is applied to the list.

{{< expandable-table >}}

| Option | Description |
| --- | --- |
| Add *(default)* | The object (or objects) in the value property are added to the list. See [notes](#notes) below for additional information. |
| Remove | The object (or objects) in the value property are removed from the list. If there are duplicate objects in the list, then only one will be removed. If you ask to remove an object which isn't in the list, there is no error. |
| Clear | The list is emptied. |
| Replace | The list is emptied and the object (or objects) in the value property are added to the list. |

{{< /expandable-table >}}

#### When Using the Add Type{#notes}

If you do not want duplicates in your (microflow) list, you can either remove the object (or objects) first, or use the **Contains** [list operation](/refguide10/list-operation/) to examine the list before adding the object (or objects).

{{% alert color="info" %}}
In Studio Pro 10.9 and below, this works differently in nanoflows and microflows. In a nanoflow, objects will not be added if they are already in the list, whereas in a microflow, the same object can be added multiple times. In Studio Pro 10.10 and above, this difference is resolved: like in microflows, you can add duplicate objects in nanoflows regardless of whether they are added in a sub-nanoflow or outside of it.
{{% /alert %}}

### Value

Value defines the objects that are used to change the list. The value is entered using an [expression](/refguide10/expressions/). The expression must result in an object or list of objects of the same type of [entity](/refguide10/entities/) as the input list.

## Common Section{#common}

{{% snippet file="/static/_includes/refguide10/microflow-common-section-link.md" %}}
