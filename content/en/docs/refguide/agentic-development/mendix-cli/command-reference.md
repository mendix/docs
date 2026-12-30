---
title: "Mendix CLI Command Reference"
linktitle: "Command Reference"
url: /refguide/mendix-cli-command-reference/
aliases:
    - /refguide/mendix-cli/command-reference/
weight: 20
description: "Describes the commands and options of the mendix command of Mendix CLI, and how they relate to the mx command-line tool."
---

{{% alert color="info" %}}
Mendix CLI is in Public Beta. For more information, see [Release Status](/releasenotes/release-status/).
{{% /alert %}}

## Introduction

This page describes the Mendix CLI commands. You run them with the `mendix` command.

To see the list of commands, run `mendix help`. To see the commands of a group, run `mendix help <group>`. To see the options and exit codes of a command, run `mendix <group> <command> --help`.

## Compatibility with the mx Command-Line Tool {#mx-compatibility}

The `mendix legacy` group runs the commands of the Studio Pro [mx command-line tool](/refguide/mx-command-line-tool/) and writes the same lines, help, errors, and exit codes as `mx`. It does not need Studio Pro or `mx` on your machine. To use Mendix CLI in a script written for `mx`, replace `mx` with `mendix legacy`.

Mendix CLI supports 26 of the 30 `mx` commands, in the `legacy` group. It does not support the following commands:

* `git-merge`
* `dump-stack-trace`
* `show-private-values`
* `delete-private-values`

The last three read Studio Pro rather than the app.

## Project Argument {#project}

Where a command takes a project, you can pass one of the following:

* An *.mpr* file
* A folder that holds exactly one *.mpr* file
* An app package (*.mpk*) – Mendix CLI unpacks the package once into a folder beside it, named after the package. To choose another folder, use `--unpack-into <folder>`

## Commands from the mx Command-Line Tool {#mx-commands}

In Mendix CLI, these commands are in the `legacy` group, so you run them as `mendix legacy <command>`. They work the same way as the commands of the same name in the [mx command-line tool](/refguide/mx-command-line-tool/).

