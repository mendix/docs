---
title: "Findings Tab"
linktitle: "Findings Tab"
url: /control-center/findings-tab/
description: "Describes the Findings tab on the Software Composition page of the Mendix Control Center."
weight: 4
---

## Introduction

The **Findings** tab lists the unique findings across the connected deployments in your app landscape, and shows how many apps are affected by each finding.

## Findings List

The following options are available above the list of findings:

* A filter to display findings by finding type.
* A filter to display findings by severity.
* A filter to display findings by status. By default, **Active** findings are shown. You can change the filter to show **Fixed** findings.

The findings list contains the following information:

* **Component** – The name of the component.
* **Version** – The version of the component.
* **Finding type** – The type of finding, which can be **Outdated**, **Deprecated**, or **Vulnerable**.
* **Severity** – The severity level of the finding.
* **Apps affected** – The number of apps affected by the finding.
* **First seen** – The date when the finding was first registered.
* **View details** – A link that opens the details of a finding.

## Finding Details

When you click **View Details** for a finding, the following information is displayed:

* **Finding Details** – This includes the following details:

    * **Severity** – The severity of the finding.
    * **Age** – The number of days that the finding has been applicable.
    * **First detected on** – The date when the finding was first detected.
    * Finding-specific details, which depend on the type of finding. For example, for vulnerabilities, the page displays the CVE ID, the CVSS 3.1 score, the CVSS 4.0 score, a description of the vulnerability, and remediation actions.

* **Component Details** – This includes the following details:

    * **Current version** – The version of the component affected by this finding.
    * **Type** – The type of the component affected by this finding.
    * **Publisher** – The entity that published the component affected by this finding.

* **Affected Apps** – This includes the following details for each affected app:

    * **App name** – The name of the app.
    * **Environment** – The name of the environment where the app is running.
    * **Target cloud** – The type of cloud where the deployment package is deployed.
    * **First detected** – The date when the finding was first detected in the app.
    * **Last checked** – The date when the app was last checked for the finding.
    * **View findings** – This link opens a page displaying the findings, component usage, and policy status of the app.

When a team fixes a finding for an app, the fixed date of that app is set. When all affected apps have been fixed, the status of the finding changes to **Fixed**.
