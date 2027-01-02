---
title: "Workflow Elements"
url: /refguide/workflow-elements/
weight: 10
---

## Introduction

A workflow is composed of elements that you can drag on a path from the **Toolbox** or that you can see in the working area of the editor. Below is a categorized overview of all elements. The following categories are used:

* [Parameters](#parameters)
* [General](#general)
* [User tasks](#user-tasks)
* [Events](#events)
* [System actions](#system)
* [Sub-processes](#sub-processes)

## Workflow Parameters {#parameters}

A [workflow parameter](/refguide/workflow-parameters/) is input data for your workflow. The **WorkflowContext** parameter is a business-related data that travels through the workflow:
{{< figure src="/attachments/refguide/modeling/application-logic/workflows/workflow-elements/workflow-context.png" alt="Workflow Context Example" max-width=50% class="no-border" >}}

## General {#general}

Elements in the general category help you control the workflow path, for example, add parallel paths or end them. 

The elements of this category are described in the table below:

{{< expandable-table >}}

| Graphic                                                     | Element                           | Description                                                  |
| ----------------------------------------------------------- | --------------------------------- | ------------------------------------------------------------ |
| {{< figure src="/attachments/refguide/modeling/application-logic/workflows/workflow-elements/start-event.png" alt="Start Event" class="no-border" >}} | Start event                    | The starting point of a workflow. Workflows are triggered either by the [Call workflow](/refguide/on-click-event/#call-workflow) on-click event on pages or by the [Call workflow](/refguide/workflow-call/) activity in microflows. <br />Click the start event to open [workflow properties](/refguide/workflow-properties/). |
| {{< figure src="/attachments/refguide/modeling/application-logic/workflows/workflow-elements/annotation.png" alt="Annotation" class="no-border" >}} | Annotation | Allows you to put comments to a flow. For example, you can add a comment for your team that one of the user tasks needs to be changed later. <br />You can add annotations to the workflow or to individual activities. To add the annotation to the workflow, drag and drop the annotation in the editor's working area. To add the annotation to the activity, drag and drop it inside the activity. |
| {{< figure src="/attachments/refguide/modeling/application-logic/workflows/workflow-elements/decision.png" alt="Decision" class="no-border" >}} | [Decision](/refguide/decision-in-workflows/) | Allows you to make a choice based on a condition and follows one and only one of the outgoing paths. |
| {{< figure src="/attachments/refguide/modeling/application-logic/workflows/workflow-elements/parallel-split.png" alt="Parallel Split" class="no-border" >}} | [Parallel split](/refguide/parallel-split/) | Allows you to create parallel paths that execute activities concurrently. By default, two paths are added. |
| {{< figure src="/attachments/refguide/modeling/application-logic/workflows/workflow-elements/jump.png" alt="Jump Activity" class="no-border" >}} | [Jump](/refguide/jump-activity/)             | Allows you to jump to other activities in the workflow.      |
| {{< figure src="/attachments/refguide/modeling/application-logic/workflows/workflow-elements/wait-for-notification.png" alt="Wait for notification activity" class="no-border" >}} | [Wait for notification](/refguide/wait-for-notification/)             | Allows you to suspend a workflow’s execution until the workflow is notified.      | 
| {{< figure src="/attachments/refguide/modeling/application-logic/workflows/workflow-elements/end-event.png" alt="End event" >}} | [End event](/refguide/end-event-in-workflows/)           | Ends the path of the workflow.                                |

{{< /expandable-table >}}

{{% alert color="info" %}}
You can add customized activities to this section if you use the **Expose as a workflow action** setting in microflows. For more information see the [Expose as Workflow Action](/refguide/microflow/#expose-as-workflow-action) section in *Microflow Properties*.
{{% /alert %}}

## User Tasks {#user-tasks}

Elements in this category allow you to assign certain tasks to users.

The elements of this category are described in the table below:

{{< expandable-table >}}

| Graphic                                                     | Element                           | Description                                                  |
| ----------------------------------------------------------- | --------------------------------- | ------------------------------------------------------------ |
| {{< figure src="/attachments/refguide/modeling/application-logic/workflows/workflow-elements/user-task.png" width="50px" alt="User Task" class="no-border" >}} | [User task](/refguide/user-task/) | Allows you to assign a task to a certain user or a group of users using filters or microflows. |
| {{< figure src="/attachments/refguide/modeling/application-logic/workflows/workflow-elements/multi-user-task.png" width="50px" alt="Multi-user task" class="no-border" >}} | [Multi-user task](/refguide/multi-user-task/) | Allows you assign a task to multiple users. Each user performs the same task. The outcomes from all individual tasks will be aggregated into a single multi-user task outcome based on the [completion condition](/refguide/multi-user-task/#completion-condition). |
| {{< figure src="/attachments/refguide/modeling/application-logic/workflows/workflow-elements/ai-agent-task.png" width="50px" alt="AI agent task" >}} | [AI agent task](/refguide/ai-agent-task/) | Allows you to call an [AI agent](/refguide/ai-agent-task/#ai-agents) to complete a task such as classification, summarization, or content generation. |

{{< /expandable-table >}}

## Events {#events}

The elements of this category are described in the table below:

{{< expandable-table >}}

| Graphic                                                     | Element                           | Description                                                                                                                                                                                                                                        |
| ----------------------------------------------------------- | --------------------------------- |----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| {{< figure src="/attachments/refguide/modeling/application-logic/workflows/workflow-elements/timer.png" width="50px" alt="timer activity" class="no-border" >}} | [Timer](/refguide/timer/)             | Allows you to configure a certain duration or a specific date and time in a workflow. It can be used as a standalone event on a workflow path or as a [Boundary Event](/refguide/workflow-boundary-events/) attached to another workflow activity. |
| {{< figure src="/attachments/refguide/modeling/application-logic/workflows/workflow-elements/notification.png" width="50px" alt="notification event" class="no-border" >}} | [Notification](/refguide/notification/)             | Allows you to suspend a workflow path until the workflow is notified. It can be used as a standalone event on a workflow path or as a [Boundary Event](/refguide/workflow-boundary-events/) attached to another workflow activity.                 |

{{< /expandable-table >}}

## System Actions {#system}

Elements in this category allow you to call a microflow or another workflow.

The elements of this category are described in the table below:

{{< expandable-table >}}

| Graphic                                                     | Element                           | Description                                                  |
| ----------------------------------------------------------- | --------------------------------- | ------------------------------------------------------------ |
| {{< figure src="/attachments/refguide/modeling/application-logic/workflows/workflow-elements/call-microflow.png" alt="Call Microflow" class="no-border" >}} | [Call microflow](/refguide/call-microflow/) | Calls a selected microflow. |
| {{< figure src="/attachments/refguide/modeling/application-logic/workflows/workflow-elements/call-workflow.png" alt="Call Workflow" class="no-border" >}} | [Call workflow](/refguide/call-workflow/) | Calls a selected workflow. |

{{< /expandable-table >}}

## Sub-Processes {#sub-processes}

The elements of this category are described in the table below:

{{< expandable-table >}}

| Graphic                                                                                                                                                           | Element                                       | Description                                                 |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------| ----------------------------------------------------------- |
| {{< figure src="/attachments/refguide/modeling/application-logic/workflows/workflow-elements/event-sub-process.png" alt="Event Sub-process" class="no-border" >}} | [Event sub-process](/refguide/workflow-event-sub-processes/) | Allows you to define a separate execution flow inside a workflow that is triggered by a specific event and can run independently from the main process flow. |
| {{< figure src="/attachments/refguide/modeling/application-logic/workflows/workflow-elements/ad-hoc-sub-process.png" alt="Ad-hoc sub-process" class="no-border" >}} | [Ad-hoc sub-process](/refguide/workflow-ad-hoc-sub-processes/) (beta) | Allows you to define activities that can run in any order, as often as needed, or not at all. |

{{< /expandable-table >}}
