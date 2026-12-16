---
title: "MxBuild"
url: /refguide/mxbuild/
weight: 30
description: "Describes MxBuild, which is a command-line tool for building and deploying Mendix Apps."
---

## Introduction

MxBuild is a Windows, Linux, and macOS command-line tool that can be used to build a Mendix Deployment Package from a Mendix app.

The version of MxBuild you need depends on the version of the Mendix model you would like to build, as well as the host operating system you would like to use.

The table below can help you find the correct MxBuild. Copy a URL from the corresponding row into your browser and replace `mxversion` with your full Mendix version number:

{{< expandable-table >}}

| Operating System | Mendix Version               | URL                                                          |
| ---------------- | ---------------------------- | ------------------------------------------------------------ |
| Linux (x64)      | All                          | `https://cdn.mendix.com/runtime/mxbuild-{mxversion}.tar.gz`  |
| Windows (x64)    | 11                           | `https://cdn.mendix.com/runtime/win-mxbuild-{mxversion}.tar.gz` |

{{< /expandable-table >}}

{{% alert color="info" %}}
In Mendix version 11.5.0 and above, `{mxversion}` follows a SemVer pattern `major.minor.patch` with the occasional pre-release suffix (for example, `11.5.0` or `11.6.0-beta.1` for planned pre-releases).

