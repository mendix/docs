---
title: "Mendix Workstation Release Notes"
linktitle: Mendix Workstation
url: /releasenotes/workstation/
description: "Release notes for updates to the Mendix Workstation"
weight: 40
cascade:
    - numberless_headings: true
---

These release notes cover changes made to the [Mendix Workstation](/mendix-workstation/).

## 4.5.0

### Release date: December 17, 2026

### Workstation Management

#### New Features

* Device sharing – A station can now use a device that is hosted by another station in the same workspace. Use **Add Shared Device** on a station page to add a shared device. Both stations need Workstation Client 4.5.0 and an app that is configured as a bridge. For more information, see [Sharing Devices Between Stations](/mendix-workstation/management-device-sharing/).
* Bridge Priority – You can now set a **Bridge Priority** for an app. A positive value lets stations connect through that app, and lower values are preferred. This requires Workstation Connector 4.5.0. For more information, see [Managing Apps: Bridge Priority](/mendix-workstation/management-apps/#bridge-priority).
* Workspace key – Each workspace now has a key that signs station certificates. Use **Rotate Key** in the workspace settings to replace it, which regenerates every station certificate. For more information, see [Configuring Workspaces: Rotating the Workspace Key](/mendix-workstation/management-workspaces/#rotate-key).
* Regions of interest – Camera devices now support regions of interest (ROIs). After you upload a camera image, you can add, rename, and delete ROIs. ROIs are saved with the camera device and are included in station export and import. For more information, see [Configuring Devices: Regions of Interest](/mendix-workstation/management-devices/#regions-of-interest).
* Region-specific camera settings – You can now configure settings for each region of interest of a camera device.
* Camera snapshots – You can now retrieve a camera snapshot from the Workstation Client to make it easier to define regions of interest.
* Station export – A central page for exporting a station now offers copying the text manually, a **Copy to Clipboard** button, and a **Download File** button.

#### Improvements

* Siemens Design Language – We updated Workstation Management to the Siemens Design Language.

#### Bug Fixes

* We fixed an error that occurred when enabling or disabling an app on a station.
* We removed station names from deregistration error logs.

### Workstation Client

#### New Features

* Device sharing – A station can now use devices that are hosted on another station in the same workspace, as set up in Workstation Management. Shared devices appear next to local devices and work with the same Workstation Connector API. Stations do not need a direct network connection to each other. Shared device traffic goes through an app that acts as a bridge, and it is end-to-end encrypted between the stations, so the bridge app cannot read it. Barcode and motion detection of a shared camera work over the bridge, but its live feed only works when both stations are on the same local network. For more information, see [Sharing Devices Between Stations](/mendix-workstation/management-device-sharing/).
* Apps and Peers views – The Client now shows each configured app and peer station, and whether it is connected. The device list shows who a device is shared with and where it is connected from. For more information, see [Using the Workstation Client: Apps and Peers](/mendix-workstation/use-client/#apps-and-peers).
* Remote access approval – By default, the user of the hosting station must now allow each remote connection to a local device. Registering from the command line, or selecting the new **Allow unattended remote device access** option, allows all remote access without asking. You can only change this setting later while developer mode is enabled. For more information, see [Sharing Devices Between Stations: Remote Access Approval](/mendix-workstation/management-device-sharing/#remote-access-approval).
* Regions of interest – The Client now supports regions of interest and region-bound camera settings, and runs change detection based on the configured regions of interest.

#### Improvements

* Device state updates and connection recovery are more reliable.
* Dependency updates – We updated the dependencies of the Workstation Client.
* Diagnostics privacy – The Client now anonymizes potential personally identifiable information (PII) in print and card reader diagnostics before it sends them to Workstation Management at the request of a workspace admin.

### Workstation Connector

#### New Features

* Bridge – Your app can now act as a bridge that relays shared-device connections between Workstation Clients in the same workspace. Relayed traffic is end-to-end encrypted between stations, and the app cannot read it. To enable bridging, call `StationConnector._USE_ME.ASU_StationConnector_Initialize` from your app's after-startup microflow, and then set a **Bridge Priority** for the app in Workstation Management. Apps that do not do this keep working as before. For more information, see [Developing an App with the Workstation Connector: Acting as a Bridge](/mendix-workstation/develop-app/#bridge).

#### Improvements

* Bridge connections – Workstation Clients connect outbound to the app at `/ws/workstationClient`, so stations need no inbound ports. Built-in limits on connections, sessions, message size, and throughput protect the app runtime.
* App key pair – Generating a new app key pair now also updates the bridge key, and connected Clients reauthenticate.
* Jackson dependency – StationConnector now depends on Jackson 2.21. It is included in `userlib` on Mendix 9 and declared as a managed dependency on Mendix 10 and later.

## 4.4.0

### Release date: November 19, 2026

### Workstation Management

#### Improvements

* Dependency security and updates – We updated the dependencies of Workstation Management to address common vulnerabilities and exposures (CVEs).
* Private management – We upgraded Private Workstation Management to Mendix 11.12.6.

### Workstation Client

#### Improvements

* Dependency security and updates – We updated the dependencies of the Workstation Client to address common vulnerabilities and exposures (CVEs).

#### Bug Fixes

* We fixed an issue where Workstation Client processes kept running after quitting when the **Detect Card Readers** option was enabled.
* We fixed a crash that occurred when disconnecting from a card reader.
* We fixed an error that occurred when disconnecting from a TCP client.

## 4.3.2

### Release date: October 23, 2026

### Workstation Commons

#### Bug Fixes

* Build and deployment – We fixed a bug that would cause compilation errors when using the Workstation Commons module in Studio Pro 11.

### Workstation Starter App

* Updated dependency version – We updated the Starter App to use Workstation Commons 4.3.2. This prevents errors when upgrading to Studio Pro 11.

## 4.3.1

### Release date: October 14, 2026

### Marketplace

#### New Modules

* Workstation Starter App – The new [Workstation Starter App](https://marketplace.mendix.com/link/component/308268) gives you a foundation for building an app connected to peripheral devices, so that you do not have to build the complete structure from scratch. It includes the following:

    * A Peripheral Template module, which is the recommended starting point for device-specific logic. It provides the structure for a peripheral device connected through the Workstation Connector, and keeps the hardware-specific behavior separate from the business logic.
    * An Admin Center to manage the station and its connected devices, including the station status, device connectivity, and runtime setup.
    * An example implementation that shows the basic flow of using the device data in the app.

## 4.3.0

### Release date: October 8, 2026

### Workstation Management

#### New Features

* Camera devices – We added a new *camera* connection type to configure USB cameras and webcams. For more information, see [Configuring Devices: Camera](/mendix-workstation/management-devices/#camera).
* Client diagnostics – We added the option to retrieve the diagnostics of the Workstation Client of a station, without access to its computer. For more information, see [Managing Stations: Client Diagnostics](/mendix-workstation/management-stations/#client-diagnostics).
* Card reader devices – We added a new *card reader* connection type to configure card readers by their name, in addition to detecting them automatically. For more information, see [Configuring Devices: Card Readers](/mendix-workstation/management-devices/#card-readers).

#### Improvements

* Developer mode – Turning off developer mode now requires Workstation licenses. For more information, see [Managing Stations: Developer Mode](/mendix-workstation/management-stations/#developer-mode).

#### Bug Fixes

* We fixed an issue where refreshing the **Test Your Station** page did not reflect the latest state of the workspace settings and station configuration on the Workstation Client.
* We fixed an issue where a local user whose email address contained uppercase letters could not be found when adding them to a workspace.

### Workstation Client

#### New Features

* Client diagnostics – The Workstation Client now provides its diagnostics to Workstation Management. For more information, see [Managing Stations: Client Diagnostics](/mendix-workstation/management-stations/#client-diagnostics).
* Camera devices – We added support for USB cameras and webcams, including barcode and motion detection. For more information, see [Device Message Syntax: Camera](/mendix-workstation/device-syntax/#camera).
* Device testing – We added a test view to the Workstation Client to test devices directly on the computer, like the **Test Your Station** page in Workstation Management. For more information, see [Using the Workstation Client: Testing Devices](/mendix-workstation/use-client/#testing-devices).

#### Improvements

* Credential storage – The Workstation Client now encrypts its API key at rest with the secret store of the operating system. Existing API keys are encrypted automatically after the upgrade. This has the following implications:
    * Potentially breaking change – The Workstation Client now requires a secret store of the operating system and does not start without it. On Linux, ensure that a keyring is available. For more information, see [Troubleshooting the Workstation Client: Safe Storage Is Unavailable](/mendix-workstation/troubleshooting-workstation-client/#safe-storage-unavailable).
    * In some scenarios, such as copying the configuration folder to another computer or downgrading the Client, the Workstation Client must be registered again. For more information, see [Troubleshooting the Workstation Client: Client Must Be Registered Again](/mendix-workstation/troubleshooting-workstation-client/#client-registered-again).

### Workstation Commons

#### New Features

* Camera functions – We added functions for barcode scanning and motion detection with camera devices. For more information, see [Workstation Commons: Camera](/mendix-workstation/commons/#camera).
* Printing functions – We added functions to print plain text, raw printer commands, and PDF documents. For more information, see [Workstation Commons: Printer](/mendix-workstation/commons/#printer).
* Message parsing – We added functions that convert the messages received from Bluetooth, camera, card reader, file, and printer devices into Mendix objects. For more information, see [Workstation Commons: Parsing Messages](/mendix-workstation/commons/#parsing-messages).
* General utilities – We added functions to encode and decode Base64 content. For more information, see [Workstation Commons: General Utils](/mendix-workstation/commons/#general-utils).

#### Improvements

* Request and SendMessage – Every device operation is now available as a request, which waits for the response of the device, and as a message, which is sent without waiting. For more information, see [Workstation Commons: Request and SendMessage](/mendix-workstation/commons/#request-sendmessage). This has the following implications:
    * Breaking change – We renamed the existing Device Utils functions to their `Request` or `SendMessage` names. For example, `Printer_Print` is now `Printer_RequestPrint`, and `BLE_Read` is now `BLE_SendRead`. Update the calls in your app after upgrading the module.
    * Breaking change – We removed the `CardReader_TransmitAPDU` function.

#### Bug Fixes

* We fixed an issue where long messages in the device logger were not wrapped.

## 4.2.1

### Release date: September 16, 2026

### Workstation Client

#### New Features

* Keyboard wedge devices – We added keyboard wedge support for Linux.

#### Bug Fixes

* We fixed an issue with the mapping of the keyboard layouts that resulted in incorrect interpretation of keyboard inputs.

### Workstation Commons

#### Bug Fixes

* We included a missing dependency on the sticky scroll widget.

## 4.2.0

### Release date: September 10, 2026

### Workstation Management

#### New Features

* Keyboard wedge devices – We added a new *keyboard wedge* connection type to connect with devices sending data as keyboard strokes. This connection enables basic integration with input devices like barcode scanners, RFID readers, or measurement devices. For more information, see [Configuring Devices: Keyboard Wedge](/mendix-workstation/management-devices/#keyboard-wedge).

#### Improvements

* Station creation – We added the option to create a new station by copying an existing station. For more information, see [Managing Stations: Creating a New Station](/mendix-workstation/management-stations/#create-station).
* Station details – The station details now display if there is a live connection to a Workstation Client on a registered computer.  
* Adding devices – We improved the UX of the **Add Device** wizard when selecting a connection type.
* Registering computers – When clipboard permissions are disabled in the browser, the registration key is instead fully displayed in a text area.
* Private management – We made the following improvement to Private Workstation Management:

    * We made it easier to see if a specific SSO configuration was created at runtime or deploy time. A warning appears when editing a deploy-time configuration at runtime.
    * To provide more flexibility when switching SSO protocols, we made it possible to edit SSO users and their principal attributes.
    * We fixed some UI issues in the navigation and the SAML metadata popup window.
    * We added the missing default attribute mapping for Display Name in the SAML configuration.
    * We upgraded Private Workstation Management to Mendix 11.12.4.

#### Bug Fixes

* We fixed an issue where the **Workspace Settings** page would freeze after closing the **Log Level**, **Retention Policy**, and **Client Update Check Interval** dialogs.
* We fixed *uncontrolled input* warnings that would appear in the console.

### Workstation Client

#### New Features

* Keyboard wedge connector – The Workstation Client can now receive On Event messages from input devices sending data as keystrokes wherever the current focus is, for example, in the web app or in an input field.

#### Improvements

* Registering computers – We improved computer registration to prevent accidental double submissions. We also added a **Registering...** indicator while the request is in progress.

### Workstation Connector

#### Improvements

* UX improvements – We added new toolbox icons for all exposed Javascript actions that dark-mode compatible and aligned with the icons in Studio Pro.

### Marketplace

#### New Modules

* Workstation Commons – The new Workstation Commons module contains a collection of nanoflows and snippets commonly used when building an app connected to peripherals devices, including the following:

    * A high-level nanoflow to simplify the interface with smartcard readers, Bluetooth, printers and file devices
    * Nanoflows to manage connecting and disconnecting to and from devices
    * A logger to display the raw device messages in your app
    * Snippets to display information about the station, device, and device state.

* Private Workstation Management is now available as a [Mendix Portable Runtime](/developerportal/deploy/portable-app-distribution-deploy/) package.

## 4.1.0

### Release date: August 13, 2026

### Workstation Management

#### New Features

* Enhanced system information – Workstation Management can now receive and display additional system information from clients, including the specific client type.

### Workstation Client

#### New Features

* Improved client reporting – The client now sends detailed installation information (**Client Type**) to the Management system, providing better visibility into your deployment.
* Consistent device states – We refactored how devices are managed to ensure they consistently report their status as available, connected, or in an error state.

#### Improvements

* Enhanced Bluetooth reliability – Bluetooth devices now actively scan (poll) for status updates, and peripherals not seen within 30 seconds are automatically marked as unavailable. Connect can now be aborted through disconnecting. Disconnects are no longer marked as an error. Scanning state and seen devices are now visible in diagnostics.
* Card reader – Card connection failure no longer results in an error and make the device unusable.
* Improved printer status – Printers now actively poll to keep their availability status up-to-date.
* Serial device polling – Serial devices now poll for status whenever a device is not connected, ensuring you always have the latest availability information. Disconnects are no longer marked as error.
* TCP client validation – TCP client connections now include a 10-second timeout, can be aborted through disconnecting, and include validation to ensure the host and port are correctly configured.
* Configuration warnings – The system now provides warnings if it detects potentially incorrect serial or TCP delimiter configurations, helping you avoid setup issues.

### Workstation Connector

#### Bug Fixes

* Connection stability – Fixed an issue that occasionally prevented the connector from successfully reconnecting to devices after a period of Workstation Client downtime.

## 4.0.0

### Release date: July 16, 2026

{{% alert color="info" %}}
We are thrilled to announce the General Availability (GA) release of our Workstation Management solution. This release brings significant new capabilities, especially around printer management, usage reporting, and introduces the option for private hosting.
{{% /alert %}}

### Workstation Management

#### New Features

* Default printer usage – You can now create a printer device without specifying a name. The Workstation Client will then automatically connect to the default printer as defined by the operating system, simplifying printer setup.
* PDF Printing Support (Windows) – We added support for PDF printing on Windows Workstation Clients, expanding your printing capabilities.
* Enhanced usage report filters – The usage report now includes a workspace environment type filter (Test, Acceptance, or Production). This allows for more granular analysis of Workstation usage across different stages of your deployment.
* More accurate usage metrics – We refined the usage report by switching unique client counting from Station ID to Client ID and added an environment-type filter. This provides more precise and insightful usage data.
* Downloadable company usage report – You can now download the company usage report, making it easier to analyze and share your Workstation usage data offline.
* Device class and station group management – We introduced full Create, Read, Update, and Delete (CRUD) capabilities for device classes and station groups. Newly created station groups and device classes are automatically selected during station creation, editing, or acceptance, streamlining your workflow.

#### Improvements

* Dependency security and updates – We fixed some vulnerabilities in dependencies, and updated the modules to enhance security and performance.

#### Bug Fixes

* We fixed a bug that occurred with trailing whitespace in the URLs of imported applications within JSON files, ensuring smoother app imports.

### Private Workstation Management

#### New Features

* Self-hosting option – With this GA release, we are introducing Private Workstation Management, providing you with the option to self-host the management solution. This offers greater control and flexibility over your deployment.

{{% alert color="info" %}} This feature is currently available to participating customers. For more information, contact your Technical Account Manager, Specialized Account Executive, or Partner Contact. {{% /alert %}}

### Workstation Client

#### New Features

* Anonymized Client ID reporting – The Workstation Client now generates and sends an anonymized Client ID, derived from the machine's hardware/OS identifier, to the Management server. This enables more accurate and privacy-conscious usage metrics.
* Single WebSocket connection for multiple devices – The Workstation Client can now connect to multiple devices over a single WebSocket connection, improving efficiency and reducing overhead.
* New `SendDeviceRequest` API Support – The client now supports the new `SendDeviceRequest` API, allowing for more direct and streamlined communication with devices.

#### Bug Fixes

* We fixed some issues with non-UTF-8 delimiter or suffix encoding in serial, TCP-IP client, and TCP-IP server devices, ensuring reliable data transmission.

### Workstation Connector

#### New Features

* Single WebSocket communication – The Workstation Connector now supports communication over a single WebSocket connection, enhancing performance and simplifying network configurations in the future.
* New `SendDeviceRequest` JSA – A new SendDeviceRequest JSA (JavaScript API) has been introduced. This API returns the device response or error directly, and the request is not passed to the onMessage channel. This feature is applicable only on devices that support requests and requires Workstation Client 4.0 or later for full usage.

## 3.8.0

### Release date: June 18, 2026

### Workstation Management

#### New Features

* Workspace Usage Reports – You can now view detailed usage reports that show how Workstations are being used across your different workspaces and company. This helps you understand and optimize your Workstation deployment.
* Automated Usage Metrics Collection – Workstation Clients now automatically report their daily active usage to the server, tracking which stations were used and on which days. This data powers the new usage reports, giving you valuable insights without extra effort.
* Printer Device Support – We added full support for setting up and managing new printer device types directly within the Management UI. This expands the range of peripherals you can integrate with your Workstations.
* Manual Bulk Configuration Push – A new **Sync Clients** button has been added to the station overview page, allowing you to manually sync client configurations for workstations that are out of sync. This provides a quick way to ensure all clients have the latest settings.
* Workspace Environment Types – Workspaces can now be assigned an environment type (Test, Acceptance, Production) when created, and this can be changed in the workspace settings. This helps you better organize and manage your different development and deployment stages.
* Serial Device Detection by pnpId – We added support for detecting serial devices using their pnpId. This provides another robust method for reliably identifying and connecting to serial devices.

#### Improvements

* Streamlined Station Detail Page – The station detail page UI has been improved by making options like **detect card reader** and **dev mode edit** less prominent. This declutters the interface and highlights the most frequently used settings.

### Workstation Client

#### New Features

* Printer Device Support – The Workstation Client now fully supports the new printer device type. This means your Workstation Clients can seamlessly interact with configured printers.

    {{% alert color="info" %}}Only raw text and label printers are supported.{{% /alert %}}

* New Diagnostics Page – A new Diagnostics page is available on the Client (when developer mode is enabled). This page displays crucial information like available printers, serial ports, card readers, credentials, station configuration, system info, and log levels, making troubleshooting much easier.
* Serial Device Detection by pnpId – The client now supports detecting serial devices using their pnpId. This enhances the reliability of connecting to serial devices, especially in environments where port assignments might change.

#### Fixes

* Studio Pro Login Blocked – Fixed an issue where the client blocked sign-in to Studio Pro when six or more devices were configured, due to an overlap in port usage. Studio Pro users can now sign in without issues, regardless of the number of configured devices.

### Workstation Connector

#### Improvements

* Improved Get/Create Device Action – The `Get/Create Device` action now returns an empty object instead of throwing an error when no matching device is found. This makes your custom integrations more robust and prevents unexpected crashes.

## 3.7.0

### Release date: May 21, 2026

### Workstation Management

#### New Features

* Smart configuration updates (auto-refresh) – You can now choose if your workstation configurations should automatically update when changes are made, or if you prefer to trigger updates manually. This gives you more control and ensures your workstations always have the correct settings with less effort.
* Real-time workstation status – The Workstation Management UI now shows the live configuration status of each Workstation Client, letting you quickly see if a workstation is **Up to Date** or **Outdated**. This provides immediate insight into your deployment's health.
* Enhanced Serial Device detection settings – You can now configure Workstation Management to identify your serial devices using more reliable information like their Friendly Name, Serial Number, or Manufacturer. This helps your Workstation Clients reliably find and connect to the correct serial device, even if its port number changes.

#### Improvements

* Configurable auto-refresh behavior – We provided options for how auto-refresh works, including default settings for workspaces and how clients respond in both automatic and manual modes. This allows for flexible management of your workstation configurations.

#### Fixes

* UI inconsistencies – We fixed several visual inconsistencies in the Management UI, particularly improving the display and user experience when using dark mode. This makes the interface cleaner and more consistent for everyone.

### Workstation Client

#### New Features

* Automatic Client startup – The Workstation Client application now automatically launches silently in the background when your system starts up. This ensures your workstations are always ready to go without needing manual intervention after a reboot.
* Smart Serial Device finder – The client can now use the Friendly Name, Serial Number, or Manufacturer to find and connect to serial devices. This means your client can reliably connect to the right device even if its assigned port changes.

#### Improvements

* Granular configuration change response – The client now handles configuration changes more smoothly and with less downtime. This means your stations will experience fewer interruptions and apply new settings more efficiently.

## 3.6.1

### Release date: April 28, 2026

### Workstation Management

#### Fixes

* We fixed an issue where, due to security hardening, it was not possible to refresh the configuration of a Workstation Client which was originally registered with an earlier version of Workstation Management.

## 3.6.0

### Release date: April 23, 2026

### Workstation Management

#### New Features

* We enhanced the **Test Your Station** page with more granular functions to test, validate and troubleshoot communication with devices. This includes more connection states, a **Connect** and **Disconnect** button, and communication logs. You can also switch between devices to test multiple devices.
* Single computer registration keys are now valid for one hour. The keys are displayed and visible to all authorized users.
* The maximum time window for bulk registration keys is limited to three months.
* We improved the **Station management** user interface for a more intuitive use experience.

#### Fixes

* To support advanced use cases when preparing station configurations on multiple computers, we fixed an issue which prevented stations from being edited when multiple stations shared the same computer name. Computer names for stations within the same workspace are no longer required to be unique.

{{% alert color="info" %}}
If more than one station is found for a given computer name during bulk registration, the system now automatically creates an *Unassigned computer* instead of attempting an automatic assignment. This ensures that you can manually select the correct station configuration, preventing unintended assignments.
{{% /alert %}}

* We fixed an issue where the login dialog was opened after a session time-out.

### Workstation Client

#### Fixes

* We addressed some minor issues within the Bluetooth functionality, including improved handling of Bluetooth protocol errors to prevent unexpected behavior.
* We fixed a crash that could occur during window movement if the client configuration was not writable, improving the application stability.
* We updated the underlying dependencies for the Smart Card reader functionality, enhancing stability and compatibility.

### Workstation Connector

#### New Features

* We added a number of other new nanoflows, JavaScript actions, and widgets to simplify the creation of custom, reusable peripheral modules for your organization: 

    * Manage peripheral object creation and initialize peripheral objects using the new `GetCreateDevice` action. You can configure callbacks on connection, on message, and on disconnection.
    * Trigger application level logic on device events with new widgets. Handling peripheral events no longer requires changing peripheral modules.
    * Manage events in a nanoflow with the new `SubscribeToObjectChanges` and `WaitForObjectChanges` nanoflow actions.
    * Benefit from easier configuration of common use cases with the new `ConnectDevice`, `SendDeviceMessage` and `WaitForDeviceMessage` nanoflow actions.

For more information, see [Nanoflows](/mendix-workstation/develop-app/#javascript-actions) and [Widgets](/mendix-workstation/develop-app/#widgets).

#### Improvements

* The **Model Peripheral** entity is now a specialization of the **Device** entity and no longer requires association.
* Calling `GetStation` is no longer required to initiate the Workstation Connector. It is only required to read the station configuration.

#### Fixes

* We removed the `Station_User` association. Object garbage collection is now handled internally, leading to more robust object management.
* We fixed an issue related to the timing of initial connections.
* We fixed an issue where devices were sometimes discovered with a delay.

#### Deprecations

* We deprecated the following actions:

    * `SendMessage` – Deprecated in favor of `SendDeviceMessage` and `WaitForDeviceMessage`
    * `SubscribeToMessages` – Deprecated in favor of `GetCreateDevice`
    * `SubscribeToErrors` – Deprecated in favor of `GetCreateDevice`

    The deprecated actions are longer exposed as nanoflows and have been moved to the `_USE_ME/Deprecated` folder.

## 3.5.0

### Release date: March 12, 2026

### Workstation Management

#### New Features

* Updated access controls for Computer Admin role – The Computer Admin role now has updated access permissions, allowing them only to read and view existing bulk registration tokens and their associated details.

* Improved UI for bulk registration token management – We updated the user interface for managing bulk registration tokens, enhancing the overall user experience and making it more intuitive to work with.

#### Fixes

* Unassigned computers excluded from station export – We fixed an issue where unassigned computers were incorrectly included in station exports. Now, unassigned computers are no longer exportable as stations and will not appear in the list of stations available for download, ensuring cleaner and more accurate exports.

* Duplicate station naming in single import – The single import behavior has been updated to accept duplicate names by automatically adding a numeric suffix when a station with the same name is imported, ensuring unique identification and smoother workflow. We addressed an issue where empty stations were unintentionally created.

### Workstation Client

#### Fixes

* Robust remote deregistration error handling – We fixed an issue where an uncaught error pop-up could occasionally appear if Workstation Management crashed immediately after a remote deregistration of a station. This ensures a more stable and resilient client experience.

## 3.4.0

### Release date: February 12, 2026

### Workstation Management

#### New Features

* Enhanced bulk registration process – We improved the bulk registration experience to make managing multiple workstations even more efficient and intuitive.

    * New unassigned stations list – If a newly registered station cannot be automatically matched with a preconfigured station, it now appears in the new **Unassigned Stations** list. Before you can edit these unassigned stations, you must first either accept or manually assign them, giving you better control over station assignments.
    * Code snippet copier – To simplify the registration process from the terminal, we added a convenient code snippet copier, making the process quicker and less prone to errors.
    * Reopenable registration token – You can now reopen and copy the registration token if you need to access it again after initial generation.
    * Token expiration banner – A clear banner now displays if your registration token has expired, helping you stay informed and avoid registration issues.

* Advanced station import options – We enhanced the station import process by providing more robust options for handling duplicate stations. When importing, you can now specify how you want to manage existing named stations. The following options are available:
 
    * **Ignore** – Existing stations will not be updated or imported.
    * **Duplicate** – A new station will be created with a suffix number.
    * **Replace** – The existing station will be entirely replaced by the imported one.
    * **Merge** – This option allows for a more granular approach. If you choose to merge, you can then decide whether to ignore, replace, or duplicate individual duplicate devices.

#### Fixes

* **Add Device Configuration** dialog stability – We fixed a bug that was causing the **Add Device Configuration** dialog to close unexpectedly, ensuring a smoother configuration experience.
* Improved import summary UI – We reworked the import summary UI for better usability and user experience, providing clearer and more intuitive feedback on your import operations.

#### Known Bugs and Limitations

* Linux terminal registration errors – When registering clients from the terminal on Linux, users may encounter misleading error messages. Despite the error messages, the registration process itself is successful. 
* Manual refresh required for UI updates – To display the most up-to-date information, you must currently refresh the token expiration banner and the unassigned stations list manually by using the **Refresh** button.

### Workstation Client

#### New Features

* Automatic client reset on deregistration – To ensure a clean state and seamless management, the client now automatically resets itself when it is deregistered from Workstation Management.
* Improved handling of unknown computer status – When a computer is not matched to an available station, the client now displays a **Waiting** message, indicating that the system is awaiting configuration.

#### Fixes

* Uninstallation cleanup – We resolved an issue where the *Mendix Workstation* folder was not being completely removed during uninstallation. This fix ensures a cleaner uninstallation process.
* Error handling for bulk registration – We fixed an error that occurred when attempting to bulk re-register an unassigned station from PowerShell, leading to a more robust registration experience.
* Special character display in license agreements – We fixed an issue that caused special characters to display incorrectly within the license agreement. All text is now rendered accurately.
* Flexible BLE characteristic matching – We resolved an issue where BLE characteristics and services were case-sensitive and did not accept standard UUID formats. Now, BLE characteristics can be specified in uppercase and can contain dashes, providing greater flexibility and compatibility. For example, `EF680301-9B35-4933-9B10-52FFA9740042` will now be correctly recognized.

## 3.3.0

### Release date: January 8, 2026

### Workstation Management

#### New Features

* Automatic suffixing for duplicate workstations – To make managing your workstations even smoother, we implemented automatic suffixing for imported workstations that have duplicate names. This helps prevent naming conflicts and keeps your environment tidy.
* Feedback module replaced by the new Forum Space – We removed the Feedback function in the Workstation Management. Don't worry, your voice is still incredibly important to us! Please share your questions, ideas, and feedback in the new dedicated [Mendix Community Space for Mendix Workstation](https://community.mendix.com/link/spaces/mendix-workstation-client). This change will help us centralize discussions and provide better support.
* Special characters in workspace names – You can now use special characters in your workspace names, giving you more flexibility and personalization.
* Unique auto-accepted computer names – We added a uniqueness validation to the **Auto-Accepted Computer Name** field used for bulk registration. This ensures that each computer name is distinct, preventing potential conflicts during the registration process.

#### Fixes

* Enhanced export and import experience – We revised the UI for the import and export process for a better user experience.
    * The **Select individual stations** dropdown has been reworked for better usability.
    * The **Import summary** now provides clearer insights into your import operations.
* Runtime error prevention – We addressed and fixed several issues that were causing runtime errors, leading to a more stable experience.
* Duplicate application prevention during import – We resolved a bug that caused applications to be duplicated when importing stations. Now, when importing stations that reference an application, the system checks for existing applications with the same identifying properties (like URL and Public Key). If an application already exists, it is reused, preventing unnecessary duplicates and ensuring a cleaner application registry.
* Input validation for station creation – We fixed an issue in the station creation process where clicking **Continue** with an empty input field could lead to an error. The process is now more robust.

### Workstation Client

#### Fixes

* File name emission for the file connector – We resolved an issue where the file connector was not returning the changed file name when subscribing to file changes. Now, when you subscribe to a file path, the file connector correctly emits the specific file names on file change events, providing more precise information.

## 3.2.0

### Release date: December 4, 2025

### Workstation Management

#### New Features

##### Exporting and Importing Station Configuration

You can now export the configurations of a list of stations from a workspace to a file and import them into the same or a different workspace. This feature includes options to export all stations, with or without applications and devices.

{{% alert color="info" %}}
This feature is available only for accounts which have a license for Mendix Workstation.
{{% /alert %}}

##### Remote Workstation Client Refresh

On the **Station** page, have added a new **Refresh Client** action. You can use this action to remotely trigger a refresh of a Workstation Client's configuration.

#### Fixes

* Dark mode display – We resolved some display issues which could occur when using Workstation Management in dark mode.
* Workspace sorting – We corrected an issue affecting the sorting behavior of workspaces.
* Application configuration duplication – We fixed a problem that could lead to users inadvertently creating duplicate application configurations by adding a space before or after the key or URL.

#### Known Bugs and Limitations

* Importing duplicate app configurations – Attempting to import a configuration that includes applications already defined (for example, with an existing URL and Public Key) results in UI errors.

{{% alert color="info" %}}
To work around this issue, you can can import the configuration by excluding the applications and then manually setting them up afterward.
{{% /alert %}}

* Indistinguishable station duplicates – Importing the same station multiple times creates duplicates that are currently not distinguishable within the system.
* Duplicate application creation on import – When importing multiple stations that all use the same application, and applications are included in the import, the application is created multiple times (once for each station).

### Workstation Client

#### New Features

##### Configuration Refresh on Launch

Upon each launch, the Workstation Client now automatically checks for updates to its configuration, ensuring it is always running with the latest settings.

##### Automatic Client Reset

The Workstation Client automatically resets on the next refresh when its associated computer is unregistered from Workstation Management.

#### Fixes and Other Changes

* Linux ARM64 executable name – For improved consistency, we removed the spaces from the executable name of the Workstation Client (Linux ARM64 version).
* Bluetooth LE device discovery – We addressed an issue where the discovery process for Bluetooth LE devices did not correctly recognize the full device name, which previously led to failed connection attempts. The Workstation Client now accurately matches Bluetooth BT advertisement names.

### Workstation Connector

#### Fixes

* Refresh of the updated device list – We fixed an issue where updates to the device list were not immediately sent to the web application after a configuration update, requiring a manual refresh. The list is now updated immediately.

## 3.1.0

### Release date: November 7, 2025

### Workstation Management

### New Features

#### Copying Station Configuration

You can now copy the station configuration to the clipboard, or download it to a file. When creating a new station, it can be generated from either the copied configuration, or the downloaded file. All properties of the copied station are duplicated, including associated apps, station groups, and device classes. The registered computer is not copied, and newly created stations are set to **No computer registered**.

#### Fixes

* We fixed an issue in Workstation Management where the side panel for device editing would not open or required a second click to open, particularly noticeable on slow networks.

#### Known Bugs and Limitations

* When creating a station from a copy, the associated applications are created even if the user does not have the necessary workspace permission to create apps.

### Workstation Client

#### Improvements

* We made system logs more readable and concise, simplifying the process of monitoring activity and troubleshooting any potential issues.

#### Fixes

* Computer registration: We fixed an issue where the Workstation Client could not connect to Workstation Management over a network connection that required a certificate. With this new release, the Workstation Client now uses the client operating system's certificates to establish a connection with Workstation Management.
* smart card reader interface: We fixed an issue in the Workstation Client where the client would freeze if **Detect card readers** was enabled and the operating system's smart card service was stopped.
* Bluetooth LE interface: We fixed issues in the Workstation Client and Connector when subscribing to Bluetooth properties. Wait and sleep times between subscriptions are no longer required, and multiple series of subscriptions and unsubscriptions are supported.

## 3.0.0

### Release date: September 25, 2025

{{% alert color="info" %}}
This is a Limited Availability release of Mendix Workstation.

Mendix Workstation is available for all Mendix users for development use. 

Mendix Workstation is [Limited Availability](/releasenotes/release-status/#limited-availability) for production use. Support is provided according to your Mendix SLA if you purchased a Workstation license. If you want to take Mendix Workstation into production, contact your Technical Account Manager, Specialized Account Executive, or Partner Contact to see what arrangements are possible. Without a license you can use the Mendix Workstation for development, but workspaces are individual and cannot be shared.
{{% /alert %}}

### Improvements

#### Logging Is Configurable in Workspace Settings

The level of logs written to log files and visible in the client is configurable in workspace Settings. You can configure the following:

* Log level: Info, Warn, Error, Debug.
* Log retention policy: Maximum log folder size (in MB) and maximum number of stored days.

The workspace log level is overridden to *Debug* for a station configured in developer mode.

#### Editing Devices in the Side Panel

When editing a device, device settings are edited in a side panel. It makes device configure easier as all setting parameters are in one view and other device configurations can be viewed while editing.

### Known Bugs and Limitations

* Windows Workstation Client hangs when smart card reader detection is enabled and the *Smart Cards for Windows Service* is disabled.
* The Workstation Client window is not visible when opened on a secondary screen and the secondary screen is no longer available.

## 2.6.0

### Release date: September 12, 2025

{{% alert color="info" %}}
The fourth pre-release of Mendix Workstation is available under the conditions of the Mendix Workstation Pre-Release Program. Support is available only to members of the program. To become a program member, contact your Technical Account Manager, Specialized Account Executive, or Partner Contact.
{{% /alert %}}

### New Features

#### Mendix Workstation Management Availability

Mendix Workstation Management is now available for all Mendix users.

{{% alert color="info" %}}
Users from companies which does not have a Mendix Workstation license cannot add members to a workspace that they own.

The Workstation Client and all other related Mendix Marketplace items are only available for members of the pre-release program.
{{% /alert %}}

#### Workstation Client Developer Mode

For each station, developer mode can be switched on or off to control the availability of the following functions on Workstation Client:

* **Quit Workstation Client** is not available in non-developer mode.
* **Unlink Workstation Client** is not available in non-developer mode.
* The **Developer tool** shortcut is not available in non-developer mode.

It is recommended to disable developer mode for clients used in a production environment.

#### Workstation Sample App

The Mendix Workstation Sample App showcases how to build applications interacting with multiple peripheral devices.

The app includes reusable peripheral modules for:

* PC/SC smart card Reader (ADPU protocol), for example Omnikey, 5427 G2, ACR122U
* Barcode Scanner (configured on Serial Port), for example, NETUM C750
* Industrial Scale (MT-SICS protocol), for example, Mettler Toledo ICS425, OHAUS Scout STX 620, 6200
* Label Printer (ZPL protocol), for example, Zebra ZD421D
* USB Andon tower / Stack light, for example, ANDONT USB Stack LED Andon Tower Lights

Each module includes a peripheral emulator to build apps without a physical device.

The Sample App is available in the Mendix Marketplace.

### Improvements

#### Workstation Management

* We added the Mendix Portal Global Navigation Menu top bar and menu.
* We made other usability improvements.

#### Workstation Client

* We added a button to paste the registration token.

#### Workstation Connector

* We added the SecurityAdministrator security role. Only users with this role can regenerate the `KeyPair` in the **Station connector Security** of an app.

### Fixes

* We fixed an issue in the Workstation Client where, when the client app closed and re-opened a connection, data buffered from the previous session was sent to the new session. The data buffer now is cleared when the connection is closed.

## 2.4.0

### Release date: August 20, 2025

{{% alert color="info" %}}
The third pre-release of Mendix Workstation is available under the conditions of the Mendix Workstation Pre-Release Program. Support is available only to members of the program. To become a program member, contact your Technical Account Manager, Specialized Account Executive, or Partner Contact.
{{% /alert %}}

### New Features

#### Workstation Management

* The **Team** page enables users to share workspaces and assign individual permissions, facilitating collaborative deployment of Workstation projects across multiple environments and sites at scale.
* Apps are managed at workspace level on the **Apps** page. Each app can be enabled or disabled individually – per station, for a group of stations, or for all stations within a workspace.
* App keys are generated from **Apps** and then copied into a workspace app, allowing a single instance of a deployed app to be used with multiple workspaces.
* The **Test Your Station** page can be activated or deactivated on the **Settings** page.
* Stations in a workspace can be grouped into a **Station Group**.
* The **Device class** can be configured for each device.
* The **File Device** interface is more secure and configurable:

    * You can configure which folder to read, write to, and watch for change.
    * Read, write, and watch permissions are configurable.
    * Environment variables are supported to define folder path.

#### Workstation Client 

* The Workstation Client is now available in a [Linux ARM 64 version](https://marketplace.mendix.com/link/component/245627) for running the client on single-board computers such as Raspberry Pi.

#### Workstation Connector

* The new **Unsubscribe by Device** nanoflow action removes all subscriptions on a device.
* The new **Disconnect Device** nanoflow action disconnects the device, unlike the unsubscribe actions which keep the connection open.

#### Other

* The **Get Started** app includes a step-by-step guide on how to get started with Mendix Workstation and build a device messenger.
* Workstation documentation now available on [Mendix Docs](/mendix-workstation/).

### Improvements

#### Workstation Management 

* The main device connection parameters are displayed in the list of Devices in a connection string.
* The Workstation Client version is updated in the **Station** view.

#### Workstation Client

* Client configuration is maintained after upgrading the Workstation Client.
* Detected smart card readers are shown in the list of devices. Detection happens dynamically, without having to restart or refresh configuration.
* The main pages have been redesigned:

    * The workspace name is displayed in the main window of the Workstation Client.
    * The station and workspace names are clickable and redirect the user to the Workstation Management app.
    * The Workstation Client version is displayed.
    * Internal IDs are displayed for supportability.

* When using the **Unlink** function from the Workstation Client, the computer is unregistered in Workstation Management.
* Logs are visible in the Workstation Client.
* An End User License Agreement has been added to the Workstation Client installer.

#### Workstation Connector

* The workspace name is available in Workstation Connector, together with the station and client computer names.
* The Workstation Client version is available in Workstation Connector.

### Fixes

#### Workstation Client

* We fixed an issue where connecting, sending a message, and disconnecting quickly on a serial port would result in a *Port not open* error.

#### Workstation Connector

* We fixed the security model so that private key of the app is only available to admin users.
* We fixed an issue where a Device object was deleted when user was using the cancel button of a page on which Device was a parameter.
* Detected card reader devices are set to the class `CardReader`.
* Windows Hello for Business is no longer detected as a card reader.

### Upgrade

To upgrade from a previous version, perform the following steps:

1. Install the new Workstation Client on each computer.
2. Update the Workstation Connector in your app.
3. For each app, perform the following steps:

    1. Run the app and generate the app key.
    2. Use the copied key to add the app to the **Apps** page of your workspace, and make it available for all stations.

4. Refresh the Workstation Client on each computer to get access to the apps that you defined.
5. Refresh the app client in the browser.

## 2.1.0

### Release date: June 13, 2025

{{% alert color="info" %}}
The second pre-release of Mendix Workstation is available under the conditions of the Mendix Workstation Pre-Release Program. 
{{% /alert %}}

### New Features

#### Workstation Management

* You can now group stations per workspace.

#### Workstation Client 

* The Workstation Client is now digitally signed.
* We provided a portable version of the Workstation Client for users without administrator rights.

#### Workstation Connector

* The Station Connector is now delivered as an open module, instead of a protected module.
* The Station Interface module is no longer required and has been removed from the release.
* The Device property has been removed from the data model, reducing the number of non-persistent entities by a factor of 10.
* Connecting to and disconnecting from a device is automatically managed by the Connector.
* Connector actions are exposed in the nanoflow toolbox under the Workstation category.
* You can now send and wait for response in a synchronous nanoflow.
* Device data can directly be managed in an App nanoflow using a subscription pattern.
* We added support for concurrent connections to devices. When a client browser or tab instance tries to connect to a device, the previously connected instance is disconnected from the device.
* The Workstation Management URL constant is not required anymore in your app.

#### Starter App

* We created a Starter App showing how to use the connector, exchange messages with devices, and measure the exchange performance.

#### Marketplace

* The Workstation Client, Connector, and Starter App are available in the Mendix Marketplace as a private Marketplace listing. They can be accessed by all members of the pre-release program on the **Shared with me** page, as well as through the Marketplace search in Studio Pro.

### Improvements

#### Workstation Management 

* We improved the usability of the **Test your Station** page.
* **Test your Station** now includes a button to refresh the Workstation Client configuration in the Client.
* We added validation to prevent the station name from including special characters.
* We changed the navigation to a dynamic sidebar menu.
* The parsing of incoming messages can be configured without split and without delimiter.

#### Workstation Client

* The Mendix Workstation data folder is now in the following locations:

    * `%ProgramData%\Mendix Workstation` when installed for all users
    * `%AppData%\Mendix Workstation` for the portable version

#### Logging

* The Workstation Client generates complete logs when started with the command line argument `--log-level=debug` from Powershell or Command Prompt.
* The log files are organized by day and located in the *Logs* subfolder of the Mendix Workstation data folder.

#### Security

* We simplified and improved app security by replacing the access key replaced with a private key used for communication with the Workstation Client signature through asymmetric security key pairs.

### Fixes

#### Workstation Client

* We fixed a bug where the device connection was not available anymore after connection errors. The Client now always tries to reconnect.
* We fixed a bug where smart card readers were not detected when no other devices were configured.
* We fixed a bug where computer registration was not possible if client time was not synchronized with server time.

#### Breaking Changes

* The new connector is incompatible with the previous releases. Your Mendix app must be refactored to adopt the new pattern.
* Due to the introduction of the workspace, existing station configurations are deleted. Stations must be reconfigured.
* The Workstation Management is no longer compatible with the Workstation Client version 2.0. Clients must be updated to version 2.1.

#### App Upgrade

To upgrade your app from a previous version, perform the following steps:

1. Remove the existing StationConnector module.
2. Remove the existing StationInterface module.
3. Import the StationConnector 2.1.0 .mpk from the Mendix Marketplace.
4. Refactor your app replacing calls to previous actions with new actions:

    1. Replace the connection action call with a **SubscribeToMessages** call:

        1. Configure the callback nanoflow.
        2. Set **Subscribe once** to **false**.
        3. Configure the **Application context** object. It will be conveyed to the nanoflow when receiving messages.
        4. Save the **SubscriptionId** in your object.
        5. Provide the following parameters for the **Message call back** nanoflow:

            * Application context object (the same as for subscribing)
            * Device
            * Message (String)

    2. Add a call to **SubscribeToError** to manage error logic:

        1. Save the **ErrorSubscriptionId** in your object.
        2. Provide the following parameters for the **Error call back nanoflow**:

            * Application context object (the same as for subscribing)
            * Device
            * ErrorMessage (String)
            * ErrorCode (Integer)

    3. Replace the Disconnect call with **Unsubscribe** (passing **SubscriptionId** and **ErrorSubscriptionId**) or **Unsubscribe by Context** (passing the **Application context** object).
    4. Replace Send Message by the new **Send Message**; to implement the same behavior as before, set **Wait for response** to **false**. Alternatively, rework your app logic to leverage the new **Wait for response** option.

5. In Workstation Management, perform the following steps:

    1. Add your app URL to the list of apps configured for your station.
    2. By the added app, click the menu icon, and then click **Generate Private Key**.
    3. Copy the generated key.
    4. Click **Use this private key**.

6. Refresh the Workstation Client.
7. Run the app.
8. Add the private key to your App Data using the **StationConnector_Security** page.
9. Refresh the page.

#### Known Bugs and Limitations

* The Workstation Connector currently allows user roles to read and write the **ManagementPrivateKey** entity, leading to the key being exposed through the XAS API. 
* The Workstation Client command line argument `log-level=debug` does not work for the portable Client if started from the terminal.

## 2.0.0

### Release date: March 14, 2025

{{% alert color="info" %}}
The first pre-release of Mendix Workstation is available under the conditions of the Mendix Workstation Pre-Release Program. 
{{% /alert %}}

### New Features

* You can log in to Workstation Management with your Mendix account through Mendix Single Sign-On. 
* Stations can be managed by Mendix account. 
* Devices can be managed by station. There is no more global device management to be linked to stations. 
* You can enable and disable detection and connection with smart card readers (PC/SC specification) with a radio button. 
* You can download the Workstation Agent installer and Workstation Mendix Connector from Workstation Management.
* It is now possible to register a computer running Workstation Agent to a station by copying and pasting a registration token from Workstation Management.
* You can also unregister a computer from Workstation Management.
* Testing the connection with a local device is now available from within Workstation Management.
* You can restrict and secure communication between app and agent with an access key.

### Improvements

#### Workstation Management

* We simplified the user journey of configuring devices and apps with prefilled values, validations, and tooltips. 
* Mendix Platform Design is now available.
* We enabled connections with device connected to a client serial port (RS232).
* Comprehensive and error proof configuration of Serial Port connection properties is now available. 
* Comprehensive and error proof configuration of Serial Port message parsing is now available. 
* Messages coming from a serial port device can be parsed by time and size.
* Connection with devices connected on local Ethernet network (TCP/IP) is now available. 
* Comprehensive and error proof configuration of TCP/IP connection properties is now available. 
* Comprehensive and error proof configuration of TCP/IP message parsing is now available. 
* Connection with TCP/IP servers running on a client to emulate devices is now available.
* Comprehensive and error proof configuration of TCP/IP Server device properties (emulated device) is now available.
* Connection with smart card readers is now available.
* We removed the old version of the PCSC Smart Card interface. Only the NFC version is used.

#### Workstation Agent

* We simplified the user interface.
* Computer registration with registration token has replaced the embedded onboarding page.
* We added a new installer for the agent.
* You can install the Workstation Agent for all users in `C:\Program Files`.
* The Workstation Agent data files are saved in `C:\ProgramData` to make it available for all users.
* There is now a proper clean-up of Workstation Agent data files when uninstalling the agent.
* We added support for quiet installation and uninstallation calls by Windows command-line shell (NSIS specification).
* We added support for multiple user sessions running the Workstation Agent on a single computer.
* Workstation Agent data files on client computers are deleted when the Workstation Agent is reset.

#### Workstation Connector

* The Connector is shipped as a protected add-on module.
* You can refresh the Workstation Agent programmatically from the Mendix Client app.
* You can refresh the station and device configuration loaded in the app client when the refresh happen in the Workstation Agent.

### Fixes

* We fixed an issue where no message was received from serial port devices when no termination char has been configured.
* We fixed issues that occurred when exchanging binary data with a serial port.

### Deprecations

* The **Connect**, **Disconnect** and **Send Message** buttons are removed from the client and replaced by **Local Device Testing** in Workstation Management.
* We removed the option to launch the Workstation Agent on login and start in systray. The option will be restored in a future release.
* Support for Output Suffix Wait will be removed in future releases.

### Breaking Changes

* Stations and devices must be reconfigured manually in the new Workstation Management.
* The new Workstation Agent must be installed on the client computer.
* The Station Connector and Interface modules must be replaced with the new one.
* The Device Class attribute has been temporary removed from Workstation Management. The attribute contains the device type when used in the StationConnector module.

### App Upgrade

To upgrade your app from a previous version, perform the following steps:

1. Remove the existing StationConnector module.
2. Import the downloaded *StationConnector-2.0.0.mxmodule*.
3. Import the downloaded *StationInterface-2.0.0.mpk* replacing the existing StationInterface module.
4. In Workstation Management, perform the following steps:

    1. Add your app URL to the list of apps configured for your station.
    2. By the added app, click the menu icon, and then click **Show Access Key**.
    3. Copy the generated App Access Key.

5. Refresh the Workstation Agent.
6. Run the app.
7. In your App Data, enter the app access key.
8. Refresh the client.

### Known Bugs and Limitations

* Station configuration cannot be shared between users.
* App instances using the Connector can only be used by one user for their station configuration.
* The Mendix Workstation folder is emptied but not deleted when uninstalling the Workstation Agent.
* Smart card readers are not detected when no other devices are configured.
* The sidebar of the device testing page in Workstation Management cannot be scrolled on screens with a larger scaling factor. Zoom out to display and use the full page.
