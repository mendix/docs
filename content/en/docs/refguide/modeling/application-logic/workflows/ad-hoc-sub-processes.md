---
title: "Ad-Hoc Sub-Processes"
url: /refguide/workflow-ad-hoc-sub-processes/
weight: 20
description: "Describes ad-hoc sub-processes in Mendix workflows, including flows, the completion condition, activation from microflows, and runtime behavior."
---

{{% alert color="warning" %}}
Ad-hoc sub-processes are in public beta, available in Studio Pro 11.18 and above. For more information, see [Release Status](/releasenotes/release-status/).

To use them, enable the **Enable the ad-hoc sub-process in the workflow editor (public Beta)** option in the **Preferences** dialog box, as described in [Enabling Ad-Hoc Sub-Processes](#enable).
{{% /alert %}}

## Introduction

An ad-hoc sub-process is a sub-process whose activities can run in any order, as often as needed, or not at all. Activities that depend on each other can be connected with a sequence flow. When one completes, the next starts automatically. Such a chain of connected activities is called a flow. You start an activity by calling the [Activate ad-hoc sub-process activity](/refguide/activate-ad-hoc-sub-process-activity/) from a microflow.

{{< figure src="/attachments/refguide/modeling/application-logic/workflows/ad-hoc-sub-processes/ad-hoc-sub-process-example.png" alt="Ad-hoc sub-process example showing a Change request review workflow with four independent flows" >}}

### When to Use {#when-to-use}

Ad-hoc sub-processes are particularly useful in the following scenarios:

* **Case-based reviews** – A change request or approval process where the required reviews depend on the specifics of the case. A coordinator selects only the relevant review activities for each request, rather than running all possible reviews every time.
* **Investigations** – A claim or incident where the steps to take become clear only as the investigation progresses. A case worker can activate additional activities as new information emerges.
* **Checklists without a fixed order** – An onboarding or setup process where tasks can be completed in any order and not all tasks apply to every case.

### When Not to Use {#when-not-to-use}

* **All steps must always run** – If every branch must execute automatically and in parallel, use a parallel split instead.
* **Work starts from an event at any point in the workflow** – If activities must be triggered by an event, such as a notification or a timer, for as long as the workflow runs, use an [event sub-process](/refguide/workflow-event-sub-processes/) instead.
* **The workflow engine selects the path** – If the workflow should follow one path based on a data condition, use a decision instead.
* **Steps run in a fixed order** – If the order of execution is predetermined, a standard sequence flow is simpler and clearer.

### How Ad-Hoc Sub-Processes Work {#how-it-works}

When a workflow reaches an ad-hoc sub-process, no activity starts on its own. While the ad-hoc sub-process is in progress, activities can be [activated](#activate-activities) from a microflow by using the **Activate ad-hoc sub-process activity**. In a flow of connected activities, only the first activity can be activated. The activities after it are activated automatically when the workflow reaches them. Activities in different flows run in parallel. After a flow finishes, its first activity can be activated again.

The [completion condition](#completion-condition) is evaluated only when a flow finishes. The result determines what happens next:

* `true` – All activities that are still running in other flows are aborted, and the workflow continues with the next element.
* `false` – The sub-process waits for the next flow to finish.
* Empty or error – The ad-hoc sub-process and the workflow instance enter the **Failed** state. When the workflow instance is retried after the issue is resolved, the condition is evaluated again.

## Getting Started {#getting-started}

To use an ad-hoc sub-process in a workflow, do the following:

1. [Enable ad-hoc sub-processes](#enable) in the **Preferences** dialog box.
2. [Add an ad-hoc sub-process](#add-ad-hoc-sub-process) to the workflow.
3. [Add activities](#add-activities) to the ad-hoc sub-process, so that they can be activated in the app.
4. [Configure the completion condition](#completion-condition) that determines when the ad-hoc sub-process is complete.
5. [Activate activities](#activate-activities) by using the [Activate ad-hoc sub-process activity](/refguide/activate-ad-hoc-sub-process-activity/) in a microflow.

### Enabling Ad-Hoc Sub-Processes {#enable}

Ad-hoc sub-processes are disabled by default. To enable them, do the following:

1. In Studio Pro, open **Edit** > [Preferences](/refguide/preferences-dialog/#workflow).
2. Go to the **New features** tab.
3. Under **Workflow**, select **Enable the ad-hoc sub-process in the workflow editor (public Beta)**.

{{< figure src="/attachments/refguide/modeling/application-logic/workflows/ad-hoc-sub-processes/enable-in-preferences.png" alt="Preferences dialog showing the Enable the ad-hoc sub-process in the workflow editor option under Workflow" >}}

When the option is disabled and your model already contains ad-hoc sub-process elements, Studio Pro reports consistency errors:

* On an ad-hoc sub-process element: "The ad-hoc sub-process is a beta feature that is disabled. Enable it in Preferences > New features, or remove this ad-hoc sub-process."
* On an **Activate ad-hoc sub-process activity** action: "The ad-hoc sub-process is a beta feature that is disabled. Enable it in Preferences > New features, or remove this 'Activate ad-hoc sub-process activity' action."

### Adding an Ad-Hoc Sub-Process {#add-ad-hoc-sub-process}

To add an ad-hoc sub-process to a workflow, do one of the following:

* Select **Ad-hoc sub-process** from the **Sub-processes** section in the workflow **Toolbox** and drag it onto the canvas.
* Click the **+** button on the canvas and select **Ad-hoc sub-process** from the context menu.

The **Ad-hoc sub-process** element appears in the **Toolbox** and the **+** menu only when the beta feature is [enabled](#enable).

{{< figure src="/attachments/refguide/modeling/application-logic/workflows/ad-hoc-sub-processes/toolbox-drag-and-drop.png" alt="Toolbox showing the Ad-hoc sub-process element in the Sub-processes section" >}}

You can place an ad-hoc sub-process anywhere in a workflow, except inside another ad-hoc sub-process. For example:

* The main process path
* An event sub-process path
* A boundary event path
* A parallel split path

### Adding Activities {#add-activities}

To add an activity to an ad-hoc sub-process, drag it from the **Toolbox** onto the ad-hoc sub-process. Each activity dropped on the ad-hoc sub-process creates a new flow. To extend a flow, add activities after its first activity in the same way as in any other workflow path.

{{< figure src="/attachments/refguide/modeling/application-logic/workflows/ad-hoc-sub-processes/add-flow.png" alt="Drop zone on the ad-hoc sub-process for adding a new flow" >}}

A flow is removed automatically when it no longer contains any activities, or when only **Jump** activities remain in it.

#### Restrictions {#restrictions}

{{% alert color="warning" %}}
In this beta release, boundary events are not supported on the ad-hoc sub-process or on activities inside it.
{{% /alert %}}

Studio Pro prevents changes that break the following rules, or shows a consistency error:

* An ad-hoc sub-process cannot contain another ad-hoc sub-process, an [event sub-process](/refguide/workflow-event-sub-processes/), or an [end event](/refguide/end-event-in-workflows/).
* A flow cannot start with a **Jump** activity.
* A flow cannot end with a **Jump** activity or with an activity that has multiple outcomes.
* An outcome can end with a **Jump** activity, as long as at least one other outcome continues to another activity.

{{< figure src="/attachments/refguide/modeling/application-logic/workflows/ad-hoc-sub-processes/consistency-errors.png" alt="Errors pane showing a consistency error for an ad-hoc sub-process flow that ends with a Decision activity" >}}

The following example is supported: two of the three outcomes of the user task end with a **Jump** activity, and the third outcome continues to the next activity, which has a single outcome:

{{< figure src="/attachments/refguide/modeling/application-logic/workflows/ad-hoc-sub-processes/jump-supported.png" alt="Supported: a user task with three outcomes, where two outcomes end with a Jump activity and the Complete outcome continues to a Call microflow activity" >}}

The following example is not supported: all outcomes of the user task end with a **Jump** activity, so the workflow never continues past the user task, and Studio Pro reports a consistency error:

{{< figure src="/attachments/refguide/modeling/application-logic/workflows/ad-hoc-sub-processes/jump-not-supported.png" alt="Not supported: a user task with three outcomes that all end with a Jump activity, each marked with a consistency error" >}}

### Configuring the Completion Condition {#completion-condition}

The **Completion condition** is a required property of the ad-hoc sub-process. It is a Boolean expression that decides when the ad-hoc sub-process completes.

{{< figure src="/attachments/refguide/modeling/application-logic/workflows/ad-hoc-sub-processes/completion-condition.png" alt="Properties pane showing the Caption and Completion condition fields with an example expression" >}}

Inside the expression, you can reference `$WorkflowContext` and `$Workflow`. For example, in a Change request review workflow, the following expression completes the sub-process when the review is closed:

`$WorkflowContext/IsReviewClosed`

#### How the Condition Is Evaluated {#condition-evaluated}

The condition is evaluated each time a flow finishes:

* `true` – The ad-hoc sub-process completes, and all running activities are aborted, including open user tasks.
* `false` – The ad-hoc sub-process waits for the next flow to finish.

If the condition is always `false`, the ad-hoc sub-process can only end through an interrupting event or **Jump to**.

{{% alert color="warning" %}}
At least one activity must be activated and its flow must finish before the ad-hoc sub-process can complete, even if the condition is already `true`.
{{% /alert %}}

### Activating Activities {#activate-activities}

While the ad-hoc sub-process is in progress, activities can be activated at any time by using the [Activate ad-hoc sub-process activity](/refguide/activate-ad-hoc-sub-process-activity/) microflow activity. If activities are connected, only the first one can be selected. The others are activated automatically when the workflow reaches them.

Note the following:

* An activity can be activated again only after its flow finishes.
* If a flow starts with a timer event, a notification event, or a [Wait for notification](/refguide/wait-for-notification/) activity, the timer does not start, and no notifications are received until it is activated.

If an activity cannot be activated, for example because its flow is still running, the microflow activity returns `false`. The end user is not notified. To show a message, add a [Show message](/refguide/show-message/) activity for the `false` result. For all results, see the [Execution Behavior](/refguide/activate-ad-hoc-sub-process-activity/#execution-behavior) section in *Activate Ad-Hoc Sub-Process Activity*.

#### Creating a Microflow That Activates an Activity {#create-activation-microflow}

The following steps describe how to build a microflow that activates the first activity of a flow in an ad-hoc sub-process:

1. Create a microflow that gets the workflow instance (`System.Workflow`), either as a parameter or by retrieving it from the workflow context object with a [Retrieve workflows](/refguide/retrieve-workflows/) activity.
2. From the **Workflow Activities** section in the **Toolbox**, add an [Activate ad-hoc sub-process activity](/refguide/activate-ad-hoc-sub-process-activity/).
3. Set **Workflow object** to the `System.Workflow` object from step 1.
4. Set **Target** to the activity you want to activate. Only the first activity of a flow can be selected.
5. Use the `IsActivityActivated` output variable to handle the result, for example with a [Show message](/refguide/show-message/) activity if the activity could not be activated.

{{< figure src="/attachments/refguide/modeling/application-logic/workflows/ad-hoc-sub-processes/activate-microflow.png" alt="Microflow with an Activate ad-hoc sub-process activity that has a workflow object and the first activity of a flow as its target" >}}

#### Calling the Activation Microflow {#examples}

You can call the activation microflow from anywhere in your app, such as a button on a page, an event handler, or a scheduled event.

A common practice is an overview page, such as a change request overview page, with a button for each activity that can be activated. Each button calls an activation microflow and passes the change request as a parameter. Because the **Target** is set in the microflow, you need one microflow for each activity. These activities do not appear in a task inbox, so make sure that end users can find the overview page, for example from the navigation menu.

{{< figure src="/attachments/refguide/modeling/application-logic/workflows/ad-hoc-sub-processes/app-page-pattern.png" alt="Change request overview page with buttons that each call a microflow to activate an activity of the ad-hoc sub-process" >}}

In the change request example, the coordinator selects **Request Security Review** or **Request Legal Review** to start the reviews that are needed, and can return later to request more. When no more work is needed, the coordinator selects **Close Review**. This activates an activity that sets `IsReviewClosed` to `true`, so the ad-hoc sub-process completes and the workflow continues to **Decide on change request**.

You can also add activation buttons to a user task page in the same ad-hoc sub-process, for example a **Request Security Review** button on the legal review task page.

## Lifecycle {#lifecycle}

An ad-hoc sub-process is bound to the lifecycle of its parent workflow instance. The following table outlines how the completion condition, workflow operations, and system states affect an ad-hoc sub-process that is **In Progress**:

| Event or Operation | Effect on Ad-Hoc Sub-Process | System Behavior |
| --- | --- | --- |
| Completion Condition Is `true` | Completed | The activities that are still running in other flows are aborted, and the workflow moves to the next element. Activating an activity returns `false`. |
| Completion Condition Is `false` | In Progress | The sub-process waits for the next flow to end. Activities can still be activated. |
| Completion Condition Error | Failed | If the completion condition evaluates to an empty value or cannot be evaluated, the ad-hoc sub-process activity and the workflow enter the **Failed** state. Activating an activity returns `false`. When the workflow is retried, the completion condition is evaluated again. |
| Error Inside a Flow | Failed | The failed activity and the workflow enter the **Failed** state. The ad-hoc sub-process activity keeps waiting, and the other flows keep their current activities. When the workflow is retried, the flow continues from the failed activity. Activating the first activity of a flow that is not running returns `true`; the activity starts after **Retry**. |
| Error Outside the Ad-Hoc Sub-Process | Execution Halted | If an activity outside the ad-hoc sub-process fails, the workflow enters the **Failed** state. Activating an activity returns `true`, and the activity starts when the workflow is retried. |
| Abort Workflow | Aborted | The activities in all running flows are aborted. Activating an activity fails with an error. |
| Restart Workflow | Aborted and Replaced | The current ad-hoc sub-process instance and its running flows are aborted. When the workflow reaches the ad-hoc sub-process again, a new instance becomes **In Progress** with no active flows. |
| Pause Workflow | Execution Halted | Execution of the running flows halts. Activating an activity returns `true`, and the activity starts once the workflow is unpaused. |
| Workflow Incompatible | Execution Halted | Execution of the running flows halts because of a version conflict. Activating an activity returns `true`, and the activity starts once the conflict is resolved. |
| Interrupting Event Sub-Process Triggered | Aborted | The ad-hoc sub-process and the activities in its running flows are aborted. |
| Non-Interrupting Event Sub-Process Triggered | No Effect | The ad-hoc sub-process and its running flows continue. |

{{% alert color="info" %}}
A workflow instance remains **In Progress** while it waits at an ad-hoc sub-process. This is the case when no activity has been activated, when flows are still running, or when the completion condition is `false` after a flow has ended. The workflow continues only when the completion condition evaluates to `true` after a flow ends, or when the ad-hoc sub-process is aborted, for example by **Jump to** or an interrupting event sub-process.
{{% /alert %}}

## Jump Rules {#jump-rules}

Ad-hoc sub-processes have specific restrictions regarding the [Jump activity](/refguide/jump-activity/) and [Jump to](/refguide/jump-to/).

The following rules apply to the **Jump** activity in the workflow editor:

* A **Jump** activity inside a flow can only target activities in the same flow. You cannot jump into, out of, or between flows. For a jump between flows, Studio Pro reports: "It is not possible to jump between the flows of an 'Ad-hoc sub-process' activity." For a jump into or out of a flow, Studio Pro reports: "It is not possible to jump into or out of a Ad-hoc sub-process path."
* The ad-hoc sub-process itself is a valid jump target, like any other activity on its path.
* For where a **Jump** activity can be placed inside a flow, see [Restrictions](#restrictions).

The following rules apply when you use **Jump to** on a running workflow instance:

* For an activity inside a flow, you can jump to another activity in the same flow, or to **End of flow in {caption}**, where {caption} is the caption of the ad-hoc sub-process. Jumping to **End of flow in {caption}** ends that flow without evaluating the completion condition. The ad-hoc sub-process continues: other flows keep running, and activities can still be activated.
* You can jump away from the ad-hoc sub-process only when none of its flows has a running activity. This aborts the ad-hoc sub-process instance.
* You can jump to the ad-hoc sub-process from its path.
* If the completion condition failed, you can jump from the ad-hoc sub-process to itself, but only when none of its flows has a running activity. Unlike **Retry**, this does not evaluate the condition again. Instead, it resets the **Failed** state, and the ad-hoc sub-process continues.

{{< figure src="/attachments/refguide/modeling/application-logic/workflows/ad-hoc-sub-processes/jump-to-options.png" alt="Jump to page showing an activity inside a flow with the other activities of the flow and End of flow as jump targets" >}}

## Versioning {#versioning}

Ad-hoc sub-processes follow the rules in [Workflow Versioning and Conflict Mitigation](/refguide/workflow-versioning/). The following behavior is specific to ad-hoc sub-processes:

* **New activities** – If a new activity is the first activity of a flow, it can be activated right away in running workflow instances that are already at the ad-hoc sub-process.
* **Resolving conflicts** – If a workflow instance becomes **Incompatible** because of a change inside a flow, you can also use [Jump to](/refguide/jump-to/) to move the activity to **End of flow in {caption}**, where {caption} is the caption of the ad-hoc sub-process.
* **Changed completion condition** – The new condition is used the next time a flow finishes.

## Domain Model Structure {#domain-model}

Ad-hoc sub-processes use the same system entities as event sub-processes. For a description of these entities, see the [WorkflowSubProcessDefinition](/refguide/workflow-event-sub-processes/#workflowsubprocessdefinition) and [WorkflowSubProcess](/refguide/workflow-event-sub-processes/#workflowsubprocess) sections in *Event Sub-Processes*.

A `WorkflowSubProcess` object for an ad-hoc sub-process is created when the workflow reaches the ad-hoc sub-process, before any activity is activated. The activities in its flows are linked to this object.

{{< figure src="/attachments/refguide/modeling/application-logic/workflows/ad-hoc-sub-processes/domain-model/workflow-sub-process.png" alt="System module domain model showing the WorkflowSubProcess entity with the SubProcessType attribute" class="no-border" >}}

The following System module elements support ad-hoc sub-processes:

| Element | Type | Description |
| --- | --- | --- |
| `WorkflowSubProcessType` | Enumeration | The kind of sub-process. Values: `Event` (event sub-process) and `AdHoc` (ad-hoc sub-process). |
| `WorkflowSubProcess.SubProcessType` | Attribute (`WorkflowSubProcessType`) | The kind of the sub-process instance. The default value is `Event`. |
| `WorkflowActivityRecord.OwnedSubProcessKey` | Attribute (String) | The key of the sub-process instance that the activity owns. |
| `WorkflowActivityType` | Enumeration values | `AdHocSubProcess` for the ad-hoc sub-process activity, and `EndOfPath` for the end of a flow in an ad-hoc sub-process. |

In the activity records of [workflow events](/refguide/workflow-events/), the record of the ad-hoc sub-process activity has the `AdHocSubProcess` activity type, and its `OwnedSubProcessKey` holds the key of the sub-process instance that the activities in its flows belong to.

The [Retrieve workflow activity records](/refguide/retrieve-workflow-activity-records/) activity builds the timeline as follows:

* The ad-hoc sub-process activity itself has no activity record. Only the activities in its flows have records.
* The first activity of a flow has no previous activity.
* The activity after the ad-hoc sub-process has the activity before the ad-hoc sub-process as its previous activity.

## Read More

* [Activate Ad-Hoc Sub-Process Activity](/refguide/activate-ad-hoc-sub-process-activity/)
* [Event Sub-Processes](/refguide/workflow-event-sub-processes/)
* [Workflow Versioning and Conflict Mitigation](/refguide/workflow-versioning/)
* [Jump Activity](/refguide/jump-activity/)
* [Jump To](/refguide/jump-to/)
* [Workflow Events](/refguide/workflow-events/)
* [Retrieve Workflow Activity Records](/refguide/retrieve-workflow-activity-records/)
