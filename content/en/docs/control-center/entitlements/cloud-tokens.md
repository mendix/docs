---
title: "Cloud Tokens"
url: /control-center/cloud-tokens/
description: "Describes the Cloud Tokens page in the Mendix Control Center."
weight: 20
no_list: false 

#This page contains the Cloud Tokens equivalence of all Cloud Resource Packs. It is referenced in the legal documentation and in the Order Forms that customers sign. Any changes to this page must be validated by Peter Koemans and Satyam Singh.
---

## Introduction

The **Cloud Tokens** page displays your company's Mendix Cloud Token balance: the number of available, consumed, and total Tokens. The page also includes a list of transactions that use Mendix Cloud Tokens. 

## Cloud Token Details

These are the details available for each transaction that uses Mendix Cloud Tokens:

* **Date** – The date when the transaction took place.
* **App** – The app that triggered the transaction.
* **Transaction** – The type of transaction.
* **Cloud Resource Pack** – The Cloud Resource Pack that corresponds to the transaction. For more information, refer to [Cloud Resource Packs](#crps).
* **Cloud Tokens** – The number of Mendix Cloud Tokens consumed by the transaction.
* **Tokens Remaining** – The number of Mendix Cloud Tokens remaining after the transaction was completed.

## Mendix Cloud Tokens {#cloud-tokens}

Mendix Cloud Tokens are a type of Token that can be used within the Mendix Platform to consume Cloud Resources, such as  [Cloud Resource Packs](/developerportal/deploy/mendix-cloud-deploy/#resource-pack) (CRPs), for your Mendix Cloud deployments. The contractual definitions of Tokens and Mendix Cloud Tokens can be found on our [Order Form Definitions](https://www.mendix.com/legal/platform-usage/order-form-definitions/#section-9) page.

## Cloud Resource Packs {#crps}

{{% alert color="info" %}}
For the technical details of each Cloud Resource Pack (CRP), refer to the [Cloud Resource Packs](/developerportal/deploy/mendix-cloud-deploy/#resource-pack) section of *Mendix Cloud*.
{{% /alert %}}

All your current CRPs are converted to their equivalent Mendix Cloud Tokens and aggregated with any other Mendix Cloud Tokens. You can then use these to provision Cloud resources of any type and size, as specified in your contracts. 

You can see available and used Mendix Cloud Tokens on the **Entitlements** page. If you cannot, contact your Technical Account Manager, Specialized Account Executive, or Partner Contact.

These tables show how many Mendix Cloud Tokens each CRP requires:

{{< expandable-table >}}

| Standard Resource Packs | Mendix Cloud Tokens |
| --- | --: |
| XS21 | 10 |
| S21 | 20 |
| M21 | 40 |
| L21 | 80 |
| XL21 | 160 |
| XXL21 | 320 |
| XXXL21 | 640 |
| XXXXL21 | 1280 |
| XXXXL-5XLDB | 2240 |

{{< /expandable-table >}}

{{< expandable-table >}}

| Premium Resource Packs | Mendix Cloud Tokens |
| --- | --- |
| S21 | 30 |
| M21 | 60 |
| L21 | 120 |
| XL21 | 240 |
| XXL21 | 480 |
| XXXL21 | 960 |
| XXXXL21 | 1920 |
| XXXXL-5XLDB | 3360 |

{{< /expandable-table >}}

{{< expandable-table >}}

| Premium Plus Resource Packs | Mendix Cloud Tokens |
| --- | --: |
| XL21 | 400 |
| XXL21 | 800 |
| XXXL21 | 1600 |
| XXXXL21 | 3200 |
| XXXXL-5XLDB | 5600 |

{{< /expandable-table >}}

{{< expandable-table >}}

| Legacy Resource Packs | Mendix Cloud Tokens |
| --- | --: |
| XS20 | 10 |
| S20 | 20 |
| M20 | 40 |
| L20 | 80 |
| XL20 | 160 |
| XXL20 | 320 |
| Strato | 12 |
| Meso | 47 |
| Iono | 67 |
| Magneto | 147 |
| S | 8 |
| M | 16 |
| L | 37 |
| XL | 73 |
| XXL | 167 |
| XXXL | 640 |

{{< /expandable-table >}}

{{% alert color="info" %}} 

* You can no longer purchase legacy CRPs. You can now only purchase and provision Standard, Premium, and Premium Plus CRPs. Any legacy CRPs that you have already purchased will be converted into Mendix Cloud Tokens if they are deprovisioned. This will use the rate specified in the previous tables, and the Mendix Cloud Tokens will be added to your Token pool.
* Self-service cloud consumption capabilities are exclusively available for Standard, Premium, and Premium Plus CRPs. If you are using a legacy CRP in combination with fallback, you may experience consumption inaccuracies in the self-service tool. For access to the latest capabilities, Mendix recommends contacting your Technical Account Manager, Specialized Account Executive, or Partner Contact to transition to a Standard, Premium, or Premium Plus CRP.

{{% /alert %}}

## GenAI Resource Packs {#grps}

GenAI Resource Packs provide turn-key access to Generative AI technology, delivered through Mendix Cloud. For text generation and embeddings resources, one Mendix Cloud Token equals 100 GenAI Units. You choose any Cloud Token amount when provisioning a resource. There are no fixed plan sizes. For technical details, GenAI Unit exchange rates, and model pricing, see [Mendix Cloud GenAI Resource Packs](/agents/mx-cloud-genai/resource-packs/).

{{< expandable-table >}}

| GenAI Knowledge Base Resource Packs | Mendix Cloud Tokens |
| --- | -- |
| Standard | 48 |

{{< /expandable-table >}}

## Maia Units {#maia-units}

Maia Units allow you to use Maia Make in Studio Pro and are managed through [Maia Resources](/control-center/maia-resources/). Admins can provision, upgrade, downgrade, and deprovision Maia Units for their company. For technical details, see [Maia Resources](/control-center/maia-resources/).

{{< expandable-table >}}

| Maia Units per Month | Mendix Cloud Tokens |
| --- | --: |
| 100 | 1 |

{{< /expandable-table >}}

## Key Takeaways

* Mendix Cloud Tokens are a specific type of Token used to access Cloud Resources in the Mendix Platform.
* The number of Mendix Cloud Tokens required depends on the CRP you want.
* You buy Tokens in advance, and can use them to obtain CRPs.
* If you no longer need those resources, you can reuse the Token to obtain other CRPs, or keep it to be used later.
* Mendix Cloud Tokens expire on the end date of their associated contract. To ensure continued access, please renew your contract before it expires.
* Mendix Cloud Token balances might be incorrect if you still use a legacy CRP with fallback.
