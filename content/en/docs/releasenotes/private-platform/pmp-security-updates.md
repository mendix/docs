---
title: "Private Mendix Platform Security Updates"
linktitle: "Security Updates"
url: /releasenotes/security-updates/
description: "Information about important security updates to the Private Mendix Platform and its components."
weight: 20
cascade:
    - numberless_headings: true
---

This document provides information about important security updates to the Private Mendix Platform and its components.

## 2026

### December 7, 2026

#### PDF Document Generator (DocGen)

A third-party vulnerability was identified in the PDF Document Generator (Docgen), an optional component of Private Mendix Platform.

##### Affected Versions

This issue affects versions 1.0.5 and earlier of the DocGen component, compatible with Private Mendix Platform 2.6, 2.7 and 2.8.

The issue has been resolved in DocGen version 2.0.0, compatible with Private Platform [version].

##### Mitigation

If you have installed one of the affected versions of the DocGen component, update the DocGen image to the patched version `registry.mendix.com/docgen/document-generation-service:2.0.0` by performing one of the following actions:

* For GUI installation, perform the following steps:

    1. Prepare the installer files, as described in [Preparing the Installation Files](/private-mendix-platform/interactive-installation/#preparing-files)
    2. Run the following command: `./installer component -n=<Private Mendix Platform namespace>.` PDF Document Generation can be installed at the same namespace as Private Mendix Platform, or at any other namespace.
    3. In the **Components at PMP ns** section, select **PDF Gen**.
    4. Configure the following settings:

        * **Namespace** – The namespace where PDF Document Generation is installed
        * **Image Prefix** – The registry and namespace (if it exists) where the *document-generation-service* image is located
        * **Image Name** – The image name, for example, *document-generation-service*
        * **Image Tag** – The image tag of the PDF Doc gen image, that is, *2.0.0*

* For Helmfile installation, perform the following steps:

    1. Update the `values` file with new registry details as follows:

        * docgen - `registry.mendix.com/docgen/document-generation-service:2.0.0`
    
    2. Reapply the charts as follows:

        ```text
        helmfile --file helmfile.d/helmfile.yaml \
          --state-values-file <my-values.yaml> \
          --selector name=mx-private-document-generation \
          apply
        ```