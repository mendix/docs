---
title: "Mendix CLI Command Reference"
linktitle: "Command Reference"
url: /refguide/mendix-cli/command-reference/
weight: 20
description: "Describes the commands and options of the mendix command of Mendix CLI, and how they relate to the mx command-line tool."
---

{{% alert color="warning" %}}
Mendix CLI is in Public Beta. For more information, see [Release Status](/releasenotes/release-status/).
{{% /alert %}}

## Introduction

This page describes the Mendix CLI commands. You run them with the `mendix` command.

To see the list of commands, run `mendix help`. To see the options and exit codes of a command, run `mendix <command> --help`.

## Compatibility with the mx Command-Line Tool{#mx-compatibility}

The `mendix` command accepts the command lines of the Studio Pro [mx command-line tool](/refguide/mx-command-line-tool/) and exits with the same exit codes. It does not need Studio Pro or `mx` on your machine. To use Mendix CLI in a script written for `mx`, replace `mx` with `mendix`.

By default, `mendix` writes a report for people to read, with color in a terminal. To get the output, help, and errors that `mx` writes, add the `--legacy` option or set the `MENDIX_OUTPUT` environment variable to `legacy`.

Mendix CLI supports most `mx` commands. There are a few exceptions; it does not support the following commands`:

* `git-merge`
* `dump-stack-trace`
* `show-private-values`
* `delete-private-values`.

The last three read Studio Pro rather than the app.

## Project Argument {#project}

Where a command takes a project, you can pass one of the following:

* An *.mpr* file
* A folder that holds exactly one *.mpr* file
* An app package (*.mpk*) – Mendix CLI unpacks the package once into a folder beside it, named after the package. To choose another folder, use `--unpack-into <folder>`

## Commands from the mx Command-Line Tool{#mx-commands}

These commands work the same way as the commands of the same name in the [mx command-line tool](/refguide/mx-command-line-tool/).

| Command | Description |
| --- | --- |
| `check <project> [suppressions.json]` | Checks the app for errors, warnings, deprecations, and Best Practice recommendations. For more information, see [Check](#check). |
| `convert -p <project>` | Upgrades the app in place to the current Mendix version, after a backup. Add `--dry-run` to only show the upgrade plan. Add `--to <version>` to upgrade to another supported version. |
| `convert <package>... <output>` | Converts app packages (*.mpk*). |
| `create-project [template]` | Creates an app, from the blank app or from a template. |
| `module-import <package.mpk> <project>` | Imports a module package into the app and saves it. Use `--import-mode add`, `replace`, or `update`. With `update`, add `--original-mpk <package>` to merge a newer version of the module and keep your changes to it. |
| `create-module-package`, `create-project-package`, `create-solution-package` | Exports a module, the app, or a solution as a package. |
| `show-version <project>` | Shows the version of Studio Pro that last saved the app. |
| `show-app-version`, `set-app-version` | Shows or sets the version of the app. |
| `show-module-version`, `set-module-version` | Shows or sets the version of a module. |
| `show-java-version <project>` | Shows the Java version of the app. |
| `sync-java-dependencies <project>` | Downloads the managed Java libraries of the app into the `vendorlib` folder with Gradle. |
| `dump-mpr`, `analyze-mpr` | Exports the model as JSON, or reports the storage of the *.mpr* file. |
| `export-security-overview`, `export-update-assistant` | Exports the security overview, or the Java deprecations of the Update Assistant, as JSON or *.xlsx*. |
| `diff <base> <mine> [output]` | Compares two *.mpr* files. |
| `merge <base> <mine> <theirs>` | Merges three *.mpr* files into the second one, as Studio Pro version control does. |
| `translate -e`, `translate -i` | Exports the translatable texts to PO or *.xlsx*, or imports a translated file. |
| `update-widgets`, `rename-design-properties`, `collect-native-deps` | Updates widgets to their package definitions, applies renamed design properties, or collects native dependencies. |
| `apply-mpr-format-v1`, `apply-mpr-format-v2` | Rewrites the *.mpr* file in storage format version 1 or 2. |

## Mendix CLI Commands {#cli-commands}

These commands are specific to Mendix CLI.

| Command | Description |
| --- | --- |
| `create-portable-package <project>` | Builds a portable app package of the saved app with MxBuild. Use `-o <file.zip>` to name the output file, or `-d <folder>` to name the output folder. |
| `run-app <project>` | Builds the saved app, starts it locally, prints its URL, and runs until you press <kbd>Ctrl</kbd> + <kbd>C</kbd>. Unsaved changes are not included. |
| `toolchain list` | Shows the build tools Mendix CLI uses for each Mendix version, and why. |
| `toolchain find` | Searches for an installed Studio Pro of each supported version, and saves it as the build tools of that version. |
| `toolchain set <path>` | Saves a Studio Pro installation you name as the build tools of its version. |
| `toolchain download [version]` | Downloads MxBuild and the Mendix Runtime from the Mendix content delivery network (CDN), on Linux and Windows. |
| `agents list` | Shows the AI agents on your machine, and whether the Mendix CLI MCP server is registered with each. |
| `agents setup` | Registers the MCP server with each AI agent it finds. Use `--agents <names>` to choose agents, and `--dry-run` to preview the changes. |
| `agents remove` | Removes what `agents setup` registered. |
| `agents doctor` | Checks that each registration runs this `mendix` and that its server answers. |
| `run-mcp-server [project]` | Runs the MCP server for an AI agent. For more information, see [Use Mendix CLI with External AI Agents](/refguide/mendix-cli/ai-agents/). |
| `export-skills <folder>`, `show-skill` | Writes the agent skills of the MCP server to a folder, or shows one skill. |
| `show-conversion-diagnostics <project>` | Lists the conversion diagnostics an upgrade or a save left open. |
| `resolve-conversion-diagnostics <project>` | Marks conversion diagnostics resolved, with a note. |
| `run-scheme <project> <file.scm>` | Runs a Scheme script against the app. Nothing is written unless the script saves. |
| `run-scheme-repl [project]` | Opens an interactive Scheme prompt. |
| `check-scheme`, `format-scheme` | Checks or formats Scheme scripts. |
| `metamodels` | Lists the Mendix versions this release supports. |
| `help [command]` | Shows the list of commands, or the options of a command. |

## Check {#check}

The `mendix check` command opens the app read-only and reports the same findings as `mx check`, grouped by document. It does not need build tools.

Errors are always included. Use the following options to include other findings:

* `-w` – warnings
* `-d` – deprecations
* `-p` – performance checks
* `-b` – all Best Practice recommendations

Use the following options to write the findings in another format:

* `-j <file>` – JSON, as `mx check` writes it
* `--sarif <file>` – Static Analysis Results Interchange Format (SARIF) 2.1.0, which GitHub code scanning and many editors read
* `--gnu` – one finding per line, as compilers write them

Without a suppressions file argument, Mendix CLI takes the suppression rules from the `project-settings.user.json` file of the app, as Studio Pro does.

For example, the following command reports errors and warnings, and writes a SARIF file:

```sh
mendix check path/to/App.mpr -w --sarif findings.sarif
```

## Common Options {#options}

The commands that open a project take the following options:

| Option | Description |
| --- | --- |
| `--metamodel <version>` | Runs the command in the engine of this Mendix version, instead of the version Mendix CLI picks. The `MENDIX_METAMODEL` environment variable does the same. |
| `--force-newer` | Opens an app saved by a newer Mendix version than Mendix CLI supports, read-only. Commands that write or build refuse this option. |
| `--unpack-into <folder>` | Unpacks an app package into this folder instead of beside the package. |
| `--cache <folder>` | Uses the cache in this folder instead of the `.mendix-cache/cli/` folder of the app. |
| `--timing` | Prints the time of each phase. |
| `--legacy` | Writes the output, help, and errors that `mx` writes. |
| `--color <when>` | Shows color `auto`, `always`, or `never`. The `NO_COLOR` and `FORCE_COLOR` environment variables also change the default. |

## Exit Codes {#exit-codes}

The commands that `mendix` shares with `mx` return the same exit codes as `mx`. For example, `mendix check` combines the following codes:

* `1` – errors
* `2` – warnings
* `4` – deprecations
* `8` – Best Practice recommendations

Each code applies only to findings that the options include. To exit with `1` when a finding of a certain level or above is reported, use `--fail-on` with `error`, `warning`, `deprecation`, or `info`.

The Mendix CLI commands use the following exit codes:

| Code | Meaning |
| --- | --- |
| `0` | The command succeeded. |
| `1` | The command reported findings. |
| `100` | The arguments are wrong. |
| `111` | The project file is not found. |
| `200` | An output cannot be written. |
| `300` | The command failed, such as a script error, a refusal, or a failed build. |
| `400` | Mendix CLI cannot open the Mendix version of the app. |

{{% alert color="info" %}}
On Linux and macOS, a shell reads only the lowest byte of an exit code. A shell receives `300` as `44`, and `400` as `144`.
{{% /alert %}}

## Read More

* [mx Command-Line Tool](/refguide/mx-command-line-tool/)
* [Automate Mendix Apps in CI/CD with Mendix CLI](/refguide/mendix-cli/ci-cd/)
