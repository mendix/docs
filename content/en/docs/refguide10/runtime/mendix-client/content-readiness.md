---
title: "Marketplace Component React Status"
url: /refguide10/mendix-client/marketplace-react-status/
description: "Describes Mendix's React client."
weight: 20
---

## Introduction

The Mendix Marketplace has several reusable widgets and modules created by Mendix, as well other made by our partners and community. Not all content found in the Mendix Marketplace is ready for the [React version of the Mendix Client](/releasenotes/studio-pro/10.7/#react-client) yet, including platform-supported content provided by Mendix. This guide will help you understand which of the popular widgets and modules are ready for the [React client](/refguide10/mendix-client/react/) and which are not.

If the Marketplace component you are interested in is not included on this list, add it to your application with the React client enabled, see if consistency errors arise, and troubleshoot them.

## Marketplace Component Status Table

The following table shows which of the more popular platform-supported Marketplace components are ready for the React client ({{< icon name="checkmark-circle-filled" color="green" >}}) or not ({{< icon name="remove-circle-filled" color="red" >}}). We will continuously update this table as we improve the compatibility of our Marketplace components.

{{< expandable-table >}}

| Marketplace Component | React Client Ready | Alternative |
| --- | --- | --- |
| [Administration Module](https://marketplace.mendix.com/link/component/23513) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [AnyChart](https://marketplace.mendix.com/link/component/106517) | {{< icon name="remove-circle-filled" color="red" >}} | AnyChart is deprecated and will not be made React compatible. Use CustomChart from [Charts](https://marketplace.mendix.com/link/component/105695) instead. |
| [Atlas Core](https://marketplace.mendix.com/link/component/117187) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [Atlas Native Content](https://marketplace.mendix.com/link/component/117175) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [Atlas Web Content](https://marketplace.mendix.com/link/component/117183) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [Audittrail](https://marketplace.mendix.com/link/component/138) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [AWS Authentication Connector](https://marketplace.mendix.com/link/component/120333) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [Community Commons](https://marketplace.mendix.com/link/component/170) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [Data Widgets](https://marketplace.mendix.com/link/component/116540) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [Database Connector](https://marketplace.mendix.com/link/component/2888) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [DatabaseReplication](https://marketplace.mendix.com/link/component/160) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [Deep Link Module](https://marketplace.mendix.com/link/component/43) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [Email Connector](https://marketplace.mendix.com/link/component/120739) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [Encryption](https://marketplace.mendix.com/link/component/1011) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [Excel Exporter](https://marketplace.mendix.com/link/component/726) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [Excel Importer](https://marketplace.mendix.com/link/component/72) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [Forgot Password Module](https://marketplace.mendix.com/link/component/1296) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [Image Crop](https://marketplace.mendix.com/link/component/254) | {{< icon name="remove-circle-filled" color="red" >}} | |
| [LDAP](https://marketplace.mendix.com/link/component/210270) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [Mendix Application Performance Diagnostics](https://marketplace.mendix.com/link/component/6127) | {{< icon name="remove-circle-filled" color="red" >}} | |
| [MendixSSO](https://marketplace.mendix.com/link/component/111349) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [Mx Model Reflection](https://marketplace.mendix.com/link/component/69) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [Nanoflow Commons](https://marketplace.mendix.com/link/component/109515) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [Native Mobile Resources](https://marketplace.mendix.com/link/component/109513) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [ObjectHandling](https://marketplace.mendix.com/link/component/37114) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [OData Connector for SAP solutions](https://marketplace.mendix.com/link/component/74525) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [OIDC Provider](https://marketplace.mendix.com/link/component/244687) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [OIDC SSO](https://marketplace.mendix.com/link/component/120371) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [Push Notifications Connector](https://marketplace.mendix.com/link/component/3003) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [SAML](https://marketplace.mendix.com/link/component/1174) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [SCIM](https://marketplace.mendix.com/link/component/229630) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [UnitTesting](https://marketplace.mendix.com/link/component/390) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [UserCommons](https://marketplace.mendix.com/link/component/223053) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [Web Actions](https://marketplace.mendix.com/link/component/114337) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [Workflow Commons](https://marketplace.mendix.com/link/component/117066) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [XSUAA Connector for SAP Cloud Platform](https://marketplace.mendix.com/link/component/78091) | {{< icon name="remove-circle-filled" color="red" >}} | |
| [AWS Authentication Connector](https://marketplace.mendix.com/link/component/120333) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [Amazon Bedrock Connector](https://marketplace.mendix.com/link/component/215042) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [OpenAI Connector](https://marketplace.mendix.com/link/component/220472) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [GenAI For Mendix](https://marketplace.mendix.com/link/component/227931) | {{< icon name="checkmark-circle-filled" color="green" >}} | |
| [PgVector Knowledge Base](https://marketplace.mendix.com/link/component/225063) | {{< icon name="checkmark-circle-filled" color="green" >}} | |

{{< /expandable-table >}}
