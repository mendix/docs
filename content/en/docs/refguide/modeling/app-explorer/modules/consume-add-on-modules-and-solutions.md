---
title: "Consuming Add-on Modules and Solutions"
url: /refguide/consume-add-on-modules-and-solutions/
linktitle: "Consuming Add-on Modules and Solutions"
weight: 30
#If moving or renaming this doc file, implement a temporary redirect and let the respective team know they should update the URL in the product. See Mapping to Products for more details.
---

{{% alert color="warning" %}}

Add-on and solution modules will soon be deprecated. They are being replaced by other functionality that you can use across modules. For more information, see [Substitute Features for Add-On and Solution Modules](/refguide/substitute-features/). 

{{% /alert %}}

## Introduction

An *add-on module* is a special type of module that adds functionality to your app. It has Intellectual Property (IP) protection enabled and has the *.mxmodule* extension. An add-on module is developed to be a *standalone functionality* that other users can consume in their apps, for example, an add-on can be a connector. 

A *solution* is a Mendix app that has out-of-the-box solution suitable for multiple customers. Solution, as any other app, may consist of several modules, including app modules (standard modules) and add-on modules, but it also has solution modules that form the **solution core**. Solution modules have IP protection enabled. For more information on IP protection, see [IP Protection](/appstore/creating-content/sol-ip-protection/). 

## Limitations

When consuming add-on modules and solutions, you may come across the following limitations and known issues:

* When debugging add-on and solution modules, you cannot step into microflows, debugging will automatically use **Step Over**.
* If app modules and add-on modules or solutions have conflicting custom widgets, you are prompted with a warning showing the sources of the conflicts (module and widget package names) to find a workaround. An automatic fix is not implemented.
* When a constant is hidden, you cannot configure its value in the **App settings**. For more information on app settings, see the [Configuration Tab](/refguide/configurations-tab/) section in *App Settings*. 
* If there are add-on modules imported into Studio Pro and the application is deployed for Eclipse using menu option **App > Deploy for Eclipse**, there are known build failures in Java source code.
* If you set the default language to something other than English, and if there is no translation for that language, an error is thrown. To avoid this, set English as the default language.
* An add-on module that contains an extension cannot be replaced by an app module. For more information, see the [Replacing an Add-on or Solution Module with an App Module](#replace-with-app-module) section below.

## Importing an Add-on Module 

There are several ways to import an add-on module from the Marketplace. For more information, see the [Installing Marketplace Content](/appstore/use-content/#install) section in *Using Marketplace Content*.

You can also add an add-on module to your app not through the Marketplace. For more information, see the [Importing Module Package](/refguide/import-and-export/#import-module) section in *Importing and Exporting Apps, Modules, Widgets, and Documents*. 

## Importing a Solution Package 

A solution package is imported to your app as any other app package. For more information, see the [Importing App Packages](/refguide/import-and-export/#import-app-package) section in *Importing and Exporting Apps, Modules, Widgets, and Documents*. 

## Working with Add-on Modules and Solutions in Your App

When you import an add-on module, it shows up in the **Add-ons** folder in the App Explorer. The main difference of the add-on module is that the implementation details of some functionality and elements, such as microflows, are *hidden* from consumers so that IP is protected. This means that add-on modules have a clear API: you know which elements you can use. For example, when you open a microflow, you will see its API including the microflow and parameter documentation. You cannot see how the microflow is built, but you are able to use it in your app, for example, you can call the microflow with protected implementation from another microflow:

{{< figure src="/attachments/refguide/modeling/app-explorer/modules/consume-add-on-modules-and-solutions/protected-microflow.png" class="no-border" >}}

You also might not see the full domain model of the module, only entities, attributes, and associations that were specifically exposed by the publisher. The visible parts of the domain model are intended to be reused; hidden elements are not needed for proper use of the module.

## Replacing an Add-on or Solution Module with an App Module {#replace-with-app-module}

{{% alert color="info" %}}
This feature is available in Studio Pro 11.18 and above.
{{% /alert %}}

The publisher of an add-on or solution module can provide a new version of the module as a regular app module (an *.mpk* file). You can replace the add-on or solution module in your app with this app module, and keep the existing data of the module.

Before you start, make sure that the following conditions are met:

* Your app uses version control, and you have committed or reverted all your changes.
* No other module update is in progress.
* The app module has the same name as the add-on or solution module that it replaces.

To replace the module, do the following:

1. Import the app module in one of these ways:
    * Download the new version of the module from the Marketplace.
    * Right-click your app in the **App Explorer**, select **Import module package**, and select the *.mpk* file that the publisher provided.
2. Studio Pro asks whether you want to replace the existing module with the module in the package. Click **Yes**.
    {{% alert color="info" %}}Your app cannot contain both modules. If you click **No**, the import stops and the add-on or solution module stays in your app.{{% /alert %}}
3. Studio Pro converts the add-on or solution module to an app module and updates it to the new version with a [three-way merge](/refguide/updating-marketplace-modules/#three-way-merge-process). You do not have to select the original and new versions of the module. Studio Pro uses the add-on or solution module in your app as the original version and the imported module as the new version. If there are conflicts, resolve them. For more information on resolving conflicts, see [Combining Changes and Resolving Conflicts](/refguide/resolving-conflicts/).
4. When the update is complete, the bar at the top of Studio Pro shows **Update complete. Test your app and conclude the update.** Test your app, and then click **Commit** in this bar to commit the update. To undo the update instead, click **Cancel update**.

The [Rules for Replacing an Existing Module](/refguide/import-and-export/#replace-existing-modules) also apply here. For example, the data of the module is retained for the entities, attributes, and associations that keep their names in the new version. Data of elements that the publisher renamed or removed is no longer available.

## Replacing Solution Modules During a Solution Upgrade {#replace-during-solution-upgrade}

When a new version of a solution replaces solution modules with app modules of the same name, the data of these modules is also retained when you [upgrade the solution](/appstore/creating-content/sol-upgrade/). After the upgrade, Studio Pro lists the entities and attributes of the previous solution modules that no longer exist in the new versions. The data of these entities and attributes is no longer available. The same applies to associations that were renamed or removed, but these are not listed.

## Deleting a Consumed Add-on Module 

To delete an add-on module, do one of the following:

1. Right-click the module and select **Delete**.
1. Go to **App** > **Show App Directory in Explorer** to open the app folder; browse to the **modules** folder and remove the .*mxmodule* file from there.

The module is deleted from your app.

## Read More

* [IP Protection](/appstore/creating-content/sol-ip-protection/)
* [How to Use Marketplace Content](/appstore/use-content/)
* [Importing and Exporting Apps, Modules, Widgets, and Documents](/refguide/import-and-export/)
