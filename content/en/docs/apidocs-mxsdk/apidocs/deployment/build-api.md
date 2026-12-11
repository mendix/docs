---
title: "Build API"
url: /apidocs-mxsdk/apidocs/build-api/
description: "The Build API triggers and manages deployment package builds and getting information about existing deployment packages." 
restapi: true
weight: 20
---

{{% alert color="warning" %}}
The Build API only works for apps which are deployed to Mendix Cloud.
{{% /alert %}}

## Introduction

The Build API allows you to manage deployment packages and create new deployment packages using our build server. You will need the information from the  [App Repository API](/apidocs-mxsdk/apidocs/app-repository-api/) as input for these API calls.

You can use webhooks to trigger CI/CD pipelines which use this API. These are described in [Webhooks](/developerportal/deploy/webhooks/).

The image below provides a domain model representation of the concepts discussed below and how these are related:

{{< figure src="/attachments/apidocs-mxsdk/apidocs/build-api/api-model.png" class="no-border" >}}

## Authentication{#authentication}

The Build API supports authentication via a personal access token (PAT) or an API key. Mendix recommends using a PAT.

{{% alert color="warning" %}}
{{% snippet file="/static/_includes/apidocs-mxsdk/api-key-deprecation-warning.md" %}}
{{% /alert %}}

### Authenticating with a PAT{#authenticating-with-pat}

