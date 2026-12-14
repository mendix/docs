---
title: "App Commands"
url: /refguide/mx-command-line-tool/app/
weight: 10
description: "Describes the app-related commands for the mx command-line tool."
---

## Introduction

The commands in this group are related to Mendix app creation, checking, versioning, and conversion tasks.

Most commands require a path to the *.mpr* file as a parameter.

## mx create-project Command {#create-project}

The `mx create-project` command creates a new app in Studio Pro. The app version depends on the version the tool was bundled with. For example, if you are using the mx tool for Studio Pro 11.0.0, `mx create project` will create a new app in that version.

### Usage

Use the following command pattern: `mx create-project [OPTIONS] [TEMPLATE-MPK-FILE]`

These are the `OPTIONS`:

{{< expandable-table >}}

| Option                 | Default Value     | Result                                                                                                                                                                                                                                                                                                                                    |
|------------------------|-------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `--app-name`           | App               | Assigns the specified app name to the app.                                                                                                                                                                                                                                                                                                |
| `--help`               |                   | Shows help for the `mx create-project` command and exits.                                                                                                                                                                                                                                                                                 |
| `--language-code`      | en_US             | The default language of the app.                                                                                                                                                                                                                                                                                                          |
| `--use-mpr-format-v1`  | MPRv2          | If specified, the app is created in MPRv1 format (otherwise, with MPRv2).                                                                                                                                                                                                                 |
| `--output-dir`         | Current directory | The directory in which to create the app.                                                                                                                                                                                                                                                                                                 |
| `--sprintr-app-id`     | Optional          | Associates the app [feedback features](/developerportal/app-insights/feedback/) with the provided [app](/developerportal/#my-projects) in **Projects**. The value is a GUID. You can find this ID in the browser URL when you access the app in [Projects](https://projects.home.mendix.com/) (for example, `1a428ea7-b00e-4166-9b23-20b7be88a40e`). |

{{< /expandable-table >}}

`TEMPLATE-MPK-FILE` is an optional path to a Mendix app package *.mpk* file. If omitted, the command creates the app with a default empty project template.

### Examples

These are example commands:

{{< expandable-table >}}

| Example | Result |
| --- | --- |
| `mx create-project` | Creates an app in the current folder using all the default parameters. |
| `mx create-project --app-name MyFirstApp --output-dir C:\Projects\MyFirstApp` | Creates an app named `MyFirstApp` in the *C:\Projects\MyFirstApp* folder using all the default parameters. |
| `mx create-project C:\Templates\ExpenseReportTemplate.mpk` | Creates an app with the default parameters from a template located at *C:\Templates\ExpenseReportTemplate.mpk*. |

{{< /expandable-table >}}

### Return Codes

These are the return codes:

{{< expandable-table >}}

| Return Code | Description |
| --- | --- |
| `0` | The app creation was successful. |
| `1` | An internal error occurred. |
| `2` | There is something wrong with the command-line options. |

{{< /expandable-table >}}

## mx show-version Command {#show-version}

The `mx show-version` command reports which version of Studio Pro last opened the app.

The input is a single *.mpr* file.

{{% alert color="info" %}}
The *.mpr* file must be the same version as mx.
{{% /alert %}}

### Usage

Use the following command pattern for `mx show-version`:

`mx show-version [OPTIONS] INPUT`

These are the `OPTIONS`:

{{< expandable-table >}}

| Option | Result |
| --- | --- |
| `--help` | Shows help for the `mx show-version` command and exits. |

{{< /expandable-table >}}

For `INPUT`, enter an *.mpr* file.

### Examples

These are example commands:

{{< expandable-table >}}

| Example | Result |
| --- | --- |
| `mx show-version --help` | Displays the help text for the `show-version` command. |
| `mx show-version C:\Mendix\App1\App1.mpr` | Displays the version of Studio Pro that was last used to open the app. |

{{< /expandable-table >}}

### Return Codes

These are the return codes:

{{< expandable-table >}}

| Return Code | Description |
| --- | --- |
| `0` | The command ran successfully. |

{{< /expandable-table >}}

## mx show-java-version Command {#show-java-version}

The `mx show-java-version` command reports the configured Java version of the app.

The input is a single *.mpr* file.

{{% alert color="info" %}}
The *.mpr* file must be the same version as the mx tool.
{{% /alert %}}

### Usage

Use the following command pattern for `mx show-java-version`:

`mx show-java-version INPUT`

For `INPUT`, enter an *.mpr* file.

### Examples

These are example commands:

{{< expandable-table >}}

| Example | Result |
| --- | --- |
| `mx show-java-version C:\Mendix\App1\App1.mpr` | Displays the configured Java version of the app. |

{{< /expandable-table >}}

### Return Codes

These are the return codes:

{{< expandable-table >}}

| Return Code | Description |
| --- | --- |
| `0` | The command ran successfully. |
| `1` | The command failed, for example, because the *.mpr* file could not be found. |

{{< /expandable-table >}}

## mx convert Command {#convert}

The `mx convert` command converts app *.mpk* file (or files) of the app (or apps) to a specific Studio Pro version. For example, the mx command-line tool for Studio Pro 11.0.0 converts apps to version 11.0.0. 

The input can be a single file, directory, or multiple files.

{{% alert color="info" %}}
The mx tool can only upgrade your app. You cannot use it to downgrade the version.
{{% /alert %}}

### Usage

Use the following command pattern for `mx convert`:

`mx convert [OPTIONS] INPUT... OUTPUT`

These are the `OPTIONS`:

{{< expandable-table >}}

| Option | Shortcut | Result |
| --- | --- | --- |
| `--help` | | Shows help for the `mx convert` command and exits. |
| `--in-place` | `-p` | Converts the current app directory. Use this option to convert a folder containing a Mendix app. Otherwise, `mx convert` converts *.mpk* files. | 
| `--skip-error-check` | `-s` | Does not check for errors. Use this option to disable app error checking during conversion. When omitted, the tool reports the number of errors, warnings, and deprecations in the app before converting it. |

{{< /expandable-table >}}

For `INPUT...`, enter one or more *.mpk* files or one directory that needs to be converted.

For `OUTPUT`, enter the output location for the converted results. Note the following:

* When `INPUT...` is a single file, `OUTPUT` can be a single file or directory. Otherwise, `OUTPUT` must be a directory.
* When using the `--in-place` option, the `INPUT...` folder is also used as the `OUTPUT` folder, so you do not need to specify a separate `OUTPUT` folder.

### Examples

These are example commands:

{{< expandable-table >}}

| Example | Result |
| --- | --- |
| `mx convert --in-place C:\MxProjects\App-main` | Converts the app in folder *C:\MxProjects\App-main* to the Studio Pro version that the mx tool is bundled with. |
| `mx convert C:\Mendix\App1.mpk C:\Mendix\App2.mpk C:\Mendix\ConvertedProjects\` | Converts the *App1.mpk* and *App2.mpk* app packages that are in the *C:\\Mendix\\* folder and puts the results in the *C:\\Mendix\\ConvertedProjects\\* folder. |
| `mx convert --skip-error-check C:\Mendix\Packages\ C:\Mendix\ConvertedPackages\` | Converts all the app packages in the *C:\\Mendix\\Packages\\* folder to the *C:\\Mendix\\ConvertedPackages\\* folder without checking for errors. |

{{< /expandable-table >}}

### Return Codes

These are the return codes:

{{< expandable-table >}}

| Return Code | Description |
| --- | --- |
| `0` | The conversion was successful. |
| `1` | An internal error occurred. |
| `2` | There is something wrong with the command-line options. |
| `3` | Converting failed. |

{{< /expandable-table >}}

## mx check Command {#check}

The `mx check` command checks the app *.mpr* file for errors, warnings, deprecations, and [Best Practice Recommender](/refguide/best-practice-recommender/) recommendations.

{{% alert color="info" %}}
The *.mpr* file must be the same version as the mx tool.
{{% /alert %}}

### Usage

Use the following command pattern for `mx check`:

`mx check [OPTIONS] INPUT [Optional path to exported Suppress Warnings file (JSON)]`

These are the `OPTIONS`:

{{< expandable-table >}}

| Option | Shortcut | Result |
| --- | --- | --- |
| `--help`| | Shows help for the `mx check` command and exits. |
| `--warnings` | `-w` | Includes warnings in the output. |
| `--deprecations` | `-d` | Includes deprecations in the output. |
| `--best-practice` | `-b` | Includes all Best Practice Recommender checks in the output. |
| `--best-practice-codes` | `-c` | Includes only the Best Practice Recommender checks with the given comma-separated codes in the output, for example `MXP002,MXS004`. The checks and suppressions that you disabled in Studio Pro do not apply to this analysis. This option is available in Studio Pro 11.18 and above. |

{{< /expandable-table >}}

{{% alert color="info" %}}
Errors in the *.mpr* are always reported.
{{% /alert %}}

The Best Practice Recommender checks run only if the app has no errors. You can use only one of the `--best-practice` and `--best-practice-codes` options. If you use both options, give no codes, or give a code that does not exist, `mx check` shows an error message and the usage information before it loads the app.

For `INPUT`, enter a single *.mpr* file.

You can optionally specify the path to an exported suppress-warnings (JSON) file. If specified, `mx check -w` uses the list of suppressed warnings in the JSON file instead of reading from the *project-settings.user.json* file in the app directory.

### Examples

These are example commands:

{{< expandable-table >}}

| Example | Result |
| --- | --- |
| `mx check --help` | Displays the help text for the check command. |
| `mx check C:\MxProjects\App-main\App-main.mpr` | Checks the app at *C:\MxProjects\App-main\App-main.mpr* for errors. |
| `mx check C:\MxProjects\App-main\App-main.mpr -b` | Checks the app at *C:\MxProjects\App-main\App-main.mpr* for errors and all Best Practice Recommender recommendations. |
| `mx check C:\MxProjects\App-main\App-main.mpr -c MXP002,MXS004` | Checks the app at *C:\MxProjects\App-main\App-main.mpr* for errors and only the Best Practice Recommender recommendations with the codes MXP002 and MXS004. |
| `mx check C:\MxProjects\App-main\App-main.mpr --warnings --deprecations` | Checks the app at *C:\MxProjects\App-main\App-main.mpr* for errors, warnings, and deprecations. Suppressed warnings are read from the *project-settings.user.json* file in the app directory. |
| `mx check C:\MxProjects\App-main\App-main.mpr c:\MxFiles\my-exported-suppressed-warnings.json --warnings` | Checks the app at *C:\MxProjects\App-main\App-main.mpr* for errors and warnings. Suppressed warnings are read from the JSON file *my-exported-suppressed-warnings.json*. |
| `mx check C:\MxProjects\App-main\App-main.mpr -w -d -b` | Checks the app at *C:\MxProjects\App-main\App-main.mpr* for errors, warnings, deprecations, and all Best Practice Recommender recommendations. |

{{< /expandable-table >}}

### Return Codes

These are the return codes:

{{< expandable-table >}}

| Return Code | Description |
| --- | --- |
| `0` | No issues found. |
| `1` | Errors were found. |
| `2` | Warnings were found. |
| `4` | Deprecations were found. |
| `8` | Best Practice Recommender recommendations were found. |
| `16` | The options are not valid. This return code is available in Studio Pro 11.18 and above. |

{{< /expandable-table >}}

These values are logically combined with `OR` to indicate a mix of errors, warnings, deprecations, or performance recommendations.

For example:

* `3` if errors and warnings are found
* `7` if errors, warnings, and deprecations are found

## mx translate Command {#translate}

The `mx translate` command exports and imports all translatable texts in your Mendix app. This command is currently in public beta.

{{% alert color="warning" %}}
By default, this command excludes Marketplace modules from the exported texts. When Marketplace modules are updated, texts from a previous export will not import correctly, and your translations will be lost when you import a new version of a Marketplace module.
{{% /alert %}}

{{% alert color="info" %}}
The *.mpr* file must be the same version as the mx tool.
{{% /alert %}}

### Usage

Use the following command pattern for `mx translate`:

`mx translate [-i|-e] -t EXPORT_FORMAT -s LANGUAGE_CODE PROJECT TRANSLATION_PATH [OPTIONS]`

These are the required parameters:

{{< expandable-table >}}

| Option | Shortcut | Result |
| --- | --- | --- |
| `--import-translations` | `-i` | Imports translations from the specified translation directory. This is required if `--export-translations` is not specified. |
| `--export-translations` | `-e` | Exports translations to the specified translation directory. This is required if `--import-translations` is not specified. |
| `--type`  | `-t` | Specifies the file type. This can be either `xlsx` or `po`. |
| `--source-language-code`| `-s` | Specifies the ISO 639 language code (for example, `en_US`) to use as the source language. |

{{< /expandable-table >}}

For `PROJECT`, enter a single *.mpr* file.

For `TRANSLATION_PATH`, enter a file path to import or export the translation files.

These are the `OPTIONS`:

{{< expandable-table >}}

| Option | Shortcut | Result |
| --- | --- | --- |
| `--force-import`  | `-f` | Accepts some warnings and errors and continues the import process. |
| `--loose-version-check`  | `-l` | Converts the project to the version of the mx.exe if the versions differ. |
| `--include-marketplace-modules` | `-m` | Includes Marketplace modules in the output. By default, Marketplace modules are excluded. |

{{< /expandable-table >}}

{{% alert color="info" %}}
Errors in the *.mpr* are always reported.
{{% /alert %}}

### Examples

These are example commands:

{{< expandable-table >}}

| Example | Result |
| --- | --- |
| `mx translate --help` | Displays the help text for the translate command. |
| `mx translate -i -t po -s en_US C:\MxProjects\App-main\App-main.mpr C:\MxProjects\App-main\translations` | Imports *.po* files from *C:\MxProjects\App-main\translations* in to the app at *C:\MxProjects\App-main\App-main.mpr* with *en_US* as the source language code. |
| `mx translate -e -t xlsx -s en_US C:\MxProjects\App-main\App-main.mpr C:\MxProjects\App-main\translations` | Exports *.xlsx* files from the app at *C:\MxProjects\App-main\App-main.mpr* in to the directory at *C:\MxProjects\App-main\translations* with *en_US* as the source language code. |

{{< /expandable-table >}}

### Return Codes

These are the return codes:

{{< expandable-table >}}

| Return Code | Description |
| --- | --- |
| `0` | No issues found. |
| `100` | Validation error on the input. |
| `300` | Exception, something went wrong. |

{{< /expandable-table >}}

## mx sync-java-dependencies Command {#java-dependencies}

The `mx sync-java-dependencies` command synchronizes the managed Java dependencies configured in the project modules. This adds the corresponding *.jar* files to the `vendorlib` directory in the project root.

The input is a single *.mpr* file.

{{% alert color="info" %}}
The *.mpr* file must be the same version as the mx tool.
{{% /alert %}}

### Usage

Use the following command pattern for `mx sync-java-dependencies`:

`mx sync-java-dependencies INPUT`

For `INPUT`, enter an *.mpr* file.

### Examples

These are example commands:

{{< expandable-table >}}

| Example | Result |
| --- | --- |
| `mx sync-java-dependencies C:\Mendix\App1\App1.mpr` | Synchronizes the managed Java dependencies of the project. |

{{< /expandable-table >}}

### Return Codes

These are the return codes:

{{< expandable-table >}}

| Return Code | Description |
| --- | --- |
| `0` | The command ran successfully. |
| `1` | The command failed, for example, because the *.mpr* file could not be found. |

{{< /expandable-table >}}

## mx update-widgets Command {#update-widgets}

The `mx update-widgets` command updates widgets in the Mendix project to match the widget definitions in the *.mpk* files.

This command is used when widget definitions in *.mpk* files have been updated and you need to synchronize the project with these updated definitions.

The input is a single *.mpr* file.

{{% alert color="info" %}}
The *.mpr* file must be the same version as the mx tool, unless you use the `--loose-version-check` option.
{{% /alert %}}

### Usage

Use the following command pattern for `mx update-widgets`:

`mx update-widgets [OPTIONS] INPUT`

These are the `OPTIONS`:

| Option | Shortcut | Result |
| --- | --- | --- |
| `--loose-version-check` | `-l` | Automatically converts projects from earlier Mendix versions before updating widgets. |
| `--help` | | Shows help for the `mx update-widgets` command and exits. |

For `INPUT`, enter an *.mpr* file.

### Examples

These are example commands:

| Example | Result |
| --- | --- |
| `mx update-widgets C:\Mendix\App1\App1.mpr` | Updates widgets in the project at *C:\Mendix\App1\App1.mpr*. |
| `mx update-widgets --loose-version-check C:\Mendix\App1\App1.mpr` | Converts the project to the mx tool version if needed, then updates widgets. |

### Return Codes

These are the return codes:

| Return Code | Description |
| --- | --- |
| `0` | The command ran successfully. |

## mx collect-native-deps Command {#collect-native-deps}

The `mx collect-native-deps` command collects the native dependencies of a Mendix project and writes them to standard output in JSON format.

This command is used to retrieve a list of all native dependencies configured in the project, which is useful for build processes and dependency management.

The input is a single *.mpr* file.

{{% alert color="info" %}}
The *.mpr* file must be the same version as the mx tool.
{{% /alert %}}

### Usage

Use the following command pattern for `mx collect-native-deps`:

`mx collect-native-deps INPUT`

For `INPUT`, enter an *.mpr* file.

### Examples

These are example commands:

| Example | Result |
| --- | --- |
| `mx collect-native-deps C:\Mendix\App1\App1.mpr` | Collects native dependencies from the project and outputs them as JSON. |
| `mx collect-native-deps C:\Mendix\App1\App1.mpr > deps.json` | Collects native dependencies and saves the JSON output to *deps.json*. |

### Return Codes

These are the return codes:

| Return Code | Description |
| --- | --- |
| `0` | The command ran successfully. |
| `3` | The project is in an inconsistent state. |
| `5` | There are dependency conflicts. |

## mx rename-design-properties Command {#rename-design-properties}

The `mx rename-design-properties` command updates renamed design properties in the Mendix project.

This command is used after design properties have been renamed to update all references throughout the project to use the new property names.

The input is a single *.mpr* file.

{{% alert color="info" %}}
The *.mpr* file must be the same version as the mx tool.
{{% /alert %}}

### Usage

Use the following command pattern for `mx rename-design-properties`:

`mx rename-design-properties INPUT`

For `INPUT`, enter an *.mpr* file.

### Examples

These are example commands:

| Example | Result |
| --- | --- |
| `mx rename-design-properties C:\Mendix\App1\App1.mpr` | Updates renamed design properties in the project at *C:\Mendix\App1\App1.mpr*. |

### Return Codes

These are the return codes:

| Return Code | Description |
| --- | --- |
| `0` | The command ran successfully. |