In Mendix versions below 11.5.0, a build number is included in the version, which has to be included in `{mxversion}` in the link path mentioned above (for example, `11.0.0.73100` is the 73100 build of the 11.0.0 Studio Pro release). You can find the build number in the path of your Mendix installation (for example, if your installation looks like this `C:\Program Files\Mendix\11.0.0.73100`, use this URL to get your files: [https://cdn.mendix.com/runtime/mxbuild-11.0.0.73100.tar.gz](https://cdn.mendix.com/runtime/mxbuild-11.0.0.73100.tar.gz)).

Any public version of Studio Pro in this [Studio Pro Releases List](https://marketplace.mendix.com/link/studiopro/) will allow you to download MxBuild files. If you experience trouble downloading files, make sure your build is listed there.

{{% /alert %}}

You can extract the files using an archival tool, such as [7-Zip](https://www.7-zip.org/).

For details on the system requirements for MxBuild, see [System Requirements](/refguide/system-requirements/#mxbuild).

{{% alert color="info" %}}
The examples used in this document are for Windows, except when specifically mentioned otherwise.
{{% /alert %}}

On macOS, the MxBuild tool is distributed only within the `StudioPro.app` bundle. The Studio Pro installer automatically creates a symlink in `/usr/local/bin` with the format `mxbuild{mxversion}` (for example, `mxbuild11.0.0`), where `{mxversion}` does not include the build number. This symlink points to the `mxbuild` executable inside the app bundle, making it accessible from the command-line.

{{% alert color="warning" %}}
For MxBuild and macOS users:

If you are using the macOS version of Studio Pro and you store your project files on an external drive not formatted using the Apple File System, macOS can generate hidden files and folders that can make Windows versions of Studio Pro or MxBuild not work as expected.
{{% /alert %}}

## Command Line

To build your package, specify the Mendix app file (*.mpr*) for which you want to build the deployment package (*.mda*) on the command-line. The file name may be preceded by a relative or absolute path. The app file should be located inside a Mendix app directory.

MxBuild takes a number of command-line options which control how the Mendix app is processed. These options precede the name of the app file.

In Windows, use the following format for the command line:

`MxBuild --java-home="JDKDirectory" --java-exe-path="javaExecutable" [options] projectFile`

You can also run MxBuild under Linux using the following command line format:

`mxbuild --java-home="JDKDirectory" --java-exe-path="javaExecutable" [options] projectFile`

{{% alert color="info" %}}
As of Studio Pro 11.15.0, MxBuild reads the Java home directory from the `JAVA_HOME` environment variable if `--java-home` is not specified. The Java executable path is also inferred from the Java home directory if `--java-exe-path` is not specified.

You can still set either value by passing `--java-home` or `--java-exe-path` on the command line.
{{% /alert %}}

After creating the deployment package, the MxBuild process quits.

### General Command-Line Options

Command-line options are described in the table below:

{{< expandable-table >}}

| Option | Description |
| --- | --- |
| `-h`, `--help` | Prints a short description of the MxBuild and a list of all available options. |
| `--java-home=DIRECTORY` | (Required). The directory in which the JDK is installed.<br/>For example, `--java-home=/usr/lib/jvm/java-8-oracle`.<br/>For Windows, *DIRECTORY* should be enclosed in double-quotes `"`. |
| `--java-exe-path=FILENAME` | (Required). The full path to the Java executable.<br/>For example, `--java-exe-path=/usr/lib/jvm/java-8-oracle/bin/java`.<br/>For Windows, *DIRECTORY* should be enclosed in double-quotes `"` and must contain the complete file name `...\java.exe`. |
| <code>--target=[package&#124;deploy&#124;sbom&#124;portable-app-package]</code> | `package`: default if option is omitted; creates a deployment package (*.mda file*).<br/>`deploy`: deploys the app without making a deployment package.<br/>`sbom`: generates a [Software Bill of Materials](/refguide/sbom-generation/) (SBOM) in the CycloneDX format for the app. <br/> `portable-app-package`: generates a portable app deployment zip file with components and configurations required to run the application.|
| `--loose-version-check` | Creates a deployment package from an app which was created with a lower Mendix version.<br/>The app will be upgraded to the MxBuild version before the deployment package is created.<br /> Any changes included as a result of this upgrade will not be stored in your app. |
| `--write-errors=FILENAME` | Writes all errors, warnings, and deprecations encountered during deployment of the app to the specified file in JSON format.<br />This file is only written when the app contains errors.<br />If the file already exists, it will be overwritten without a warning.<br />For a description of the format of this file, see the [App Errors](#app-errors) section below. |
| `--generate-sbom` | Generates a Software Bill of Materials (SBOM) file as a part of the `package` and `deployment` targets. The SBOM will be included in the deployment package if this option is used and is saved under its default location: `deployment\sbom.json` |
| `--sbom-output-path=VALUE` | The file path to generate a bill of material file for the `package` and `deployment` targets. Use `--output` for the `sbom` target (Default value: `deployment\sbom.json`). <br>This parameter is deprecated and will be removed in Mendix 11 and replaced with the `sbom` target.</br> |
| `--gradle-home=DIRECTORY` | Sets the Gradle home directory. This can be used when auto-detection of the Gradle installation fails. |
| `--extra-gradle-arguments=EXTRA_ARGUMENTS` | Adds extra arguments to the Gradle process. |

{{< /expandable-table >}}

### Options When Creating a Package

{{% alert color="info" %}}
The following options are only applicable with the `--target=package` or `--target=portable-app-package` options.
{{% /alert %}}

Options when creating a package are described in the table below:

{{< expandable-table >}}

| Option | Description |
| --- | --- |
| `-o FILENAME` or<br/>`--output=FILENAME` | The name (with optional relative or absolute path) of the *.mda* file that is created by MxBuild.<br />If this option is omitted, the file will be saved in the current directory under a name `out.mda`. |
| `--project-name=NAME` | Changes the name of the application to the one used by the Mendix Runtime.<br />When this option is not specified, the name of the app is used. |
| `--model-version=VERSION` | Applies a specific version number to the model in the package. |
| `--model-description=DESCRIPTION` | Embeds a description of the model in the package. |

{{< /expandable-table >}}

For example, to create a deployment package `out.mda` in the current directory using the app `MyApp` with the Windows version of MxBuild, you can use the following command:

```bat
mxbuild --target=package --java-home="C:\Program Files\Java\jdk1.8.0_144" --java-exe-path="C:\Program Files\Java\jdk1.8.0_144\bin\java.exe" "C:\Users\username\Documents\Mendix\MyApp\MyApp.mpr"
```

### Options When Creating a SBOM

{{% alert color="info" %}}
The following options are only applicable with the `--target=sbom` option:
{{% /alert %}}

Options when creating a software bill of materials (SBOM) are described in the table below:

{{< expandable-table >}}

| Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description |
| --- | --- |
| `-o FILENAME` or<br/>`--output=FILENAME` | The name (with optional relative or absolute path) of the file that will contain the SBOM and is created by MxBuild.<br />If this option is omitted, the file will be saved in the deployment directory of the App under the name `sbom.json`. |

{{< /expandable-table >}}

For example, to create a SBOM in the deployment directory of the App with the name `sbom.json` using the app `MyApp` using the Windows version of MxBuild, you can use the following command:

```bat
mxbuild --target=sbom --java-home="C:\Program Files\Java\jdk1.8.0_144" --java-exe-path="C:\Program Files\Java\jdk1.8.0_144\bin\java.exe" "C:\Users\username\Documents\Mendix\MyApp\MyApp.mpr"
```

### Options When Creating a Portable App Package

{{% alert color="info" %}}
The following options are only applicable to the `--target=portable-app-package` option, which is available for Studio Pro 11.9 and above.
{{% /alert %}}

{{< expandable-table >}}

| Option | Description |
| --- | --- |
| `--export-secrets` | Emits passwords and private constants to the configuration files. |
| `-o FILENAME` or<br/>`--output=FILENAME` | The name (with optional relative or absolute path) of the portable app deployment zip file. The extension of the file must be `.zip`. This option is mandatory.|
| `--no-zip` | Creates the portable app deployment package as a folder instead of a zip file. The folder gets the name of the `--output` file without the `.zip` extension. Available in Studio Pro 11.19 and above. |

{{< /expandable-table >}}

For example, to create a portable app deployment zip file in the target directory of the app with the name `MyApp_PAD.zip` for the application `MyApp` using the Windows version of MxBuild, you can use the following command:

```bat
mxbuild --target=portable-app-package --java-home="C:\Program Files\Java\jdk1.8.0_144" --java-exe-path="C:\Program Files\Java\jdk1.8.0_144\bin\java.exe" -o "C:\Users\username\Documents\Mendix\MyApp\MyApp_PAD.zip"  "C:\Users\username\Documents\Mendix\MyApp\MyApp.mpr"
```

To create the package as the folder `MyApp_PAD` instead, add the `--no-zip` option to the same command. This saves the time needed to zip and unzip the package, for example when the next step of your pipeline builds a Docker image from it.

{{% alert color="info" %}}
If you create the package as a folder on Windows and run it on Linux or macOS, first make the start scripts executable with `chmod +x bin/start bin/restart`. This is needed because Windows does not store the Unix permissions of files. A folder created on Linux or macOS already has executable start scripts, and so does a .zip file that you extract on Linux or macOS.
{{% /alert %}}

## Return Code

When MxBuild exits, one of the following codes will be returned:

{{< expandable-table >}}

| Exit Code | Description |
| --- | --- |
| 0 | MxBuild finished successfully. |
| 1 | An internal error occurred. |
| 2 | There is something wrong with the command-line options. |
| 3 | Deployment of the Mendix app failed. |

{{< /expandable-table >}}

If the exit code is larger than 0, MxBuild will show you the message describing the error.

## App Errors {#app-errors}

When your Mendix app contains errors, deployment will fail and MxBuild will report these errors. You can use the `--write-errors=FILENAME` command-line option to tell MxBuild to write the errors to a file.

The errors are output as a JSON object that has one property: `problems`. The value of this property is an array of objects that each describe one error, warning, or deprecation in your app. For example:

```json
{
  "problems": [
    {
      "name": null,
      "severity": "Error",
      "message": "Start event cannot be the last object of a flow.",
      "locations": [
        {
          "elementId": "252e1008-d795-4e49-b3e3-2ba38eb0a56d",
          "unitId": "1a8a3593-6f01-43a3-bc22-bd22f9244983",
          "element": "Start event",
          "document": "Microflow 'MyMicroflow'",
          "module": "MyModule"
        }
      ]
    }
  ]
}
```

The following table describes the various properties of the `problems` JSON object:

{{< expandable-table >}}

| Property | Description |
| --- | --- |
| `name` | A unique identifier of the problem or `null` when the consistency check is not yet defined in the Mendix Metamodel. |
| `severity` | Describes the type of problem: `Warning`, `Error`, or `Deprecation`. |
| `message` | The description of the problem. This is the same as the message in the [Errors pane](/refguide/errors-pane/) of Mendix Studio Pro. |
| `locations` | Contains zero or more objects that describe the location in the Mendix app where the problem occurs (see the following table). |

{{< /expandable-table >}}

The location (or locations) associated with the problem have the following properties:

{{< expandable-table >}}

| Property | Description |
| --- | --- |
| `elementId` | The unique id of the model element in which the problem occurs. |
| `unitId` | The unique id of the document in which the problem occurs. |
| `element` | A description of the model element in which the problem occurs. |
| `document` | A description of the document in which the problem occurs. |
| `module` | A description of the module in which the problem occurs. |

{{< /expandable-table >}}

## Troubleshooting {#troubleshooting}

For Studio Pro 11.9.0 and above, MxBuild will load and run web extensions. Web extensions can now fail the build if they raise consistency errors for your app. For security purposes, MxBuild uses Deno to host the web extensions during build time. In some containerized environments, you may run into an `error 13 access denied` when Deno attemps to create its local cache structure. To work around this, you can set the `DENO_DIR` environment variable to a location where MxBuild has write access.
