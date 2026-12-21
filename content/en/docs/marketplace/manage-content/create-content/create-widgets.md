---
title: "Creating Widgets"
url: /appstore/guidelines-creating-widgets/
description: "Describes guidelines for creating widgets in the Marketplace."
weight: 2
tags: ["marketplace", "content creation", "guidelines", "widgets"]
---

## Introduction

Widgets are custom-built components that you can add to the pages of your Mendix app. Widgets that you publish to Mendix Marketplace should be pluggable widgets, which are based on React.

To learn how to build a widget, refer to the following documentation pages:

* [Build Pluggable Web Widgets](/howto/extensibility/pluggable-widgets/) – an overview of the how-to series
* [Build a Pluggable Web Widget: Part 1](/howto/extensibility/create-a-pluggable-widget-one/) – a step-by-step tutorial for building your first widget
* [Build a Pluggable Web Widget: Part 2 (Advanced)](/howto/extensibility/create-a-pluggable-widget-two/) – a tutorial on advanced widget features
* [Build a Pluggable Native Widget](/howto/extensibility/build-native-widget/) – a tutorial for widgets in native mobile apps
* [Pluggable Widgets API](/apidocs-mxsdk/apidocs/pluggable-widgets/) – reference documentation for the pluggable widgets API

## Guidelines for Creating Widgets

Follow these guidelines when developing widgets and submitting them to the Marketplace:

* The widget should be a pluggable widget.
* When writing variable and function names, use lower camel case. Example: `mySecondVariable`.
* Add code comments.
* Use descriptive variable and function names in both XML and JavaScript.
* A function should contain at most 200 lines of code.
* A function should do only one thing, and do it properly.
* Use hooks and functional components over class components.
* Create mobile test pages when the widget is made for mobile platforms.
* Submit a release build of the widget. For more information, see [Build a Pluggable Widget (Release Version)](/howto/extensibility/build-a-release-version-of-a-pluggable-widget/).
