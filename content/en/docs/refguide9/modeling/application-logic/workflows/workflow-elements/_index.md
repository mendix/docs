---
title: "Workflow Elements"
url: /refguide9/workflow-elements/
weight: 10
---

## Introduction

A workflow is composed of elements that you can drag on a path from the **Toolbox** or that you can see in the working area of the editor (. Below is a categorized overview of all elements. The following categories are used:

* [Parameters](#parameters)
* [General](#general)
* [User tasks](#user-tasks)
* [System actions](#system)

## Workflow Parameters {#parameters}

A [workflow parameter](/refguide9/workflow-parameters/) is input data for your workflow. The **WorkflowContext** parameter is a business-related data that travels through the workflow:
{{< figure src="/attachments/refguide9/modeling/application-logic/workflows/workflow-elements/workflow-context.png" alt="Workflow Context Example" class="no-border" >}}

## General {#general}

Elements in the general category help you control the workflow path, for example, add parallel paths or end them. 

The elements of this category are described in the table below:

{{< expandable-table >}}

| Graphic                                                     | Element                           | Description                                                  |
| ----------------------------------------------------------- | --------------------------------- | ------------------------------------------------------------ |
| {{< figure src="/attachments/refguide9/modeling/application-logic/workflows/workflow-elements/start-event.png" alt="Start Event" class="no-border" >}} | Start event                    | The starting point of a workflow. Workflows are triggered either by the [Call workflow](/refguide9/on-click-event/#call-workflow) on-click event on pages or by the [Workflow call](/refguide9/workflow-call/) action in microflows. <br />Click the start event to open [workflow properties](/refguide9/workflow-properties/). |
| {{< figure src="/attachments/refguide9/modeling/application-logic/workflows/workflow-elements/annotation.png" alt="Annotation" class="no-border" >}} | Annotation | An annotation is an element that can be used to put comments to a flow. For example, you can add a comment for your team that one of the user tasks needs to be changed later. <br />You can add annotations to the workflow or to individual activities. To add the annotation to the workflow, drag and drop the annotation in the editor's working area. To add the annotation to the activity, drag and drop it inside the activity. |
| {{< figure src="/attachments/refguide9/modeling/application-logic/workflows/workflow-elements/decision.png" alt="Decision" class="no-border" >}} | [Decision](/refguide9/decision-in-workflows/) | Makes a choice based on a condition and follows one and only one of the outgoing paths. |
| {{< figure src="/attachments/refguide9/modeling/application-logic/workflows/workflow-elements/parallel-split.png" alt="Parallel Split" class="no-border" >}} | [Parallel split](/refguide9/parallel-split/)  | Adds two parallel paths to your workflow.                    |
| {{< figure src="/attachments/refguide9/modeling/application-logic/workflows/workflow-elements/jump.png" alt="Jump Activity" class="no-border" >}} | [Jump](/refguide9/jump-activity/)             | Allows you to jump to other activities in the workflow.      |
| {{< figure src="/attachments/refguide9/modeling/application-logic/workflows/workflow-elements/end-event.png" alt="End event" class="no-border" >}} | End event                      | Ends the path of the workflow                                |

{{< /expandable-table >}}

{{% alert color="info" %}}
You can add customized activities to this section if you use the **Expose as a workflow action** setting in microflows. For more information see the [Expose as Workflow Action](/refguide9/microflow/#expose-as-workflow-action) section in *Microflow Properties*.
{{% /alert %}}

## User Tasks {#user-tasks}

[User task](/refguide9/user-task/) – a central element in a workflow that allows you to assign a task to a certain user or a group of users using filters or microflows. 

{{< figure src="/attachments/refguide9/modeling/application-logic/workflows/workflow-elements/user-task.png" alt="User Task" class="no-border" >}}

## System Actions {#system}

Elements in this category allow you to call a microflow or another workflow.

The elements of this category are described in the table below:

{{< expandable-table >}}

| Graphic                                                     | Element                           | Description                                                  |
| ----------------------------------------------------------- | --------------------------------- | ------------------------------------------------------------ |
| {{< figure src="/attachments/refguide9/modeling/application-logic/workflows/workflow-elements/call-microflow.png" alt="Call Microflow" class="no-border" >}} | [Call microflow](/refguide9/call-microflow/) | Calls a selected microflow. |
| {{< figure src="/attachments/refguide9/modeling/application-logic/workflows/workflow-elements/call-workflow.png" alt="Call Workflow" class="no-border" >}} | [Call workflow](/refguide9/call-workflow/) | Calls a selected workflow. |

{{< /expandable-table >}}
