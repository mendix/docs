---
title: "Confirm Dialog"
url: /appstore/partner-solutions/ats/rg-one-confirm-dialog/
---

## Description

Clicks Proceed/Ok Button on a Confirmation, Error, Warning or Info Dialog.

## Supported Widgets

* ConfirmationDialog
* DialogMessage

## Usage

Optionally you can provide the dialog title and dialog type, to specify which dialog you want to confirm. Otherwise this action will confirm the first found active dialog.

## Input Parameters

{{< expandable-table >}}

| Name | Datatype | Required | Description |
| --- | --- | --- | --- |
| Dialog Title | String | no | The title of the dialog you want to cancel |
| Dialog Type | Enumeration | no | The type of the dialog you want to cancel |

{{< /expandable-table >}}
