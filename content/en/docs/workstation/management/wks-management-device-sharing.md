---
title: "Sharing Devices Between Stations"
linktitle: "Device Sharing"
url: /mendix-workstation/management-device-sharing/
description: "Describes how to share a device that is connected to one station with other stations in the same workspace, using an app as a bridge."
weight: 65
---

## Introduction

Device sharing lets a station use a device that is hosted by another station in the same workspace. For example, a scanner is connected to a computer on one network, and an operator works on a computer on another network.

The station that the device is connected to is the host station. Stations that use the device are the stations it is shared with. Shared devices appear next to local devices and work with the same Workstation Connector API.

Stations do not need a direct network connection to each other. Shared device traffic goes through an app that acts as a bridge. The traffic is end-to-end encrypted between the stations, so the bridge app cannot read it.

## Prerequisites {#prerequisites}

Before you share a device, make sure the following requirements are met:

* Both stations run Workstation Client 4.5.0.
* An app in the workspace is configured as a bridge:
    * The app calls `StationConnector._USE_ME.ASU_StationConnector_Initialize` from its after-startup microflow, which requires Workstation Connector 4.5.0. For more information, see [Developing an App with the Workstation Connector: Acting as a Bridge](/mendix-workstation/develop-app/#bridge).
    * The app has a positive **Bridge Priority** in Workstation Management. For more information, see [Managing Apps: Bridge Priority](/mendix-workstation/management-apps/#bridge-priority).

## Sharing a Device {#sharing-a-device}

To use a device that is hosted by another station, perform the following steps:

1. In Workstation Management, open the **Station Detail** page of the station that uses the device.
2. In the **Devices** section, click **Add Shared Device**.

{{% todo %}}Describe the remaining steps and fields of the Add Shared Device dialog, and add a screenshot.{{% /todo %}}

The shared device appears in the device list of the station.

The device names on a station must be unique, including the names of shared devices.

## Managing Shared Devices

A shared device is edited on its host station. On other stations, it is read-only, and you can only view it with **View Device**.

To manage which stations can use a device, open the device on its host station and use **Shared With Stations**.

{{% todo %}}Describe how to add and remove stations in Shared With Stations, and add a screenshot.{{% /todo %}}

The station device list has a **Sharing** column that shows where each device is shared from or to.

{{% todo %}}Add a screenshot of the device list with the Sharing column.{{% /todo %}}

### Removing a Shared Device

The result of removing a device depends on where you do it:

* Removing a shared device from a station only stops sharing it with that station. The device remains available on its host station.
* Deleting a device on its host station removes it from every station it is shared with. The confirmation lists those stations.

## Remote Access Approval {#remote-access-approval}

By default, the user of the host station must allow each remote connection to a local device. 

To allow all remote access without asking, use one of the following options:

* Register the Workstation Client from the command line. For more information, see [Registering Workstation Clients](/mendix-workstation/register/).
* Select the **Allow unattended remote device access** option.

{{% todo %}}Specify where the Allow unattended remote device access option is located.{{% /todo %}}

You can only change this setting later while [developer mode](/mendix-workstation/management-stations/#developer-mode) is enabled.

## Limitations

The live feed of a shared camera only works when both stations are on the same local network. Barcode and motion detection work over the bridge.

## Viewing Connections

The Workstation Client shows each configured app and peer station, and whether it is connected. The device list shows who a device is shared with and where it is connected from. For more information, see [Using the Workstation Client](/mendix-workstation/use-client/#apps-and-peers).

For more information about the encryption and certificates used for shared devices, see [Security Best Practices for Mendix Workstation](/mendix-workstation/security/#device-sharing).