| Command | Description |
| --- | --- |
| `legacy check <project> [suppressions.json]` | Checks the app for errors, warnings, deprecations, and Best Practice recommendations, and writes the lines and exit codes of `mx check`. `mendix app check` reports the same findings in the Mendix CLI report. For more information, see [Check](#check). |
| `legacy convert -p <project>` | Upgrades the app in place to the current Mendix version, after a backup. Add `--dry-run` to only show the upgrade plan. Add `--to <version>` to upgrade to another supported version. |
| `legacy convert <package>... <output>` | Converts app packages (*.mpk*). |
| `legacy create-project [template]` | Creates an app, from the blank app or from a template. |
| `legacy module-import <package.mpk> <project>` | Imports a module package into the app and saves it. Use `--import-mode add`, `replace`, or `update`. With `update`, add `--original-mpk <package>` to merge a newer version of the module and keep your changes to it. |
| `legacy create-module-package`, `legacy create-project-package`, `legacy create-solution-package` | Exports a module, the app, or a solution as a package. |
| `legacy show-version <project>` | Shows the version of Studio Pro that last saved the app. |
| `legacy show-app-version`, `legacy set-app-version` | Shows or sets the version of the app. |
| `legacy show-module-version`, `legacy set-module-version` | Shows or sets the version of a module. |
| `legacy show-java-version <project>` | Shows the Java version of the app. |
| `legacy sync-java-dependencies <project>` | Downloads the managed Java libraries of the app into the `vendorlib` folder with Gradle. |
| `legacy dump-mpr`, `legacy analyze-mpr` | Exports the model as JSON, or reports the storage of the *.mpr* file. |
| `legacy export-security-overview`, `legacy export-update-assistant` | Exports the security overview, or the Java deprecations of the Update Assistant, as JSON or *.xlsx*. |
| `legacy diff <base> <mine> [output]` | Compares two *.mpr* files. |
| `legacy merge <base> <mine> <theirs>` | Merges three *.mpr* files into the second one, as Studio Pro version control does. |
| `legacy translate -e`, `legacy translate -i` | Exports the translatable texts to PO or *.xlsx*, or imports a translated file. |
| `legacy update-widgets`, `legacy rename-design-properties`, `legacy collect-native-deps` | Updates widgets to their package definitions, applies renamed design properties, or collects native dependencies. |
| `legacy apply-mpr-format-v1`, `legacy apply-mpr-format-v2` | Rewrites the *.mpr* file in storage format version 1 or 2. |

## Mendix CLI Commands {#cli-commands}

These commands are specific to Mendix CLI.

| Command | Description |
| --- | --- |
| `app check <project> [suppressions.json]` | Checks the app for errors, warnings, deprecations, and Best Practice recommendations. For more information, see [Check](#check). |
| `app convert -p <project>` | Upgrades the app in place, after a backup, to the latest Mendix version that your release supports. Add `--target-version <version>` to upgrade to another supported version, and `--dry-run` to only show the upgrade plan. |
| `app convert <package>... <output>` | Converts app packages (*.mpk*). |
| `app create [template]` | Creates an app, from the blank app or from a template. Add `--target-version <version>` to choose the Mendix version. |
| `app build <project>` | Builds a portable app package of the saved app with MxBuild. Use `-o <file.zip>` to name the output file, or `-d <folder>` to name the output folder. |
| `app run <project>` | Builds the saved app, starts it locally, prints its URL, and runs until you press <kbd>Ctrl</kbd> + <kbd>C</kbd>. Unsaved changes are not included. |
| `app test <project> [testflows]` | Starts the saved app locally, runs its native testflows, and stops the app. It requires an app of Mendix 11.18 or above. |
| `toolchain list` | Shows the build tools Mendix CLI uses for each Mendix version, and why. |
| `toolchain find` | Searches for an installed Studio Pro of each supported version, and saves it as the build tools of that version. |
| `toolchain set <path>` | Saves a Studio Pro installation you name as the build tools of its version. |
| `toolchain download [version]` | Downloads MxBuild and the Mendix Runtime from the Mendix content delivery network (CDN), on Linux and Windows. Without a version, it downloads the build tools of the latest Mendix version that your release supports. |
| `agents list` | Shows the AI agents on your machine, and whether the Mendix CLI MCP server is registered with each. |
| `agents setup` | Registers the MCP server with each AI agent it finds, and installs the `mendix` skill. Use `--agents <names>` to choose agents, and `--dry-run` to preview the changes. |
| `agents remove` | Removes what `agents setup` registered and installed. Use `--agents <names>` to choose agents. |
| `agents doctor` | Checks that each registration runs this `mendix`, that its server answers, and that its skill is current. |
| `agents export-skill [folder]` | Writes the `mendix` skill to the skills folder of an agent that `agents setup` does not know. |
| `mcp serve [project]` | Runs the MCP server for an AI agent. Add `--http` to serve it over HTTP, and `--read-only` to refuse every change to the app. For more information, see [Use Mendix CLI with External AI Agents](/refguide/mendix-cli-ai-agents/). |
| `skills list`, `skills show <name>`, `skills search <words>` | Lists the skills the MCP server teaches agents with, shows one skill, or searches them. |
| `script run <project> <file.scm>` | Runs a Scheme script against the app. Nothing is written unless the script saves. |
| `script repl [project]` | Opens an interactive Scheme prompt. |
| `script check`, `script format` | Checks or formats Scheme scripts. |
| `features list [project]` | Lists the features of Studio Pro that change what Mendix CLI reports, and their states. |
| `features set <name> on`, `features set <name> off`, `features unset <name>` | Saves the state of a feature for your user account, or removes it. |
| `update` | Updates a copy of Mendix CLI that the install script installed. Use `--check` to only compare your release with the latest one, and `--version <version>` or `--channel <name>` to choose a release. |
| `help [group]` | Shows the list of commands, or the commands of a group. |

## Check {#check}

The `mendix app check` command opens the app read-only and reports the same findings as `mx check`, grouped by document. It does not need build tools.

Errors are always included. Use the following options to include other findings:

* `-w` – warnings
* `-d` – deprecations
* `-p` – performance checks
* `-b` – all Best Practice recommendations
* `-c <codes>` – only the Best Practice recommendations with these codes, such as `MXP001,MXS004`, from Mendix 11.18

Use the following options to write the findings in another format:

* `-j <file>` – JSON, as `mx check` writes it; use `-j -` to write it to standard output
* `--sarif <file>` – Static Analysis Results Interchange Format (SARIF) 2.1.0, which GitHub code scanning and many editors read
* `--gnu` – one finding per line, as compilers write them

Without a suppressions file argument, Mendix CLI takes the suppression rules from the `project-settings.user.json` file of the app, as Studio Pro does.

For example, the following command reports errors and warnings, and writes a SARIF file:

```sh
mendix app check path/to/App.mpr -w --sarif findings.sarif
```

## Running Several Apps at the Same Time {#several-apps}

To test the integration between apps, such as an app that calls a REST service of another app, run each app in its own terminal:

1. Give each app a run configuration with its own runtime port and admin port. The default ports are 8080 and 8090, and Mendix CLI does not start an app when one of its ports is in use.
2. In the app that calls the service, set the location of the service to the runtime port of the other app, for example with a constant in the run configuration.
3. In a separate terminal for each app, run `mendix app run <project> --configuration <name>`. Start the app that offers the service first.

To stop an app, press <kbd>Ctrl</kbd> + <kbd>C</kbd> in its terminal.

{{% alert color="info" %}}
Through one MCP server, an agent can open and change several apps, but it usually runs one app at a time. To run several apps, start them from the command line.
{{% /alert %}}

## Common Options {#options}

The following options are available for commands that open a project. Not every command takes every option. To see the options of a command, run `mendix <group> <command> --help`.

| Option | Description |
| --- | --- |
| `--force-newer` | Opens an app saved by a newer Mendix version than Mendix CLI supports, read-only. Commands that write or build refuse this option. |
| `--unpack-into <folder>` | Unpacks an app package into this folder instead of beside the package. |
| `--cache <folder>` | Uses the cache in this folder instead of the `.mendix-cache/cli/` folder of the app. |
| `--timing` | Prints the time of each phase. |
| `--color <when>` | Shows color `auto`, `always`, or `never`. The `NO_COLOR` and `FORCE_COLOR` environment variables also change the default. |
| `--no-settings` | Leaves out the feature states that `mendix features set` saved, so that a local run equals the run of a pipeline. The `MENDIX_NO_SETTINGS` environment variable does the same. |
| `--feature <name=state>` | Sets a feature of Studio Pro on, off, or unset for the run, such as `--feature ad-hoc-sub-process=off`. You can repeat the option. |

## Exit Codes {#exit-codes}

The commands in the `legacy` group return the same exit codes as `mx`. For example, `mendix legacy check` combines the following codes:

* `1` – errors
* `2` – warnings
* `4` – deprecations
* `8` – Best Practice recommendations

Each code applies only to findings that the options include. To exit with `1` when a finding of a certain level or above is reported, use `mendix app check` with `--fail-on` set to `error`, `warning`, `deprecation`, or `info`. With `never`, a finding does not change the exit code.

Mendix CLI's own commands use the following exit codes. A command returns only some of them, and `mendix <group> <command> --help` ends with the codes of that command.

| Code | Meaning |
| --- | --- |
| `0` | The command succeeded. |
| `1` | The command ran, and its result needs attention, such as a finding in `app check`. |
| `2` | The arguments are wrong. |
| `3` | The input is not found. |
| `4` | The file is not a Mendix app file, or it is damaged. |
| `5` | The app is too old to open. |
| `6` | The app is too new to open. |
| `7` | Another writer has locked the app. |
| `9` | An output cannot be written. |
| `12` | The build tools are missing or invalid. |
| `130` | You stopped the command with <kbd>Ctrl</kbd> + <kbd>C</kbd>. |

The other shared codes are `10` for permission denied, `11` for an invalid configuration, `13` for a failed download, `14` for failed authentication, `15` for a timeout, `16` for an app with errors, `17` for a platform or version that is not supported, and `18` for an internal error. Commands also have codes of their own from `64`, such as `64` when `app build` or `app run` cannot build or start the app, and `66` when `app convert` fails or refuses.

## Read More

* [mx Command-Line Tool](/refguide/mx-command-line-tool/)
* [Automate Mendix Apps in CI/CD with Mendix CLI](/refguide/mendix-cli-ci-cd/)
