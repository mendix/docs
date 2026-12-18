---
title: "Using the Workstation Client"
url: /mendix-workstation/use-client/
description: "Describes how to use the Mendix Workstation Client."
weight: 30
---

## Introduction

This reference guide provides information about the menus and functionalities of the Workstation Client.

## Overview

The Workstation Client is an application installed on computers which you want to register as stations in Mendix Workstation.

{{< figure src="/attachments/workstation/wks-client-use1.png" class="no-border" >}}

## Basic Information

The top section of the Workstation Client shows the following information:

* The name and ID of the workspace where the Client is registered
* The ID of the computer where the Client is installed
* The ID of the station created for this computer in Workstation Management
* The date and time of the last update of this Workstation Client's configuration (for example, the list of devices associated with the Client)
* The currently installed version of the Client

## Devices

The **Devices** section shows a list of all devices currently associated with the station through this Workstation Client. For each device, the section shows the following information:

* Availability - When a device shows as **Available**, it is likely connectable. The specifics depend on the device type:

    * Bluetooth - Bluetooth devices are scanned continuously. They are considered available if seen, and unavailable if not seen for 30 seconds.
    * Camera - The Client checks the cameras attached to the computer. The device is available if the name of an attached camera contains the configured **Camera Name**, ignoring case. If no **Camera Name** is configured, the first camera that the Client finds is used.
    * Printer - The Client polls the system printer list. The scan only checks that the device exists, not its status, configuration, or connectivity.
    * Serial device - The Client polls the system port list. The scan only checks that the device exists, not its connectivity.
    * TCP/IP client - The Client only checks that the host is defined and the port is valid. It cannot verify remote connectivity without actually connecting.

* Connection status - When the device shows as **Connected**, it means that the device connection has been successfully established and not yet closed. The device is available and is not throwing any errors.
* Error status - Shows any error captured for this device. Error status is reset on config change or reconnect.

You can also expand each device to see more information about its connection parameters (for example, the host or port of a TCP/IP server). For a camera, the expanded view also lists its regions of interest.