For details on how to generate a PAT, see the [Personal Access Tokens](/portal/user-settings/#pat) section of *Mendix Profile*.

Select at least the following scopes:

* `mx:build:read` – to read build information or perform GET operations
* `mx:build:write` – to perform all operations (GET, POST, and DELETE)
* `mx:modelrepository:write` – under **Model Repository**, to perform build package operation

Each request must contain an `Authorization` header with the value `MxToken {GENERATED_PAT}`. Here is an example:

```http
GET /api/1/apps/calc/packages HTTP/1.1
Host: deploy.mendix.com
Authorization: MxToken 7LJE…vk
```

### Authenticating with an API Key{#authenticating-with-api-key}

To obtain a Mendix API key, follow the instructions in the [API Keys](/portal/user-settings/#profile-api-keys) section of *Mendix Profile*.

Use the following request headers to authenticate an API call:

* `Mendix-Username` – the login name of the requesting user with the required privileges in the Mendix Platform
* `Mendix-ApiKey` – the API key of this user

### Migrating from an API Key to a PAT{#migrate-to-pat}

{{% snippet file="/static/_includes/apidocs-mxsdk/migrate-api-key-to-pat.md" %}}

### Configuring Permissions

To perform an action via the Build API, you need **API Access** permissions. This can be configured from the [Permissions tab](/developerportal/deploy/node-permissions/#permissions-tab) of your app's **Environments** page.

## API Calls

### Retrieve Packages

#### Description

Retrieves all deployment packages that are available for a specific app that the authenticated user has access to as a regular user. These packages can be found if you click **Details** on an app in the **Nodes** screen in the Mendix Platform.

```http

HTTP Method: GET
URL: https://deploy.mendix.com/api/1/apps/<AppId>/packages
```

#### Request

##### Parameter

* `AppId` (String) : Subdomain name of an app.

##### Example

```http
GET /api/1/apps/calc/packages HTTP/1.1
Host: deploy.mendix.com
Accept: */*
Mendix-Username: richard.ford51@example.com
Mendix-ApiKey:  26587896-1cef-4483-accf-ad304e2673d6
```

#### Output

List of objects with the following key-value pairs:

* `PackageId` (String) : Unique identification of the package.
* `Name` (String) : Name of the package.
* `Description` (String) : Description of the package.
* `Version` (String) : Package version. This is also the name of the tag on the project team server.
* `Creator` (String) : Uploader or creator of this package.
* `CreationDate` (Date) : Date that the package became available in the portal. This can be the
    upload date or the date that a build was created in the portal.
* `Status` (String) : Status of the package. A package is ready to use if the status is 'Succeeded'.
    Possible values: Succeeded, Queued, Building, Uploading and Failed.
* `Size` (Long) : Size of the package in bytes.

##### Error Codes

{{< expandable-table >}}

| HTTP Status | Error code | Description |
| --- | --- | --- |
| 400 | INVALID_APPID | Invalid AppId |

{{< /expandable-table >}}

##### Example

```json
[{
     "Name" :  "Main line-1.1.5.9.mda" ,
     "Status" :  "Succeeded" ,
     "Description" :  "Initial app" ,
     "Creator" :  "Richard Ford" ,
     "CreationDate" :  1404739654045 ,
     "Version" :  "1.1.5.9" ,
     "PackageId" :  "4ee10492-6cfc-4582-b825-a9040c0988ad" ,
     "Size" :  1999059
},{
     "Name" :  "Main line-2.5.4.63.mda" ,
     "Status" :  "Succeeded" ,
     "Description" :  "Add scientific mode" ,
     "Creator" :  "Richard Ford" ,
     "CreationDate" :  1404990271835 ,
     "Version" :  "2.5.4.63" ,
     "PackageId" :  "b3d14e53-2654-4534-b374-9179a69ef3cf" ,
     "Size" :  7731521
}]
```

### Retrieve Package{#retrieve-package}

#### Description

Retrieves a specific deployment package that is available for a specific app that the authenticated user has access to as a regular user. This package can be found if you click **Details** on an app in the **Nodes** screen in the Mendix Platform.

```http
HTTP Method: GET
URL: https://deploy.mendix.com/api/1/apps/<AppId>/packages/<PackageId>?url=<Boolean>
```

#### Request

##### Parameters

* `AppId` (String) : Subdomain name of an app.
* `PackageId` (String) : Id of the deployment package.
* `url` (Boolean) *(default: false)*: Indicates whether the API should return a URL pointing to the location of the package.

##### Example

```http
GET /api/1/apps/calc/packages/b3d14e53-2654-4534-b374-9179a69ef3cf?url=true HTTP/1.1
Host: deploy.mendix.com
Accept: */*
Mendix-Username: richard.ford51@example.com
Mendix-ApiKey:  26587896-1cef-4483-accf-ad304e2673d6
```

#### Output

An object with the following key-value pairs:

* `PackageId` (String) : Unique identification of the package
* `Name` (String) : Name of the package
* `Description` (String) : Description of the package
* `Version` (String) : Package version. This is also the name of the tag on the project team server
* `Creator` (String) : Uploader or creator of this package
* `CreationDate` (Date) : Date that the package became available in the portal. This can be the
    upload date or the date that a build was created in the portal
* `Status` (String) : Status of the package. A package is ready to use if the status is 'Succeeded'. Possible values:
    * Succeeded
    * Queued
    * Building
    * Uploading
    * Failed
* `Size` (Long) : Size of the package in bytes
* `Url` (object): A JSON object containing the following:
    * `Location` (String): The URL pointing to the package file.
    * `TTL` (Long): How long the URL is valid (in seconds).

##### Error Codes

{{< expandable-table >}}

| HTTP Status | Error code | Description |
| --- | --- | --- |
| 400 | INVALID_PARAMETERS | Not enough parameters given. Please set AppId and PackageId parameters. |
| 404 | PACKAGE_NOT_FOUND | Package or build job not found |

{{< /expandable-table >}}

##### Example

```json
{
    "Name" :  "Main line-2.5.4.63.mda" ,
    "Status" :  "Succeeded" ,
    "Description" :  "Add scientific mode" ,
    "Creator" :  "Richard Ford" ,
    "CreationDate" :  1404990271835 ,
    "Version" :  "2.5.4.63" ,
    "PackageId" :  "b3d14e53-2654-4534-b374-9179a69ef3cf" ,
    "Size" :  15342295S,
    "Url": {
        "Location": "https://url/to/download/the/package/file",
        "TTL": 900
    }
}
```

### Delete Package

#### Description

Deletes a specific deployment package that is available for a specific app that the authenticated user has access to as a regular user. This package can be found if you click **Details** on an app in the **Nodes** screen in the Mendix Platform.

```http
HTTP Method: DELETE
URL: https://deploy.mendix.com/api/1/apps/<AppId>/packages/<PackageId>
```

#### Request

##### Parameters

* `AppId` (String) : Subdomain name of an app
* `PackageId` (String) : Id of the deployment package

```http
DELETE /api/1/apps/calc/packages/b3d14e53-2654-4534-b374-9179a69ef3cf HTTP/1.1
Host: deploy.mendix.com

Accept: */*
Mendix-Username: richard.ford51@example.com
Mendix-ApiKey:  26587896-1cef-4483-accf-ad304e2673d6
```

##### Error Codes

{{< expandable-table >}}

| HTTP Status | Error code | Description |
| --- | --- | --- |
| 400 | INVALID_PARAMETERS | Not enough parameters given. Please set AppId and PackageId parameters. |
| 404 | PACKAGE_NOT_FOUND | Package or build job not found. |
| 409 | PACKAGE_IN_USE | Package is still in use. |

{{< /expandable-table >}}

### ⚠ Download Package{#download-package}

{{% alert color="warning" %}}
The **Download Package** call of the build API is deprecated. Please use [Retrieve Package](#retrieve-package) with the `url=true` parameter instead.
{{% /alert %}}

Downloads a specific deployment package that is available for a specific app that the authenticated user has access to as a regular user. This package can be found if you click **Details** on an app in the **Nodes** screen in the Mendix Platform.

```http
HTTP Method: GET
URL: https://deploy.mendix.com/api/1/apps/<AppId>/packages/<PackageId>/download
```

#### Request

Parameters

* `AppId` (String) : Subdomain name of an app.
* `PackageId` (String) : Id of the deployment package.

```http
GET /api/1/apps/calc/packages/b3d14e53-2654-4534-b374-9179a69ef3cf/download HTTP/1.1
Host: deploy.mendix.com
Accept: */*
Mendix-Username: richard.ford51@example.com
Mendix-ApiKey:  26587896-1cef-4483-accf-ad304e2673d6
```

#### Output

Error codes

{{< expandable-table >}}

| HTTP Status | Error code | Description |
| --- | --- | --- |
| 400 | INVALID_PARAMETERS | Not enough parameters given. Please set AppId and PackageId parameters. |
| 404 | PACKAGE_NOT_FOUND | Package or build job not found. |
| 500 | BUILD_NOT_SUCCEEDED | Build not successful finished. |

{{< /expandable-table >}}

### Start Building Deployment Package {#start-building-deployment-package}

Start the process to build a deployment package, based on the team server project of a specific app that the authenticated user has access to as a regular user. This package can be found if you click **Details** on an app in the **Nodes** screen in the Mendix Platform. For a Free App, this will also trigger a deployment of the new package.

```http
HTTP Method: POST
URL: https://deploy.mendix.com/api/1/apps/<AppId>/packages
```

#### Request

##### Parameter

* `AppId` (String) : Subdomain name of an app.

##### Payload

The payload depends on whether the app is held in a [Git repository or an SVN repository](/refguide/version-control/#which-team-server).

An object with the following key-value pairs:

* `Branch` (String) : Name of the branch.
    * For SVN, this is 'trunk' for the main line or 'branches/*branch name*' for a specific branch.
    * For Git, this is 'main' for the main line or 'branches/*branch name*' for a specific branch.
* `Revision` (String) : Number of the revision to build a package from.
    * For SVN, this is an integer reflecting the revision number.
    * For Git, this is the commit hash. The API will accept either the short commit hash or the full commit hash.
* `Version` (String) : Package version. This will also be the name of the tag on the project team server.
* `Description` (String) : Description of the package.

{{% alert color="warning" %}}

* For apps using SVN for version control, this call will build the specified revision even if that revision is not on the specified branch.

* For apps using Git for version control, using a short commit hash can cause timeouts with large repositories. Mendix recommends using the full commit hash
{{% /alert %}}

##### Example

```http
POST /api/1/apps/calc/packages HTTP/1.1
Host: deploy.mendix.com
Accept: */*
Mendix-Username: richard.ford51@example.com
Mendix-ApiKey:  26587896-1cef-4483-accf-ad304e2673d6

{
     "Branch" : "branches/feature" ,
     "Revision" :  "63" ,
     "Version" :  "2.5.4" ,
     "Description" :  "Add scientific mode"
}
```

#### Output

{{% alert color="info" %}}
You will receive a response to indicate that the build has started. Depending on the complexity of your app, it may take some time before it is complete.

You can find out the status of your build by looking at the `status` from a [Retrieve Package](#retrieve-package) call. The status will be *Succeeded* once the package has been built successfully.
{{% /alert %}}

An object with the following key-value pair:

* `PackageId` (String) : Unique identification of the package. This string can be used to get the build status of the package later.

Error codes

{{< expandable-table >}}

| HTTP Status | Error code | Description |
| --- | --- | --- |
| 400 | INVALID_APPID | Invalid AppId |
| 400 | INVALID_PARAMETERS | Not enough parameters given. Please set Revision and Version parameters. |
| 400 | INVALID_VERSION | The Version parameter does not contain a valid version string. Please provide a version with a major, minor and patch number, like '2.3.5'. |
| 404 | APP_NOT_FOUND | App not found. |
| 500 | BUILD_FAILED | Build job failed. |

{{< /expandable-table >}}

##### Example

```json
{
     "PackageId" :  "b3d14e53-2654-4534-b374-9179a69ef3cf"
}
```

If `calc` is the example app, you can find the status of the build by using `GET /api/1/apps/calc/packages/b3d14e53-2654-4534-b374-9179a69ef3cf HTTP/1.1` and looking for a return `status` of `Succeeded`.
