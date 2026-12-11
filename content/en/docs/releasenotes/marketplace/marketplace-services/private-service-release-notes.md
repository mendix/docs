---
title: "Private PDF Document Generation Service Release Notes"
linktitle: "Private PDF Document Generation Service"
url: /releasenotes/marketplace/private-service/
description: "Describes the new features, bug fixes, and known issues in each release of the Private PDF Document Generation Service."
weight: 20
numberless_headings: true
---

## 2.0.1 (`latest`)

**Release date: TBD**

{{% alert color="warning" %}}
Mendix recommends that all customers upgrade to version 2.0.1.
{{% /alert %}}

This is a security patch release. It updates only component versions and has no functional or configuration changes.

### Fixes

#### Security Fixes

* We upgraded Chromium (`chrome-headless-shell`) to version 158.0.8127.91, which fixes several high-severity vulnerabilities.
* We upgraded Node.js to version 24.22.3 (security release).
* We upgraded ws to version 8.23.1 to fix [CVE-2026-140009](https://www.cve.org/CVERecord?id=CVE-2026-140009).
* We removed the unused `xdg-utils` package, which fixes [CVE-2020-27748](https://www.cve.org/CVERecord?id=CVE-2020-27748), [CVE-2022-4055](https://www.cve.org/CVERecord?id=CVE-2022-4055), and [CVE-2025-52968](https://www.cve.org/CVERecord?id=CVE-2025-52968).

The remaining known vulnerabilities are unchanged from version 2.0.0.

## 2.0.0

**Release date: December 1, 2026**

{{% alert color="warning" %}}
This is a major release with breaking changes. If you use version 1.0.5 or below, Mendix recommends that you upgrade to version 2.0.0. Review the changes before you upgrade.

Version 2.0.1 fixes security vulnerabilities in Chromium and Node.js. Mendix recommends that you upgrade directly to version 2.0.1.
{{% /alert %}}

### Fixes

* We fixed an issue where the progress indicator of the Mendix client could be visible in the generated PDF.

#### Security Fixes

* We upgraded Node.js to version 24.22.2, which includes the fixes from the Node.js 24.22.1 security release.
* We upgraded third-party dependencies to fix vulnerabilities. CVE-2026-111181 in body-parser allows a single request to crash the service. CVE-2026-101899 in axios affects deployments that set the `HTTP_PROXY` or `NO_PROXY` environment variables.

    The following table lists the dependencies that we upgraded and the vulnerabilities that each upgrade fixes:

    | Dependency | Upgraded to | Fixed vulnerabilities |
    | --- | --- | --- |
    | axios | 1.21.1 | [CVE-2026-101898](https://www.cve.org/CVERecord?id=CVE-2026-101898), [CVE-2026-101899](https://www.cve.org/CVERecord?id=CVE-2026-101899), [CVE-2026-101900](https://www.cve.org/CVERecord?id=CVE-2026-101900), [CVE-2026-101901](https://www.cve.org/CVERecord?id=CVE-2026-101901), [CVE-2026-101902](https://www.cve.org/CVERecord?id=CVE-2026-101902), [CVE-2026-101903](https://www.cve.org/CVERecord?id=CVE-2026-101903), [CVE-2026-101904](https://www.cve.org/CVERecord?id=CVE-2026-101904), [CVE-2026-101905](https://www.cve.org/CVERecord?id=CVE-2026-101905), [CVE-2026-101906](https://www.cve.org/CVERecord?id=CVE-2026-101906), [CVE-2026-101907](https://www.cve.org/CVERecord?id=CVE-2026-101907), [CVE-2026-101908](https://www.cve.org/CVERecord?id=CVE-2026-101908), [CVE-2026-101909](https://www.cve.org/CVERecord?id=CVE-2026-101909) |
    | body-parser | 1.20.9 | [CVE-2026-111181](https://www.cve.org/CVERecord?id=CVE-2026-111181) |
    | follow-redirects | 1.16.3 | [CVE-2026-111755](https://www.cve.org/CVERecord?id=CVE-2026-111755), [CVE-2026-111756](https://www.cve.org/CVERecord?id=CVE-2026-111756), [CVE-2026-116689](https://www.cve.org/CVERecord?id=CVE-2026-116689) |
    | proxy-addr | 2.0.8 | [CVE-2026-90711](https://www.cve.org/CVERecord?id=CVE-2026-90711) |
    | qs | 6.16.2 | [CVE-2026-82417](https://www.cve.org/CVERecord?id=CVE-2026-82417), [CVE-2026-82562](https://www.cve.org/CVERecord?id=CVE-2026-82562), [CVE-2026-110816](https://www.cve.org/CVERecord?id=CVE-2026-110816), [CVE-2026-110910](https://www.cve.org/CVERecord?id=CVE-2026-110910) |

    Mendix recommends that you secure access to the service as follows:

    * Restrict access to the service (port `8085`) to your Mendix apps, for example with a Kubernetes `NetworkPolicy`. Do not expose the service outside your cluster.
    * If you set the `HTTP_PROXY` or `HTTPS_PROXY` environment variables, add the internal targets, such as your Mendix apps, to `NO_PROXY`.

### Breaking Changes

* We changed the base image of the service from Alpine Linux to Debian. What this means for you:

    * If you extend the service image, for example to [import a self-signed certificate](/appstore/services/private-document-generation-service/#importing-a-self-signed-certificate), update your Docker file. Use `apt-get` instead of `apk` to install packages. For an updated Docker file, refer to the [Version 2.0.0 and Above](/appstore/services/private-document-generation-service/#import-certificate-v2) section in *Private PDF Document Generation Service*.    
    * If you import a self-signed certificate, `update-ca-certificates` is no longer enough. The service no longer uses the system certificate store when it sends the generated document back to your app. Set the `NODE_EXTRA_CA_CERTS` environment variable to your certificate file, as shown in the updated Docker file. Without this variable, sending the document back to your app fails with the `unable to verify the first certificate` error.
* We upgraded the browser that renders documents to Chromium 150. Documents can render slightly differently from previous versions, such as the font and the page layout. Mendix recommends that you verify your documents before you upgrade a production environment.
* We moved the Docker image to a new registry: `registry.mendix.com/docgen/document-generation-service`. The new registry contains version 1.0.2 and above. For more information, refer to the [Installing through Docker](/appstore/services/private-document-generation-service/#installing-through-docker) section in *Private PDF Document Generation Service*.

## 1.0.5

**Release date: August 26, 2026**

This release includes routine security updates, which do not pose any apparent risk to Mendix customers.

## 1.0.4

**Release date: May 18, 2026**

This release includes routine security updates, which do not pose any apparent risk to Mendix customers.

## 1.0.3

**Release date: March 06, 2026**

This release includes routine security updates, which do not pose any apparent risk to Mendix customers.

## 1.0.2

**Release date: September 04, 2025**

We fixed an issue where document generation fails with a `wait for content` exception if any network request fails while opening the document page.

## 1.0.1

**Release date: August 08, 2025**

With this version of the private PDF Document Generation service, we have improved the following:

* Request validation
* Error handling

## 1.0.0

**Release date: June 27, 2025**

### Private PDF Document Generation Service

The [PDF Document Generation](/appstore/modules/document-generation/) module now supports the use of [private PDF document generation service instances](/appstore/services/private-document-generation-service/). This flexible solution is based on Docker, and is hosted and managed by you. It allows you to run your own version of the PDF Document Generation service with additional control and configuration options, and it specifically targets air-gapped apps, or tailored performance and data sharing requirements.
