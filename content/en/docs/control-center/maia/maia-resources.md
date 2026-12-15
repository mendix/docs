---
title: "Maia Resources"
url: /control-center/maia-resources/
description: "Describes how to provision and deprovision Maia Resources using self-service."
weight: 20
---

## Introduction

The Maia **Resources** page allows you to increase the capacity of Maia Units for using Maia Make in Studio Pro. From here, you can provision, upgrade, downgrade, and deprovision Maia Units and manage the resources for Maia Make for your company. For more information on Maia Make’s capabilities, see [Mendix AI Assistance (Maia)](/refguide/mendix-ai-assistance/).

{{% alert color="info" %}}
Maia Units are only required for Maia Make. Other Maia features (for example, Maia Spec) do not require Maia Units.
{{% /alert %}}

## Prerequisites

1. Sufficient token entitlements – The user should have an adequate number of available Mendix Cloud Tokens to allocate for Maia Unit provisioning.
2. Valid subscription plan – The user's Mendix subscription must be based on the FY21 price list or newer. Older subscription plans are not eligible for provisioning.
3. Single account ownership – The user must have a single account. Owning multiple accounts is not supported for Maia Unit provisioning.
4. Enterprise platform subscription – The user must have a single active enterprise platform subscription.

## Overview of Maia Units

The overview page provides a centralized view of all Maia Units currently provisioned for your company.

* Type – The type of resource, which can be either **Free** or **Provisioned**.
* Cloud Tokens – The number of Cloud Tokens used.
* Capacity (Maia Units) – The number of Maia Units per month your organization can use.
* State – Whether the resource is active, or ready to be downgraded or deprovisioned.

{{< figure src="/attachments/control-center/maia/maia-resources-overview.png" alt="" >}}

## Monthly Consumption {#consumption}

The **Monthly Consumption** section displays your company’s Maia Unit usage for the current monthly cycle. It includes:

* The percentage of units used
* The number of units consumed
* The number of remaining units
* The date your monthly consumption resets

For more information on how to manage your company's monthly consumption, see [Maia Consumption](/control-center/maia-consumption/).

## Increasing Your Maia Units Capacity {#increase-maia-units}

1. Make sure you have Cloud Tokens available.    
    Cloud Tokens are purchased through your Mendix subscription. If your organization already has Cloud Tokens allocated to other services, you can reassign them. Check your available balance in the Control Center. If you need to purchase more, contact your Technical Account Manager, Specialized Account Executive, or Partner Contact.
2. Convert Cloud Tokens to Maia Units.    
    In the Control Center, go to the **Resources** page and select **Provision Resource**. Choose how many Cloud Tokens to allocate. Each Cloud Token gives you 100 Maia Units per month.
3. Use Maia in Studio Pro.    
    Your new capacity is active immediately. Studio Pro unblocks and Maia Make becomes available again.

### Key Considerations

* Monthly cycle – Your Maia Units reset each month. Unused units do not roll over.
* Upgrades – Upgrades take effect immediately. Downgrades and cancellations take effect at the end of the current month; you keep access until then.
* Free allowance – Every Mendix account includes a base allocation each month before any Cloud Tokens are needed.

## Provisioning Maia Units {#provisioning-maia-units}

You can provision any Maia resources directly within the Control Center using the self-service capability. To do this, select **Provision Resource**. 

This allows you to select how many Cloud Tokens to use to provision Maia Units. Every Cloud Token provisions 100 Maia Units per month.

{{< figure src="/attachments/control-center/maia/provision-resources.png" alt="" >}}

Click **Provision** to select an amount of Cloud Tokens. A dialog box displays the Maia Units capacity that will be added. Clicking **Provision** again completes the process. You are taken back to the **Maia Resources** page where the newly provisioned Maia Units appear in the list.

{{< figure src="/attachments/control-center/maia/resource-summary.png" alt="" width="300" >}}

## Upgrading Maia Units {#upgrading-maia-units}

To upgrade your provisioned Maia Units, select a plan of type **Provisioned** from your resources overview and click **Edit Resource**. This opens the page of your current resource, showing the amount of allotted Cloud Tokens. Increase the amount of Cloud Tokens to upgrade your provisioned Maia Units, then click **Save Changes**. Upgrades take effect immediately.

{{< figure src="/attachments/control-center/maia/edit-resource.png" alt="" >}}

## Downgrading Maia Units {#downgrading-maia-units}

To downgrade your amount of provisioned Maia Units, select a plan of type **Provisioned** from your resources overview and click **Edit Resource**. This opens the page for your current resource, showing the amount of allotted Cloud Tokens. Decrease the amount of Cloud Tokens to downgrade your provisioned Maia Units, then click **Save Changes** to confirm.

{{% alert color="info" %}}
Your subscription plan operates on a monthly bundle cycle. When you downgrade, the new plan takes effect at the start of the new month. Until that date, you can still use the resource, and the status in the overview reads **Plan Downgrade Scheduled**.
{{% /alert %}}

## Deprovisioning Maia Units {#deprovisioning-maia-units}

To deprovision, select a plan of type **Provisioned** from your resources overview and click **Deprovision**. A confirmation pop-up window appears. Click **Deprovision** to confirm.

{{% alert color="info" %}}
Your subscription plan operates on a monthly bundle cycle. When you deprovision a resource, the deprovisioning takes effect at the end of the current subscription month. Until that date, you can still use the resource and the status in the overview reads **Plan Deprovision Scheduled**.
{{% /alert %}}

## Estimating Your Maia Units Needs {#estimating-maia-units}

The number of Maia Units a prompt consumes depends on the task you ask Maia to perform. Small, focused changes consume few units. Tasks that involve multiple steps, such as running and validating your app, consume more.

The table below shows how many Maia Units some example prompts currently consume. Use these examples as a reference when you estimate how many Maia Units your organization needs each month.

{{< expandable-table >}}

| Example Prompt | Maia Units |
| --- | --- |
| Generate an order entity | 4 |
| Create a plan for an order management system for an electric vehicle company | 30 |
| Generate overview pages for the order entity | 42 |
| Create a delete microflow for the orders entity | 50 |
| Run and validate my app | 90 |

{{< /expandable-table >}}

{{% alert color="info" %}}
These values are indicative. Actual consumption varies with the size and complexity of your app, how specific your prompt is, and how much follow-up is needed in the conversation. To see your company's actual usage, see the [Monthly Consumption](#consumption) section.
{{% /alert %}}

## Audit Logs

Audit logging provides a reliable record of company administrator changes and other relevant user interactions performed within the Maia Resources application.
