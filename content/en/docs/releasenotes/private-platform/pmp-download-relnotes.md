---
title: "Private Mendix Platform Download Portal Release Notes"
linktitle: "Download Portal"
url: /releasenotes/private-platform-download-portal/
description: "Release notes for updates to the Private Mendix Platform Download Portal."
weight: 40
cascade:
    - numberless_headings: true
---

These release notes cover changes made to the Private Mendix Platform Download Portal:

## 2026

### December 22, 2026

#### Portal Improvements

We have updated the UI of the Mendix on Kubernetes portal to use the Siemens design.

#### Fixes

* We have improved the error handling in bundle creation.
* We fixed several dark mode, tooltip, and layout display issues.

### December 15, 2026

#### Improvements

##### Artifact Filtering Enhancements

We have improved the UI and added advanced filtering for images and charts in the **Artifact Management** section.

#### Fixes

* We have resolved an issue where the indicator would spin indefinitely after bundle creation. (Ticket 292900)

### November 13, 2026

#### Improvements

##### Form Submission

Users who lack access to the Download Portal can now submit an access request directly through a form available in the Portal itself. For more information, see [Accessing the Download Portal](/private-mendix-platform/download-portal/#access).

#### Fixes

* We have resolved an issue where not all content was retrieved when creating new Marketplace bundles, and improved release retrieval accuracy based on the selected Mendix version. (Ticket 286142)
* We have fixed an issue that caused the Marketplace bundle creation page to freeze when closing the save dialog. (Ticket 290758)

### September 25, 2026

#### Improvements

##### Artifact Management Enhancements

* To streamline downloading artifacts, you can now download charts, images and Helm file installer files from the **Artifact Management** page instead of the **Add-on** option on the **Releases** page. The **Add-on** option is now removed.
* To make finding artifacts easier, we have added a new column to **Artifact Management** for filtering by artifact type.
* We have removed the *Images* folder from the installer package available on the **Releases** page. All images are now available in **Artifact Management** instead.

##### New APIs for Direct Release Downloads

We have introduced new APIs to allow directly downloading the Private Mendix Platform release versions release manifests. For more information, see [Download Package API](/private-mendix-platform/download-portal/#download-api).

#### Export Selection

On the **Artifact Management** page, clicking **Select All** only selects all artifacts on the current page. As a workaround, select the artifacts page by page.

We are aware of this limitation and are working on a fix.

### August 27, 2026

#### Fixes

* We have added a fix to retrieve all contents while creating new Marketplace bundles. The API response is now in alignment with the public Marketplace. (Ticket 286142)
* We have added support for adding multiple versions of the same component in Marketplace bundles. (Ticket 286140)
* We have updated the version filter in Marketplace bundles to align with public Mendix Marketplace. (Tickets 286137 and 286143)

## 2024

### February 26, 2024

#### Fixes

We have provided the following fixes:

* VWe have fixed an issue where the admin would revoke the access to the Download Portal, but the user remained logged in.

## 2023

### December 28, 2023

#### Improvements

##### Checksums Added

To ensure the integrity and security of your Private Mendix Platform installer, we have added checksums to the download portal. New releases are signed with an SHA-256 checksum, which can be copied or downloaded to verify the integrity of the downloaded artifact.

#### Fixes

We have provided the following fixes:

* Various fixes for the Download Portal.
