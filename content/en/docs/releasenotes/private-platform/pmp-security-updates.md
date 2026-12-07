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

If you have installed one of the affected versions of the DocGen component, update the DocGen image to the patched version: `registry.mendix.com/docgen/document-generation-service:2.0.0`.