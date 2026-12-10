---
title: "Automate Mendix Apps in CI/CD with Mendix CLI"
linktitle: "CI/CD and Automation"
url: /refguide/mendix-cli/ci-cd/
weight: 40
description: "Describes how to use Mendix CLI in CI/CD pipelines and scripts to check, upgrade, and build Mendix apps."
---

{{% alert color="warning" %}}
Mendix CLI is in Public Beta. For more information, see [Release Status](/releasenotes/release-status/).
{{% /alert %}}

## Introduction

Mendix CLI runs without Studio Pro, on macOS, Linux, and Windows. This makes it suitable for CI/CD pipelines and scripts, such as a pipeline that checks every merge request for errors, or a job that builds a deployment package.

This how-to shows you how to do the following:

* Install Mendix CLI in a pipeline
* Check an app and report the findings
* Build a portable app package
* Reuse scripts written for the mx command-line tool

## Prerequisites

Before starting this how-to, make sure you have the following:

* A pipeline runner on macOS, Linux, or Windows that can install Mendix CLI – for more information, see [Install Mendix CLI](/refguide/mendix-cli/install/)
* To build packages, the build tools and a Java Development Kit (JDK) on the runner – for more information, see the [Setting Up Build Tools](/refguide/mendix-cli/install/#build-tools) section of *Install Mendix CLI*

## Installing Mendix CLI in a Pipeline {#install}

Install Mendix CLI with the install script in a pipeline step. On a Linux runner, add the following commands to the step:

```sh
curl -fsSL https://artifacts.rnd.mendix.com/mendix-cli/channels/install.sh | sh -s -- --no-modify-path
export PATH="$HOME/.local/bin:$PATH"
mendix --version
```

To get the same release on every run, add `--version <version>` after `--no-modify-path`.

## Checking an App {#check}

Use `mendix check` to fail a pipeline when the app has errors. The check opens the app read-only and does not need build tools.

```sh
mendix check path/to/App.mpr -w --fail-on error
```

The `--fail-on` option makes the command exit with `1` when it reports a finding of that level or above, and `0` otherwise. Without it, `mendix check` exits with the combined exit codes of `mx check`, as described in the [Exit Codes](/refguide/mendix-cli/command-reference/#exit-codes) section of *Mendix CLI Command Reference*.

To show the findings in your code platform, write them in another format:

* `--sarif <file>` – writes a Static Analysis Results Interchange Format (SARIF) 2.1.0 file, which GitHub code scanning and many editors read
* `-j <file>` – writes the JSON that `mx check` writes
* `--gnu` – writes one finding per line, as compilers write them, which many CI systems recognize

The following example writes a SARIF file and fails on warnings:

```sh
mendix check path/to/App.mpr --sarif findings.sarif --fail-on warning
```

{{% alert color="info" %}}
The checks of Mendix CLI do not yet cover everything Studio Pro checks. A clean result does not prove your app is valid.
{{% /alert %}}

## Checking an Upgrade {#upgrade}

To see what an upgrade to the current Mendix version changes without writing anything, run the following command:

```sh
mendix convert -p path/to/App.mpr --dry-run
```

Without `--dry-run`, the command backs up the app into `.mendix-cache/cli/upgrade/`, checks it, and saves it in the new version. It does not ask for confirmation.

## Building a Portable App Package {#build}

To build a portable app package of the app, run the following command:

```sh
mendix create-portable-package path/to/App.mpr -o build/App.zip
```

The output file must not exist yet. On a Linux runner, run `mendix toolchain download` first to get MxBuild and the Mendix Runtime.

## Reusing `mx` Scripts {#mx-scripts}

The `mendix` command accepts the command lines of the [mx command-line tool](/refguide/mx-command-line-tool/) and exits with the same exit codes. To run a script written for `mx`, replace `mx` with `mendix`, and set the `MENDIX_OUTPUT` environment variable to `legacy` so that the script reads the output that `mx` writes:

```sh
export MENDIX_OUTPUT=legacy
mendix check path/to/App.mpr -j findings.json
```

For more information, see the [Compatibility with mx](/refguide/mendix-cli/command-reference/#mx-compatibility) section of *Mendix CLI Command Reference*.

## Read More

* [Mendix CLI Command Reference](/refguide/mendix-cli/command-reference/)
* [MxBuild](/refguide/mxbuild/)