A [shared device](/mendix-workstation/management-devices/#shared-devices) shows the name of its host station, for example *on Assembly Station*. It works like a local device, and its availability and connection status follow the state of the host station. On the host station, a shared device shows the stations and apps that it is shared with, for example *Shared with Assembly Station*. While a device is connected, its status also shows where the connection comes from.

### Testing Devices {#testing-devices}

When [Developer Mode](/mendix-workstation/management-stations/#developer-mode) is enabled, you can test a device directly in the Workstation Client, without a Mendix app. This works like the **Test Your Station** page in Workstation Management. To test a device, click the **Test** icon ({{% icon name="flask-conical" %}}) next to the device in the **Devices** section.

The test view shows the following:

* The device type and device class.
* The availability, connection, and error status of the device.
* A log of the messages that are sent to the device (`<-`) and received from it (`->`), and of connection changes.

To communicate with the device, perform the following actions:

1. Click **Connect** or **Disconnect** to open or close the connection to the device.
2. Enter a message in the message field, and then click **Send** or press the **Enter** key. If the device is not connected yet, the Client connects first. If you send an empty message, the last message is sent again.

For the message syntax of each device type, see [Device Message Syntax](/mendix-workstation/device-syntax/).

#### Testing Cameras {#testing-cameras}

For camera devices, the test view also shows the following preconfigured test buttons, so you do not need to enter the commands manually:

* **Start camera** and **Stop camera** – Show or hide a live preview of the camera feed. If the camera has regions of interest, they are shown on the preview with their labels.
* **Take snapshot** – Capture one image with the camera, and show it next to the live preview.
* **Scan barcode** - Scan the current frame for barcodes once. Only works when **Enable Barcode Detection** is enabled for the camera in Workstation Management.
* **Start barcode detection** and **Stop barcode detection** - Continuously report the barcodes that enter and leave the frame. Only works when **Enable Barcode Detection** is enabled for the camera in Workstation Management.
* **Start motion detection** and **Stop motion detection** - Report when motion starts and stops in the frame. Only works when **Enable Motion Detection** is enabled for the camera in Workstation Management.
* **Help** - Show the available camera commands.

If a detection capability is not enabled, its buttons are disabled. To enable barcode or motion detection, edit the camera device in Workstation Management. For more information, see [Configuring Devices: Camera](/mendix-workstation/management-devices/#camera).

## Apps {#apps}

The **Apps** section shows the apps that are authorized for the station, with the address of each app and its connection status. An app shows as **Connected** when the Workstation Client has a connection to it, either from a browser on this computer, or to the app server when the app is a [bridge](/mendix-workstation/install-connector/#bridge) for shared devices. You can expand each app to see its details, such as its public key and bridge priority.

## Peers {#peers}

The **Peers** section shows the other stations that this station shares devices with, in either direction, and whether the Workstation Client is **Connected** to each of them. You can expand each peer to see its station ID and the devices that it is allowed to use. For more information, see [Configuring Devices: Shared Devices](/mendix-workstation/management-devices/#shared-devices).

## Remote Access {#remote-access}

When another station or an app server connects to a local device, the Workstation Client decides whether to allow it based on its remote access setting. The **Remote Access** row in the station details shows the current setting:

* **Manual approval** – The Client asks the user to allow each remote connection to a device. Click **Allow** to connect or **Deny** to refuse. This is the default setting.
* **Allow all** – The Client allows remote connections without asking. Use this setting for unattended computers. To use **Allow all**, choose one of the following options:

    * Register the Client from the command line with `--registration-token`. For more information, see [Registering Workstation Clients](/mendix-workstation/register/).
    * Select **Allow unattended remote device access** when you register the Client.

You can change the setting later only while [Developer Mode](/mendix-workstation/management-stations/#developer-mode) is enabled. For more information, see [Additional Actions](#additional-actions).

## Additional Actions {#additional-actions}

Click the **three dots** menu in the top right corner of the Workstation Client to perform any of the following actions:

* **Refresh** - By default, the Workstation Client operates in auto-refresh mode. That is, any changes made to the configuration in Workstation Management are immediately reflected in the Client. If you [disabled the Client's auto-refresh in Workstation Management](/mendix-workstation/management-settings/#auto-refresh), you can use the **Refresh** option to manually refresh the Client's configuration.
* **Allow all remote access** – When [Developer Mode](/mendix-workstation/management-stations/#developer-mode) is enabled and remote access requires approval, select this option to allow remote connections to devices without asking. You must confirm the change.
* **Require remote access approval** – When Developer Mode is enabled and all remote access is allowed, select this option to require approval for each remote connection again.
* **Deregister** - When [Developer Mode](/mendix-workstation/management-stations/#developer-mode) is enabled, you can select this option to deregister the Client from Workstation Management.
* **Management** - Selecting this option opens the **Workstation Management** portal in your browser.
* **Logs** - This option shows the Workstation Client logs, which you can use to help you troubleshoot any issues. For more information, see [Troubleshooting the Workstation Client](/mendix-workstation/troubleshooting-workstation-client/).
* **Diagnostics** - When [Developer Mode](/mendix-workstation/management-stations/#developer-mode) is enabled, you can select this option to view information about the available devices, credentials, station configuration, system info, and log levels, which you can use to help you troubleshoot any issues. For more information, see [Troubleshooting the Workstation Client](/mendix-workstation/troubleshooting-workstation-client/).

## Command-Line Options {#command-line-options}

You can start the Workstation Client from a terminal or a rollout script to register it, inspect it, or change where it stores its data. This is how the Client is registered during a bulk rollout. For more information, see [Registering Workstation Clients](/mendix-workstation/register/).

How you invoke the Client depends on the operating system:

* On Windows, call the executable by the path where the Workstation Client is installed, for example `& {path where the Workstation Client is installed} --help`.
* On Linux, call `mendix-workstation --help`.

The following options are available:

{{< expandable-table >}}

| Option | Environment variable | Description |
| --- | --- | --- |
| `--help` | | Print the available options and exit. |
| `--version` | | Print the version of the Workstation Client and exit. |
| `--registration-token` | `REGISTRATION_TOKEN` | Register the computer with the given registration token. Accepts both single and bulk registration tokens. For more information, see [Registering Workstation Clients](/mendix-workstation/register/). |
| `--diagnostics` | | Run diagnostics and print the result to the standard output as JSON. Pass `all` to run every diagnostic, or a comma-separated list of the diagnostics to run. |
| `--log-level` | `LOG_LEVEL` | The level of detail that the Client logs. Use one of `error`, `warn`, `info`, or `debug`. Use `silent` to disable logging. The default value is `debug`. |
| `--user-data-dir` | `USER_DATA_DIR` | The directory in which the Client stores its configuration, logs, session data, and crash dumps. |
| `--background` | | Start the Client without showing its window. The Client uses this option when it starts automatically after system startup. For more information, see [Autostart Configuration for the Workstation Client](/mendix-workstation/autostart-configuration/). |

{{< /expandable-table >}}

Options that accept an environment variable can be set either way. A value passed on the command line takes precedence over the environment variable.

### Running Diagnostics {#diagnostics-option}

The `--diagnostics` option accepts the following values, either individually, as a comma-separated list, or through the value `all`:

* `clientId` - The identifier that this Client reports to Workstation Management.
* `credentials.json` - The credentials with which the Client authenticates against Workstation Management. The API key is redacted.
* `log` - The active log level and the number of messages logged per level.
* `management` - Whether the Client is connected to Workstation Management, for how long it has been connected, and any connection errors.
* `station.json` - The station configuration that the Client last received.
* `system` - Version, host, platform, locale, proxy configuration, and resource usage of the computer running the Client.

The result is printed as a JSON object keyed by diagnostic name:

```json
{
  "log": {
    "level": "debug",
    "counts": { "error": 0, "warn": 0, "info": 0, "debug": 0, "trace": 2 }
  }
}
```

The same information is available in the Client through the **Diagnostics** option, which requires Developer Mode.

### Log Level and the Workspace Setting

The `--log-level` option applies from the moment the Client starts. As soon as the Client has retrieved its configuration from Workstation Management, the workspace **Log Level** setting determines what is written to the log files instead. For more information, see [Configuring Settings](/mendix-workstation/management-settings/).

Unless Developer Mode is enabled for the station, the workspace setting also caps the level that the Client prints to the terminal. When the requested level is overruled, the Client logs a warning stating which level it fell back to.

### Running Commands Against a Running Client

Only one instance of the Workstation Client runs at a time. If you pass `--registration-token` or `--diagnostics` while the Client is already running, the command is handed to the running instance, and its result and log messages are printed in the terminal where you issued the command. The Client exits with a non-zero status when the command fails, so you can act on the result in a rollout script.
