---
title: "Nanoflow Commons"
url: /appstore/modules/nanoflow-commons/
description: "Describes the configuration and usage of the Nanoflow Commons module, which is available in the Mendix Marketplace."
#If moving or renaming this doc file, implement a temporary redirect and let the respective team know they should update the URL in the product. See Mapping to Products for more details. 
---

## Introduction

The [Nanoflow Commons](https://marketplace.mendix.com/link/component/109515/) module contains the following commonly used nanoflow actions that are usable across web, hybrid mobile, and native mobile apps:

{{< expandable-table >}}

| Category            | Action                                     | Description |
|:--------------------|:-------------------------------------------|:------------|
| Client activities   | Download web file                          | Downloads a file document. Set **Show file in browser** to true to open the file in a new browser tab, or to false to save it to the device. |
|                     | Get remote url                             | Returns the URL of the Mendix server that the app connects to. |
|                     | Hide progress                              | Closes the progress dialog that has the identifier returned by **Show progress**. |
|                     | IsConnectedToServer                        | Sends a request to the Mendix server. Returns true if the server responds, and false if it does not. |
|                     | Refresh entity                             | Refreshes all widgets that show objects of the given entity. |
|                     | Refresh object                             | Refreshes all widgets that show the given object. |
|                     | Reload                                     | Reloads the app. Actions that come after this action in the nanoflow do not run. |
|                     | Show confirmation                          | Shows a dialog with a question and two buttons. Returns true if the user selects the proceed button, and false if the user selects the cancel button. The title is only shown in native mobile apps. |
|                     | Show progress                              | Shows a progress dialog with an optional message, which can block the user interface. Returns an identifier that you pass to **Hide progress** to close the dialog. |
|                     | Sign in                                    | Signs in with a user name and password. Returns an HTTP status code, for example 200 when the sign-in succeeds, 401 when the user name or password is incorrect, and 0 when there is no network connection. |
|                     | Sign out                                   | Signs out the current user and restarts the app. Returns false if the user is not signed in. |
|                     | Toggle sidebar                             | Opens or closes the sidebar. |
| Date and Time       | Time between                               | Returns the time between two dates as a decimal, in milliseconds, seconds, minutes, hours, or days. The result is negative if the end date is before the start date. |
| External activities | Call phone number                          | Opens the phone app with the given phone number. Returns false if the device cannot open the phone app. |
|                     | Draft email                                | Opens a new email in the default email app with the given recipients, CC and BCC recipients, subject, and body. Separate multiple recipients with commas. |
|                     | Navigate to                                | Opens a navigation app on the device, or Google Maps directions in a web browser, for the given location. |
|                     | Open map                                   | Opens a map app on the device, or Google Maps in a web browser, showing the given location. |
|                     | Open URL                                   | Opens the given URL in a web browser. |
|                     | Send text message                          | Opens the text messaging app with the given phone number. |
|                     | Share                                      | Opens the share dialog of the device to share a URL, a text, or both. Returns false if the user closes the dialog without sharing. On web, the browser must support sharing and the app must use HTTPS. |
| Geolocation         | Geocode                                    | Converts an address into geographic coordinates and returns them in a **Position** object. On web, set a geocoding provider and its API key. |
|                     | Get current location                       | Returns the current position of the device in a **Geolocation** object. The user must allow access to the location. In native mobile apps, call **Request location permission** first. |
|                     | Get current location with minimum accuracy | Returns the current position of the device in a **Geolocation** object, with at least the given accuracy in meters. If the accuracy is not reached before the timeout, returns the most accurate position found. |
|                     | Get straight line distance                 | Calculates the straight-line distance between two points from their latitude and longitude, in kilometers, statute miles, or nautical miles. |
|                     | Request location permission                | Asks the user for permission to use the location of the device. Returns true if the user allows it. Only for native mobile apps, because the browser asks for permission on web and hybrid mobile. |
|                     | Reverse geocode                            | Converts a latitude and longitude into an address. On web, set a geocoding provider and its API key. |
| Local storage       | Check storage item exists                  | Returns true if the device storage has an item with the given key. See [Limitations of Get/Set Storage Item Actions](#limitations). |
|                     | Clear cached session data                  | Clears the session data that offline native mobile apps and progressive web apps save in local storage. For an example, see [Changing the Language of a Native App](/refguide/mobile/using-mobile-capabilities/native-language-change/). |
|                     | Clear local storage                        | Removes all items from the local storage of the browser, including items that the storage item actions did not set. Only for web and hybrid mobile apps; in native mobile apps, it returns false. |
|                     | Get storage item object                    | Returns the object stored under the given key. If the object is no longer in the app, the action creates a new object of the given entity with the stored attribute values. This new object has a different GUID. See [Limitations of Get/Set Storage Item Actions](#limitations). |
|                     | Get storage item object list               | Returns the list of objects stored under the given key. Objects that are no longer in the app are created again with the stored attribute values and get a different GUID. See [Limitations of Get/Set Storage Item Actions](#limitations). |
|                     | Get storage item string                    | Returns the text stored under the given key. See [Limitations of Get/Set Storage Item Actions](#limitations). |
|                     | Remove storage item                        | Removes the item with the given key from the device storage. See [Limitations of Get/Set Storage Item Actions](#limitations). |
|                     | Set storage item object                    | Stores the attribute values of an object in the device storage under the given key. See [Limitations of Get/Set Storage Item Actions](#limitations). |
|                     | Set storage item object list               | Stores the attribute values of a list of objects in the device storage under the given key. See [Limitations of Get/Set Storage Item Actions](#limitations). |
|                     | Set storage item string                    | Stores a text in the device storage under the given key. See [Limitations of Get/Set Storage Item Actions](#limitations). |
| Other activities    | Base64Decode                               | Decodes a Base64 string into text. |
|                     | Base64Decode to image                      | Decodes a Base64 string and saves the result as the content of the given **System.Image** object. |
|                     | Base64Encode                               | Encodes a text as a Base64 string. |
|                     | Find object with GUID                      | Returns the object in the given list that has the given GUID. |
|                     | Generate unique ID                         | Returns an ID that is built from the current session, a counter, and a random number. See [Limitations of Generate Unique ID Action](#generate-unique-id-limitations). |
|                     | Get guid                                   | Returns the GUID of the given object. |
|                     | Get object by guid                         | Returns the object of the given entity that has the given GUID. Fails if the object is not found. |
|                     | Get platform                               | Returns the platform that the app runs on: web, native mobile, or hybrid mobile. |
|                     | Wait                                       | Waits for the given number of milliseconds before the nanoflow continues. |

{{< /expandable-table >}}

### Limitations of Get/Set Storage Item Actions {#limitations}

The **Get storage item** and **Set storage item** actions use key-value storage on the device: AsyncStorage on native mobile, and the local storage of the browser on web and hybrid mobile. This storage is not encrypted. It is completely separate from the Mendix offline database and does not have any relationship with Mendix's entity model, entity access rules, or association capabilities.

Below is a list of the key limitations:

* No encryption – Values are stored as plain text. Do not store passwords, tokens, or other sensitive data with these actions.
* Visibility to other apps – In native mobile apps, each app has its own storage, and other apps cannot read it. On web, the browser shares local storage among all pages from the same origin (protocol, domain, and port), so apps served from the same origin can read each other's items.
* Storage can be cleared – Users can clear the storage, for example by clearing the app data or the browser data. Use **Check storage item exists** before you get an item, because the get actions fail when the item does not exist.
* No association support – When you store entities using **Set storage item object** or **Set storage item object list**, only the entity data itself is serialized and stored. Entity associations are not preserved. The storage mechanism has no concept of Mendix associations, referenced entities, or relational data structures.
* No entity access rules – Security and entity access rules defined in your domain model do not apply to data stored in device storage. The storage actions bypass the Mendix data layer entirely.
* Page state dependency – Mendix internally maintains a "page state" that tracks associated entities when objects are loaded into memory. This page state is session-scoped and is cleared when the user signs out or switches accounts on a native device. Any associations that depend on this page state are lost when the session ends.
* Manual association reconstruction required – If your application needs to work with associated entities after retrieving objects from local storage, you must explicitly retrieve and reconstruct those associations in your nanoflow logic. For example, if Entity A references Entity B, you must separately retrieve Entity B after loading Entity A from storage.

{{% alert color="warning" %}}
The local storage actions are intended for simple key-value storage use cases such as caching user preferences, temporary state, or serialized data that does not rely on associations. For complex relational data or entities that require association traversal, use Mendix's offline database capabilities instead of the storage item actions.
{{% /alert %}}

### Limitations of Generate Unique ID Action {#generate-unique-id-limitations}

The **Generate unique ID** action returns an ID in the format `<session ID>:<counter>:<random number>`, which has these parts:

* Session ID – The ID of the current session object.
* Counter – A number that goes up by one every time the action runs. The action keeps the counter in the device storage under the key `idCounter`, so the count continues after the app restarts.
* Random number – A whole number from 0 to 10,000.

The ID is unique enough to tell apart the IDs that one user generates in one session. It is not a universally unique identifier (UUID). Below is a list of the key limitations:

* No guarantee of uniqueness – The action does not check earlier IDs and does not guarantee that an ID is unique across apps, users, or devices.
* Counter reset – When the device storage is cleared, the counter starts again at 0. This happens, for example, when the user clears the app data or the browser data, or when the app runs **Clear local storage** or runs **Remove storage item** with the key `idCounter`. After a reset in the same session, only the random number tells a new ID apart from an earlier one.
* Several browser tabs – Browser tabs of the same app share the session and the stored counter, but each tab counts on its own. Two tabs can generate IDs with the same session ID and counter, so only the random number tells them apart.
* Not secret – The ID is predictable, and the random number is not cryptographically secure. Do not use the ID as a password, a token, or another secret value.

If you need an ID that is unique across users, devices, and time, generate it on the server, for example in a microflow.

## Read More

* [How to Build JavaScript Actions: Part 1 (Basic)](/howto/extensibility/write-javascript-actions/)
* [How to Build JavaScript Actions: Part 2 (Advanced)](/howto/extensibility/write-javascript-github/)
* [How to Build JavaScript Actions for Native Mobile](/howto/extensibility/create-native-javascript-action/)
