---
title: "Mendix Cloud Release Notes"
linktitle: "Mendix Cloud"
url: /releasenotes/developer-portal/mendix-cloud/
weight: 10
description: "Release notes for deployment to Mendix Cloud"
aliases:
    - /releasenotes/developer-portal/mendix-cloud/2026/
---

These release notes cover changes to deployment to [Mendix Cloud](/developerportal/deploy/mendix-cloud-deploy/). There are separate release notes for other deployment targets; for more information, refer to the [Deployment](/releasenotes/developer-portal/deployment/) release notes.

Mendix Cloud deployments are also dependent on the latest version of the [Mendix Cloud Foundry Buildpack](https://github.com/mendix/cf-mendix-buildpack). The [Mendix Cloud Foundry Buildpack release notes](https://github.com/mendix/cf-mendix-buildpack/releases) are published separately, as other deployment targets are also dependent on the buildpack.

For information on the current status of deployment to Mendix Cloud and any planned releases, refer to [Mendix Status](https://status.mendix.com/).

## December 2026

### December 17, 2026

#### Improvements

* [Metrics](/developerportal/operate/metrics/) now has a **Filters** option. From the **Time Range** filter, you can select **Specific Date/Time** to enter an exact time range for the graphs. Shorter periods, such as the last hour, are also available.

## November 2026

### November 29, 2026

#### New Features

* [Custom domains](/developerportal/deploy/custom-domains/) now support Elliptic Curve Digital Signature Algorithm (ECDSA) certificates, which allow you to use the `TLS_ECDHE_ECDSA_*` cipher suites in the Mendix Cloud Transport Layer Security (TLS) configuration (#169326, #288664).

### November 25, 2026

#### New Features

* Maia Operate Status Summary and Root Cause Analysis is now available in Public Beta on the **Environments** page. It extends AI Log Summary with additional data sources, such as metrics, alerts, and platform events. You can ask the Maia Operate assistant for a plain-language summary of an environment's health, or run a root cause analysis on your environment. For more information, refer to [Status Summary and Root Cause Analysis](/developerportal/maia-operate/status-summary-root-cause-analysis/).

#### Improvements

* AI Log Summary has been extended to Maia Operate Status Summary and Root Cause Analysis.

### November 19, 2026

#### Fixes

* We have fixed an issue that caused build packages to fail when triggered via the API using PAT authentication.

    {{% alert color="info" %}} You need to regenerate your PATs with the additional scope specified in the [Build API](/apidocs-mxsdk/apidocs/build-api/#authenticating-with-pat) documentation.
    {{% /alert %}}

### November 1, 2026

#### New Features

* Technical Contacts can now reclaim database disk space used by table bloat without contacting Support. For more information, refer to [Repacking Your Database in Mendix Cloud](/developerportal/deploy/repack-database/).

#### Fixes

* Fixed an issue where activity logs were not generated when a custom domain was created for an environment (Ticket #290051).

## October 2026

### October 18, 2026

#### New Features

* The [Deploy API v1](/apidocs-mxsdk/apidocs/deploy-api/), [Deploy API v2](/apidocs-mxsdk/apidocs/deploy-api-2/), [Build API](/apidocs-mxsdk/apidocs/build-api/), and [Backups API v2](/apidocs-mxsdk/apidocs/backups-api/) now support authentication with personal access tokens (PATs), in addition to API keys.

#### Fixes

* We fixed an issue where failed deployments were incorrectly logged as successful. Failed deployments are now logged correctly, and a notification banner informs users when a deployment fails. (Tickets #287659, #289294)
* We fixed an issue with backups in sandbox apps that was caused by a missing environment display name. (Ticket #287851)

#### Deprecations

* API keys are now deprecated, and support ends on February 1, 2027 for [Deploy API v1](/apidocs-mxsdk/apidocs/deploy-api/), [Deploy API v2](/apidocs-mxsdk/apidocs/deploy-api-2/), [Build API](/apidocs-mxsdk/apidocs/build-api/), and [Backups API v2](/apidocs-mxsdk/apidocs/backups-api/). To keep using these APIs, [migrate to PATs](/apidocs-mxsdk/apidocs/deploy-api/#migrate-to-pat).

### October 15, 2026

#### New Features

* The **Logs** page now has a [Dashboard](/developerportal/operate/logs/#dashboard) tab that gives an overview of your app's log activity for up to the last seven days, including the most frequent error and warning messages, endpoints with the highest error rate, dependency failures, and security markers. The archived logs and the live log are now on the **Log Files** tab, and the activity log is on the **Activity** tab.

### October 8, 2026

#### Improvements

* We have added three new columns to the component list on the **Components** tab of [Software Composition](/developerportal/deploy/software-composition/#component-list): **Company Approved**, **Deprecated**, and **React/Dojo**.

### October 5, 2026

#### New Features

* [OpenTelemetry integration](/developerportal/operate/opentelemetry/) now supports HTTP access logs through the OpenTelemetry Collector.

## August 2026

### August 31, 2026

#### New Features

* AI Log Summary is now available on the **Environments** page. It provides an overview of your application's log activity from the previous 24 hours, including error patterns, lifecycle events, and security signals. For more information, refer to [AI Log Summary](/developerportal/maia-operate/ai-log-summary/).

### August 12, 2026

#### Fixes

* We fixed an issue that, in rare cases, caused application access logs to stop appearing on the [Logs](/developerportal/operate/logs/) page. You must restart or redeploy your app for the fix to take effect.

### August 9, 2026

#### Fixes

* Resolved an issue where an incorrect Domain Name System (DNS) configuration warning was displayed for custom domains. Even when DNS was configured correctly, users continued to see a warning prompting them to configure their DNS settings. The warning is now displayed only when an actual DNS configuration issue is detected.
(Tickets #275240, #275338, #275596, #275739, #276031, #276967, #277038, #277864, #278237, #281021, #281197, #282170, #282430, #282980, #283574)

### August 4, 2026

#### New Features

* We have added a new [Jetty Thread Pool Usage](/developerportal/operate/monitoring-application-health/#jetty-thread-pool-usage) alert to the [Alerts](/developerportal/operate/monitoring-application-health/) page. This alert notifies you when the application's Jetty thread pool is approaching capacity, which can cause new requests to be delayed or rejected.

### August 3, 2026

#### New Features

* We introduced the [Certificate API](/apidocs-mxsdk/apidocs/certificate-api/), which allows company admins to manage [landscape-wide certificates](/developerportal/deploy/certificates/centralized-certificates/) programmatically using a Mendix Personal Access Token (PAT). This API supports listing, creating, updating, replacing, and deleting central certificates.

## July 2026

### July 30, 2026

#### New Features

* We have added three new database graphs to the [Metrics](/developerportal/operate/metrics/) page:

    * [Average Database Bloat Ratio](/developerportal/operate/metrics/#Trends-dbavgbloatratio) – tracks dead rows across user tables to spot when autovacuum lags.
    * [Maximum Table Bloat Ratio](/developerportal/operate/metrics/#Trends-dbmaxtablebloatratio) – highlights the bloat percentage of the single most bloated table (system vs. application).
    * [Largest Table Size](/developerportal/operate/metrics/#Trends-dblargesttablesize) – shows the size of the biggest table to help identify archiving or partitioning needs.

### July 20, 2026

#### Improvements

* We updated the [Incoming IP](/developerportal/deploy/mendix-ip-addresses/#global-platform-ips-inbound) used by some services running on Mendix Portal, such as the PDF Document Generation service.

## June 2026

### June 28, 2026

#### Fixes

* We fixed an issue that affected the visibility of logged-in users in the application. (Tickets #280616, #280642, #280682, #280707, #280716, #280733, #280829, #280942, #280951, #281022, #281024, #281051, #281119, #281142, #281144, #281157, #281164, #281253, #281280, #281465, #281537, #281704, #281754, #281764)

### June 25, 2026

#### New Features

* Mendix Cloud APIs now support Model Context Protocol (MCP). AI coding assistants such as Claude Code and VS Code with GitHub Copilot can connect to your Mendix Cloud environments and manage deployments, environments, backups, and the app lifecycle through natural language. For more information, refer to [Using Mendix Deploy APIs with AI Agents (MCP)](/developerportal/deploy/deploy-apis-with-ai-agents/).

### June 24, 2026

#### New Features

* You can now view and take action on policy violations, which are automatically detected and reported in Software Composition. Policies are defined in Control Center, allowing you to check for conditions like finding severity, Mendix runtime version, and Marketplace component licenses and support types. For details, refer to [Policies](/control-center/policies/), [Policy Status](/control-center/policy-status/), and [Software Composition](/developerportal/deploy/software-composition/).

### June 17, 2026

#### New Features

* [Software Composition](/developerportal/deploy/software-composition/) is now enhanced with the ability to view details on components marked as **Vulnerable**. This provides valuable information about the severity and CVSS score of the finding.

#### Fixes

* We have fixed an SBOM generation issue which sometimes caused incorrect versions. As such, Mendix now supports SBOM generation and the associated Software Composition capabilities with the following versions of Studio Pro:

    * 11.9.1 and above
    * 11.6.6
    * 10.24.18 and above
    * 9.24.43 and above

### June 11, 2026

#### New Features

* We introduced [OpenTelemetry integration](/developerportal/operate/opentelemetry/), which lets you send traces, metrics, and logs to any OpenTelemetry-compatible observability backend that supports the core exporters OTLP and `PROMETHEUS_REMOTE_WRITE`.

### June 9, 2026

#### Improvements

* Mendix Cloud database backups are now created with `pg_dump` version `1.16`. This version has been included with PostgreSQL since September 2024 as part of PostgreSQL 17. As a result, backups created in Mendix Cloud can only be restored with `pg_restore` version `1.16` or above (PostgreSQL 17 or above).

    If you attempt to restore a backup using an earlier version, you will receive the following error: `pg_restore: [archiver] unsupported version (1.16) in the file header`. To resolve this issue, upgrade your software to a version that includes newer versions of `pg_dump` and `pg_restore`.

    Backups created in Mendix Cloud before June 9, 2026, continue to work as expected after you upgrade your local PostgreSQL binaries to newer versions.

### June 7, 2026

#### Bug Fixes

* We fixed an issue in Free Apps that prevented Technical Contacts from accessing sandbox backups. (Tickets #279092, #279580)
* We fixed an issue that prevented access to the **Environments** page for undeployed Free Apps. (Tickets #278349, #279299)

#### New Features

* [Activity logs](/developerportal/operate/logs/#activity-log) are now automatically published to the [Central Audit Logging System](https://ccauditlogs.home.mendix.com/), providing improved visibility and auditability across environments. For more information, refer to [Audit Logs](/control-center/audit-logs/).

### June 1, 2026

#### Deprecations

* The Mendix Basic plan offering is now permanently deprecated. New Mendix Basic licenses are no longer available, and existing Mendix Basic licenses can no longer be renewed.

## April 2026

### April 26, 2026

#### Bug Fixes

* We fixed an issue in Free Apps where changing user roles blocked privilege creation, causing backups to be hidden. (Tickets #271426, #272705)

## March 2026

### March 24, 2026

#### Bug Fixes

* We fixed an issue where [Splunk metrics](/developerportal/operate/splunk-metrics/) were not being ingested properly.

### March 15, 2026

#### Improvements

* [Zero-downtime deployment](/developerportal/deploy/zero-downtime/) now supports multiple runtime instances without service interruption. Previously, this feature was only available for applications with a single runtime instance.

#### New Features

* Environments on Mendix Cloud are now labeled **Unlicensed** one day after the contract expires.

### March 8, 2026

#### Deprecations

* Application migration from Cloud Foundry to Kubernetes is nearly complete, and the migration banner has been removed from the [Environments](/developerportal/deploy/environments/) page. The Kubernetes/Cloud Foundry tag, which indicated the platform each environment runs on, has also been removed.

### March 1, 2026

#### Bug Fixes

* We fixed an issue where the **Environments** list changed order after multiple refreshes. (Ticket #260516)
* We fixed an issue where attempting to create certificate requests resulted in errors. (Ticket #272519)

## February 2026

### February 26, 2026

#### New Features

* The Datadog APM integration now supports [Mendix Tracing](/developerportal/operate/datadog-metrics/#mendix-tracing).

### February 18, 2026

#### New Features

* We added support for access logs to Splunk, New Relic, and Dynatrace integrations.

### February 15, 2026

#### Bug Fixes

* We fixed the issue with accessing deployed apps through Mendix SSO. (Ticket #271622)

### February 1, 2026

#### General Availability Release

* [Version Pinning](/developerportal/deploy/version-pinning/) is now in general availability (GA) and enabled by default for all Mendix Cloud (Kubernetes) users. Company-level enablement is no longer required.

#### Security

* We removed support for the `TLS_DHE_RSA_WITH_AES_128_GCM_SHA256` and `TLS_DHE_RSA_WITH_AES_256_GCM_SHA384` cipher suites for HTTPS connections to applications in Mendix Cloud, as announced in the [October 1, 2025 release notes](/releasenotes/developer-portal/mendix-cloud/2025/#announcement--deprecation-of-https-ssltls-weak-ciphers-from-february-1-2026). For the cipher suites that Mendix Cloud supports, refer to [Which Certificates and TLS Cipher Suites Does Mendix Cloud Support?](/developerportal/deploy/custom-domains/#supported-certificates) in *Custom Domains*.

#### New Features

* Technical Contacts can now [configure custom domains](/developerportal/deploy/custom-domains/#Configuring) at the application level using [centralized certificates](/developerportal/deploy/certificates/centralized-certificates/) created by a Mendix Admin on the [Certificate Management](/control-center/certificate-management/) page in Control Center.

#### Bug Fixes

* We fixed an issue where the database version was not displayed. (Tickets #257091, #260360, #262575)
* We fixed an issue with the display of trimmed constant values; values now appear as-is. (Ticket #262456)
* We fixed an issue with the incorrect **Mendix Pipelines** link in the deploy pop-up.

## January 2026

### January 18, 2026

#### New Features

* We have added support for centralized certificate management. Through the updated [Custom Domains](/developerportal/deploy/environments/#custom-domains) tab on the **Cloud Settings** page, Technical Contacts can now centrally manage custom domain certificates rather than only at the application level. They can also check whether a certificate is managed locally at the app level or centrally.

### January 16, 2026

#### New Features

* We have added metrics support to [Splunk Cloud Platform integration](/developerportal/operate/splunk-metrics/).

### January 11, 2026

#### Improvements

* During [deployment package creation](/developerportal/deploy/environments/#create-package-wizard), **App highest tag** and **Branch highest tag** on the **Options** tab have been renamed to **App latest tag** and **Branch latest tag** respectively to ensure consistency with other Mendix applications.
* A new **Ineligible** status has been added to the [Plan Change Requests statuses](/developerportal/deploy/change-plan/#plan-change-status).
* The warning banner about APM tools for Kubernetes applications has been removed from the custom environment variable configuration dialog, as APM tools are now fully supported.

#### Bug Fixes

* We fixed an issue on the [Permissions tab](/developerportal/deploy/environments/#permissions-tab) where the environment selection drop-down did not correctly display the selected environment name. (Ticket #264653)
* We fixed the banner shown when free app deployment is blocked so that it now links to the correct **Control Center** page.

### January 5, 2026

#### New Features

* We have added a new feature in the **Connectivity** tab of the **Environment Details** page that enables Technical Contacts to securely [connect Mendix applications to external resources](/developerportal/deploy/connecting-to-external-resource/) through [Mendix Cloud Private Connectivity](/control-center/private-connectivity/).
    * From the [Connections](/developerportal/deploy/environments-details/#connections) section of the **Connectivity** tab, Technical Contacts can now request new private connections, track the status of their pending connection requests, connect to external resources, and delete existing connections.
