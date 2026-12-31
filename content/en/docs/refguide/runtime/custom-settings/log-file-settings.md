---
title: "Log File Settings"
url: /refguide/custom-settings/log-file-settings/
description: "Describes the custom settings that influence the behavior of the Mendix Runtime log files."
weight: 20
---

## Introduction

These are the log file settings that you can set.

## Log File Settings

The settings below influence the behavior of the log files. These settings can only be used on premises. In the cloud, these settings do not change any behavior.

{{< expandable-table >}}

| Name | Description | Default Value |
| --- | --- | --- |
| <a id="LogFileName" href="#LogFileName">LogFileName</a> | The name of the log file. The log files (actual log file plus back-up files) will be placed in the folder specified by the setting log path. | Application.log |
| <a id="MaxLogFileSize" href="#MaxLogFileSize">MaxLogFileSize</a> | The maximum size per log file. When the log file reaches this maximum size, the log file will be backed up and a new empty log file will be used. | 2097152 (2 MB) |
| <a id="MaxLogFileCount" href="#MaxLogFileCount">MaxLogFileCount</a> | The maximum count of log files preserved (actual file plus back-up files). When the maximum count is reached, the oldest backup file will be removed. | 10 |

{{< /expandable-table >}}
