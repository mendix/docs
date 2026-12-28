---
title: "Security Advisories"
url: /releasenotes/security-advisories/
weight: 55
numberless_headings: true
#layout: wide
---

## Introduction

Mendix publishes security advisories by leveraging [Siemens ProductCERT](https://www.siemens.com/global/en/products/services/cert.html), which is a dedicated team of seasoned security experts that manages the receipt, investigation, internal coordination, and public reporting of security issues related to Siemens products, solutions, and services.

Mendix adds the CVSS score and CVSS vector for security vulnerabilities described in the Studio Pro release notes. Mendix also adds the Mendix-specific CVE IDs when they become available.

{{% alert color="info" %}}
Siemens publishes their common vulnerabilities and exposures (CVE) as soon as a fix is published or a workaround is available.
{{% /alert %}}

## Security Advisory Details {#details}

{{< expandable-table >}}

| CVE ID | CVSS v3.1 Base Score | Siemens Security Advisory (SSA) Description | Notes |
| --- | --- | ---  | --- |
| <a id="152677">CVE-2026-152677 | 8.1 | [Insufficiently Protected Credential Vulnerability in Mendix Forgot Password Module](https://cert-portal.siemens.com/productcert/html/ssa-282898.html) | See the SSA description for remediation details. |
| <a id="135278">CVE-2026-135278 | 5.4 | [Insufficient Session Expiration Vulnerability in Mendix Runtime](https://cert-portal.siemens.com/productcert/html/ssa-579716.html) | See the SSA description for remediation details. |
| <a id="124981">CVE-2026-124981| 8.7 | [Improper Token Verification Vulnerability in Mendix OIDC Provider Module](https://cert-portal.siemens.com/productcert/html/ssa-545865.html) | See the SSA description for remediation details. |
| <a id="112137">CVE-2026-112137 | 5.4 | [Multiple Vulnerabilities in Mendix Studio Pro's MCP Server](https://cert-portal.siemens.com/productcert/html/ssa-710379.html) | See the SSA description for remediation details. |
| <a id="112136">CVE-2026-112136 | 8.8 | [Multiple Vulnerabilities in Mendix Studio Pro's MCP Server](https://cert-portal.siemens.com/productcert/html/ssa-710379.html) | See the SSA description for remediation details. |
| <a id="80465">CVE-2026-80465 | 8.7 | [Account Hijacking Vulnerability in Mendix SAML module](https://cert-portal.siemens.com/productcert/html/ssa-887643.html) | See the SSA description for remediation details. |
| <a id="48192">CVE-2026-48192 | 5.4 | [Arbitrary Code Execution Vulnerability in Mendix Studio Pro Before V11.12](https://cert-portal.siemens.com/productcert/html/ssa-779310.html) | See the SSA description for remediation details. |
| <a id="40834">CVE-2025-40834 | 5.7 | [Cross-Site Scripting Vulnerability in Mendix Rich Text Widget](https://cert-portal.siemens.com/productcert/html/ssa-190588.html) | See the SSA description for remediation details. |
| <a id="40758">CVE-2025-40758 | 8.7 | [Account Hijacking Vulnerability in Mendix SAML Module](https://cert-portal.siemens.com/productcert/html/ssa-395458.html) | See the SSA description for remediation details. |
| <a id="40592">CVE-2025-40592 | 6.1 | [Zip Path Traversal Vulnerability in Mendix Studio Pro's Module Installation Process](https://cert-portal.siemens.com/productcert/html/ssa-627195.html) | See the SSA description for remediation details. |
| <a id="40571">CVE-2025-40571 | 2.2 | [Incorrect Privilege Assignment Vulnerability in Mendix OIDC SSO Module](https://cert-portal.siemens.com/productcert/html/ssa-726617.html) | See the SSA description for remediation details. |
| <a id="30280">CVE-2025-30280 | 5.3 | [Entity Enumeration Vulnerability in Mendix Runtime](https://cert-portal.siemens.com/productcert/html/ssa-874353.html) | See the SSA description for remediation details. |
| <a id="50313">CVE-2024-50313 | 5.3 | [Race Condition Vulnerability in Basic Authentication Implementation of Mendix Runtime](https://cert-portal.siemens.com/productcert/html/ssa-914892.html) | See the SSA description for remediation details. |
| <a id="56841">CVE-2024-56841 | 7.4 | [LDAP Injection Vulnerability in Mendix LDAP Module](https://cert-portal.siemens.com/productcert/html/ssa-314390.html) | See the SSA description for remediation details. |
|  <a id="39888"></a>CVE-2024-39888 | 7.5 | [Hard-coded Default Encryption Key in Mendix Encryption Module v10.0.0 and v10.0.1](https://cert-portal.siemens.com/productcert/html/ssa-998949.html)  | See the SSA description for remediation details. |
|  <a id="33500"></a>CVE-2024-33500 | 5.9 | [Improper Privilege Management Vulnerability in Mendix Runtime](https://cert-portal.siemens.com/productcert/html/ssa-540640.html)  | See the SSA description for remediation details. |
|  <a id="49069"></a>CVE-2023-49069 | 5.3 | [Usernames Disclosure Vulnerability in Mendix Runtime](https://cert-portal.siemens.com/productcert/html/ssa-097435.html)  | See the SSA description for remediation details. |
|  CVE-2023-4863  | 7.5 | [Code Execution Vulnerability (libwebp CVE-2023-4863) in Mendix Studio Pro](https://cert-portal.siemens.com/productcert/html/ssa-268517.html)  | See the SSA description for remediation details. |
| CVE-2023-45794  | 6.8 | [Privilege Escalation Vulnerability in Mendix Runtime](https://cert-portal.siemens.com/productcert/html/ssa-084182.html)  | See the SSA description for remediation details. |
| CVE-2023-43623 | 5.3 | [User Enumeration Vulnerability in Mendix Forgot Password Module](https://cert-portal.siemens.com/productcert/html/ssa-295483.html) | See the SSA description for remediation details. |
| CVE-2023-29129 | 9.1 | [Authentication Bypass Vulnerability in Mendix SAML Module](https://cert-portal.siemens.com/productcert/html/ssa-851884.html) | See the SSA description for remediation details. |
| CVE-2023-25957 | 9.1 | [Authentication Bypass Vulnerability in Mendix SAML Module](https://cert-portal.siemens.com/productcert/html/ssa-851884.html) | See the SSA description for remediation details. |
| CVE-2023-27464 | 5.3 | [Observable Response Discrepancy in Mendix Forgot Password Module](https://cert-portal.siemens.com/productcert/html/ssa-699404.html) | See the SSA description for remediation details. |
| <a id="23835"></a>CVE-2023-23835 | 5.9 | [XPath Constraint Vulnerability in Mendix Runtime](https://cert-portal.siemens.com/productcert/pdf/ssa-252808.pdf) | See the SSA description for remediation details. |
| CVE-2022-46823 | 9.3 | [Cross-Site Scripting Vulnerability in Mendix SAML Module](https://cert-portal.siemens.com/productcert/html/ssa-496604.html) | See the SSA description for remediation details. |
| CVE-2022-46664 | 8.1 | [Improper Access Control Vulnerability in Mendix Workflow Commons Module](https://cert-portal.siemens.com/productcert/pdf/ssa-210822.pdf) | See the SSA description for remediation details. |
| CVE-2022-45936 | 8.1 | [Improper Access Control Vulnerability in Mendix Email Connector Module](https://cert-portal.siemens.com/productcert/pdf/ssa-224632.pdf) | See the SSA description for remediation details. |
| CVE-2022-44457 | 7.4 | [Authentication Bypass Vulnerability in Mendix SAML](https://cert-portal.siemens.com/productcert/pdf/ssa-638652.pdf) | See the SSA description for remediation details. |
| CVE-2022-37011 | 7.4 | [Authentication Bypass Vulnerability in Mendix SAML](https://cert-portal.siemens.com/productcert/pdf/ssa-638652.pdf) | See the SSA description for remediation details. |
| <a id="34466"></a>CVE-2022-34466 | 6.5 | [Expression Injection Vulnerability in Mendix Applications](https://cert-portal.siemens.com/productcert/pdf/ssa-492173.pdf) | See the SSA description for remediation details. |
| <a id="31257"></a>CVE-2022-31257 | 4.9 | [Improper Access Control Vulnerability in Mendix](https://cert-portal.siemens.com/productcert/pdf/ssa-433782.pdf) | See the SSA description for remediation details. |
| CVE-2022-34467 | 6.5 | [XML Entity Expansion Injection Vulnerability in Mendix Excel Importer Module](https://cert-portal.siemens.com/productcert/pdf/ssa-610768.pdf) | See the SSA description for remediation details. |
| CVE-2022-32285 | 8.3 | [Privilege Escalation Vulnerability in Mendix SAML Module](https://cert-portal.siemens.com/productcert/pdf/ssa-740594.pdf) | See the SSA description for remediation details. |
| CVE-2022-32286 | 7.6 | [Privilege Escalation Vulnerability in Mendix SAML Module](https://cert-portal.siemens.com/productcert/pdf/ssa-740594.pdf) | See the SSA description for remediation details. |
| <a id="25650"></a>CVE-2022-25650 | 3.1 | [Improper Access Control Vulnerability in Mendix](https://cert-portal.siemens.com/productcert/pdf/ssa-870917.pdf) | See the SSA description for remediation details. |
| <a id="27241"></a>CVE-2022-27241 | 5.3 | [Information Disclosure Vulnerability in Mendix](https://cert-portal.siemens.com/productcert/pdf/ssa-414513.pdf) | See the SSA description for remediation details. |
| CVE-2022-26313 | 9.1 | [Vulnerability in Mendix Forgot Password Marketplace Module](https://cert-portal.siemens.com/productcert/pdf/ssa-134279.pdf) | See the SSA description for remediation details. |
| CVE-2022-26314 | 7.4 | [Vulnerability in Mendix Forgot Password Marketplace Module](https://cert-portal.siemens.com/productcert/pdf/ssa-134279.pdf) | See the SSA description for remediation details. |
| <a id="24309"></a>CVE-2022-24309 | 5.9 | [XPath Constraint Vulnerability in Mendix Runtime](https://cert-portal.siemens.com/productcert/pdf/ssa-148641.pdf) | See the SSA description for remediation details. |
| <a id="26317"></a>CVE-2022-26317 | 7.7 | [Improper Access Control Vulnerability in Mendix](https://cert-portal.siemens.com/productcert/pdf/ssa-415938.pdf) | See the SSA description for remediation details. |
| <a id="42015"></a>CVE-2021-42015 | 4.0 | [Information Disclosure Vulnerability in Mendix](https://cert-portal.siemens.com/productcert/pdf/ssa-338732.pdf) | See the SSA description for remediation details. |
| <a id="42025"></a>CVE-2021-42025 | 5.3 | [Two Incorrect Authorization Vulnerabilities in Mendix](https://cert-portal.siemens.com/productcert/pdf/ssa-779699.pdf) | See the SSA description for remediation details. |
| <a id="42026"></a>CVE-2021-42026 | 3.1 | [Two Incorrect Authorization Vulnerabilities in Mendix](https://cert-portal.siemens.com/productcert/pdf/ssa-779699.pdf) | See the SSA description for remediation details. |
| CVE-2021-33718 | 5.3 | [Access Check Bypass Vulnerability in Mendix](https://cert-portal.siemens.com/productcert/pdf/ssa-352521.pdf) | See the SSA description for remediation details. |
| CVE-2021-33712 | 8.1 | [Privilege Escalation Vulnerability in Mendix SAML Module](https://cert-portal.siemens.com/productcert/pdf/ssa-522654.pdf) | See the SSA description for remediation details. |
| CVE-2021-31339 | 4.3 | [Information Disclosure Vulnerability in Mendix Excel Importer Module](https://cert-portal.siemens.com/productcert/pdf/ssa-854248.pdf) | See the SSA description for remediation details. |
| CVE-2021-31341 | 4.3 | [Information Disclosure Vulnerability in Mendix Database Replication Module](https://cert-portal.siemens.com/productcert/pdf/ssa-919955.pdf) | See the SSA description for remediation details. |
| CVE-2021-27394 | 8.1 | [Privilege Escalation Vulnerability in Mendix](https://cert-portal.siemens.com/productcert/pdf/ssa-875726.pdf) | See the SSA description for remediation details. |
| CVE-2021-25672 | 6.8 | [Mendix Forgot Password App Store Module](https://cert-portal.siemens.com/productcert/pdf/ssa-917115.pdf) | See the SSA description for remediation details. |

{{< /expandable-table >}}

## More Information

* [Siemens ProductCERT and Siemens CERT](https://new.siemens.com/global/en/products/services/cert.html)
    * [Search](https://new.siemens.com/global/en/products/services/cert.html#SecurityPublications) for relevant security advisories with the keyword "Mendix"
* Mendix-specific security advisories can be read using an [Atom feed](https://cert-portal.siemens.com/productcert/rss/advisories_mendix_products.atom)
