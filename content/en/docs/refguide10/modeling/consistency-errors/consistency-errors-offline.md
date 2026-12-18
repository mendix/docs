---
title: "Offline-First Consistency Errors"
url: /refguide10/consistency-errors-offline/
description: "Describes consistency errors for offline-first apps in Mendix Studio Pro and the way to fix them."
---

## Introduction

This document lists the consistency errors and warnings that Studio Pro reports for [offline-first](/refguide10/mobile/building-efficient-mobile-apps/offlinefirst-data/) apps, those errors' causes, and how to fix them. 

An offline-first app runs on a device that cannot always reach the Mendix Runtime, and works with data stored in a local database. Because of this, some functionality that works in an online app is not available. Studio Pro checks every page, nanoflow, and microflow call that is reachable from an offline-based navigation profile (the native mobile profile or one of the web offline profiles), and reports an error when it finds something that cannot work offline.

{{% alert color="info" %}}
For errors found on a page, the **Errors** pane shows the path from the navigation profile to that page in the error details. Use this path to find out why the page is considered part of the offline profile.
{{% /alert %}}

## Page and Widget Consistency Errors {#pages-widgets}

The errors below occur on pages that are reachable from an offline-based navigation profile.

### Error Code: CE0437

* **CE0437 error message** – *Using a microflow as a home page is not supported for offline apps.*
* **Cause** – If the default home page or a role-based home page of an offline-based navigation profile is a microflow. A microflow runs on the server, so it cannot be used to start an app that has to work without a connection.
* **Fix** – Open **Navigation**, select the offline navigation profile, and do one of the following:
    * If the microflow is the **Default home page**, click **Select** and select a page.
    * If the microflow is a role-based home page, click **Edit** next to **Role-based home pages**, select the user role, click **Select target**, and select a page:

        {{< figure src="/attachments/refguide10/modeling/consistency-errors/consistency-errors-offline/role-based-home-pages.png" alt="Selecting the Target of a Role-Based Home Page" class="no-border" >}}

### Error Code: CE0663

* **CE0663 error message** – *Entity constraints in custom widgets cannot be used on pages that are accessible through an offline-based navigation profile.*
* **Cause** – If a property of a custom widget has a constraint on its entity.
* **Fix** – Remove the constraint from the property of the widget.

### Error Code: CE0984

* **CE0984 error message** – *List views with templates are not supported on pages that are accessible through an offline-based navigation profile.*
* **Cause** – If a list view has templates for specializations of its entity.
* **Fix** – Remove the templates for the specializations from the list view.

### Error Code: CE1202

* **CE1202 error message** – *Associations with owner 'Both' cannot be used on pages that are accessible through an offline-based navigation profile.*
* **Cause** – If a reference selector uses an association of which the owner is set to **Both**. Offline-first apps only support the default association owner. An association has the owner **Both** when its multiplicity is one-to-one, or when it is many-to-many and both entities refer to each other.
* **Fix** – Do one of the following:
    * For a one-to-one association, open the properties of the association in the domain model and change the **Multiplicity** to **[1 - \*]**:

        {{< figure src="/attachments/refguide10/modeling/consistency-errors/consistency-errors-offline/association-multiplicity.png" alt="Multiplicity of a One-to-One Association Changed to One-to-Many" class="no-border" >}}

    * For a many-to-many association, replace the association as described for error code CE8973.

### Error Code: CE1347

* **CE1347 error message** – *{Element} cannot be used on pages that are accessible through an offline-based navigation profile.*
* **Cause** – If the page contains a reference set selector, an input reference set selector, or a file manager, or if a widget on the page uses one of the following workflow actions as its event: **Call workflow**, **Show user task page**, **Complete user task**, or **Show workflow admin page**. Workflows are executed on the server and are not available offline.
* **Fix** – Do one of the following:
    * Remove the widget from the page.
    * Select a different action for the event.
    * Move the widget to a page that is only reachable from an online navigation profile.

### Error Code: CE1477

* **CE1477 error message** – *Attribute paths cannot be used for sorting on pages that are accessible through an offline-based navigation profile.*
* **Cause** – If the sort order of a grid uses an attribute of an associated entity.
* **Fix** – Sort on an attribute of the entity of the grid.

### Error Code: CE2282

* **CE2282 error message** – *Attribute paths in grid columns cannot be used on pages that are accessible through an offline-based navigation profile.*
* **Cause** – If a data grid column shows an attribute of an associated entity.
* **Fix** – Do one of the following:
    * Select an attribute of the entity of the data grid.
    * Use a list view, and show the attribute of the associated entity in a nested data view.

### Error Code: CE3852

* **CE3852 error message** – *Grids with a search bar are not supported on pages that are accessible through an offline-based navigation profile.*
* **Cause** – If the **Show search bar** property of a grid is set to a value other than **Never**.
* **Fix** – Set the **Show search bar** property of the grid to **Never**.

### Error Code: CE4614

* **CE4614 error message** – *List views with a search field containing steps are not supported on pages that are accessible through an offline-based navigation profile.*
* **Cause** – If the search field of a list view searches on an attribute of an associated entity.
* **Fix** – Open the search configuration of the list view and select only attributes of the entity of the list view.

### Error Code: CE4777

* **CE4777 error message** – *Entity paths with multiple steps cannot be used on pages that are accessible through an offline-based navigation profile.*
* **Cause** – If the data source of a widget, for example a data view, follows more than one association.
* **Fix** – Shorten the entity path to at most one association. For example, nest data views so that each one follows a single association.

### Error Code: CE5048

* **CE5048 error message** – *Calculated attributes cannot be used on pages that are accessible through an offline-based navigation profile.*
* **Cause** – If a widget is connected to a calculated attribute. The value is calculated by a microflow on the server, so it is not available on the device.
* **Fix** – Remove the widget, or connect it to a different attribute.

### Error Code: CE5257

* **CE5257 error message** – *Edit buttons with pages for specializations cannot be used on pages that are accessible through an offline-based navigation profile.*
* **Cause** – If a widget opens a page and has pages configured in **Page for specializations**.
* **Fix** – Remove the pages from **Page for specializations**.

### Error Code: CE6154

* **CE6154 error message** – *List views with a search field containing numeric attributes are not supported on pages that are accessible through an offline-based navigation profile.*
* **Cause** – If the search field of a list view searches on a numeric attribute.
* **Fix** – Open the search configuration of the list view and remove the numeric attributes.

### Error Code: CE6206

* **CE6206 error message** – *Attribute paths with multiple steps cannot be used on pages that are accessible through an offline-based navigation profile.*
* **Cause** – If a widget is connected to an attribute through more than one association.
* **Fix** – Shorten the attribute path to at most one association. For example, place the widget in a nested data view that has the associated object as its data source.

### Error Code: CE7079

* **CE7079 error message** – *{DataSourceType} data source cannot be used on pages that are accessible through an offline-based navigation profile.*
* **Cause** – If a widget other than a data view, for example a list view, uses an association as its data source.
* **Fix** – Select a different type of data source for the widget. For example, use a nanoflow that retrieves the associated objects.

### Error Code: CE8221

* **CE8221 error message** – *Associations with owner 'Both' cannot be changed on pages that are accessible through an offline-based navigation profile.*
* **Cause** – If a nanoflow changes an association of which the owner is set to **Both**. Offline-first apps only support the default association owner. An association has the owner **Both** when its multiplicity is one-to-one, or when it is many-to-many and both entities refer to each other.
* **Fix** – Do one of the following:
    * For a one-to-one association, open the properties of the association in the domain model and change the **Multiplicity** to **[1 - \*]**:

        {{< figure src="/attachments/refguide10/modeling/consistency-errors/consistency-errors-offline/association-multiplicity.png" alt="Multiplicity of a One-to-One Association Changed to One-to-Many" class="no-border" >}}

    * For a many-to-many association, replace the association as described for error code CE8973.

### Error Code: CE8973

* **CE8973 error message** – *Reference sets cannot be used on pages that are accessible through an offline-based navigation profile.*
* **Cause** – If a many-to-many association (a reference set) is used in one of the following ways:
    * A nanoflow changes the association
    * A nanoflow retrieves objects over the association
    * An expression in a nanoflow refers to the association
    * A property of a custom widget follows the association
* **Fix** – Replace the many-to-many association with an extra entity that has one-to-many associations with the two entities. For more information, see the [Many-to-Many Associations](/refguide10/mobile/building-efficient-mobile-apps/offlinefirst-data/best-practices/#many-to-many) section of *Offline Best Practices*.

### Error Code: CE9127

* **CE9127 error message** – *'Constrained by' cannot be used on pages that are accessible through an offline-based navigation profile.*
* **Cause** – If the **Constrained by** property of a reference selector is set.
* **Fix** – Clear the **Constrained by** property of the reference selector.

### Error Code: CE9269

* **CE9269 error message** – *Custom widget '{WidgetName}' is not offline capable and cannot be used on pages that are accessible through an offline-based navigation profile.*
* **Cause** – If the page contains a pluggable or custom widget that is not marked as offline capable in its widget definition.
* **Fix** – Do one of the following:
    * Replace the widget with one that is offline capable.
    * If you maintain the widget and it works without a connection to the Mendix Runtime, set `offlineCapable="true"` in the widget definition XML. For more information, see [Pluggable Widgets API](/apidocs-mxsdk/apidocs/pluggable-widgets-10/).

### Error Code: CE9899

* **CE9899 error message** – *AutoNumber attributes cannot be used on pages that are accessible through an offline-based navigation profile.*
* **Cause** – If a widget is connected to an attribute of type AutoNumber. The server assigns the number, so the value is not available on the device. For more information, see the [Autonumbers and Calculated Attributes](/refguide10/mobile/building-efficient-mobile-apps/offlinefirst-data/best-practices/#autonumbers) section of *Offline Best Practices*.
* **Fix** – Remove the widget, or connect it to a different attribute.

## Object Deletion {#delete}

The errors below occur when objects are deleted.

### Error Code: CE6900

* **CE6900 error message** – *Variable '{VariableName}' is a non-persistable entity, which is not allowed in a delete action called from a nanoflow on pages that are accessible through an offline-based navigation profile.*
* **Cause** – If a **Delete** activity in a nanoflow deletes an object of a non-persistable entity.
* **Fix** – Remove the **Delete** activity from the nanoflow.

### Error Code: CE6903

* **CE6903 error message** – *Delete client action is not allowed with a non-persistable entity, '{EntityName}', on pages that are accessible through an offline-based navigation profile.*
* **Cause** – If a **Delete** button deletes an object of a non-persistable entity.
* **Fix** – Remove the **Delete** button from the page.

### Error Code: CE6904

* **CE6904 error message** – *Entity '{EntityName}' has the following association '{AssociationName}' that has a non-default association delete behavior which is not allowed to be deleted on pages that are accessible through an offline-based navigation profile.*
* **Cause** – If a **Delete** activity in a nanoflow or a **Delete** button deletes an object of a persistable entity, and that entity has an association with a delete behavior other than the default. Offline-first apps cannot apply delete behavior on the device.
* **Fix** – Open the properties of the association in the domain model. In the **On delete of** section for the entity of the object that is deleted, select the option that keeps the associated objects:

    {{< figure src="/attachments/refguide10/modeling/consistency-errors/consistency-errors-offline/association-delete-behavior.png" alt="Default Delete Behavior of an Association" class="no-border" >}}

    If associated objects have to be deleted as well, delete them explicitly in the nanoflow.

## Microflow Calls from an Offline Profile {#microflow-calls}

A microflow can be called from an offline-first app, for example with a **Call microflow** activity in a nanoflow or as a data source. Objects of persistable entities that do not have the **Online** synchronization mode can be different on the device and on the server, so they cannot be passed to or returned from such a microflow. For more information, see the [Microflows](/refguide10/mobile/building-efficient-mobile-apps/offlinefirst-data/best-practices/#microflows) section of *Offline Best Practices*.

### Error Code: CE4995

* **CE4995 error message** – *Persistable entities with an offline synchronization mode are not allowed to be return values when calling a microflow from a nanoflow on pages that are accessible through an offline-based navigation profile.*
* **Cause** – If the microflow returns an object or a list of a persistable entity that does not have the **Online** synchronization mode.
* **Fix** – Do one of the following:
    * Return a non-persistable object or a primitive value.
    * Do not return the objects. Synchronize after the microflow call and retrieve the objects from the local database.

### Error Code: CE6897

* **CE6897 error message** – *Parameter '{ParameterName}' is a persistable entity with an offline synchronization mode, which is not allowed in a microflow called from a nanoflow on pages that are accessible through an offline-based navigation profile.*
* **Cause** – If a parameter of the microflow is an object or a list of a persistable entity that does not have the **Online** synchronization mode.
* **Fix** – Do one of the following:
    * Pass a non-persistable object or primitive values instead.
    * Commit and synchronize the object before calling the microflow, pass an attribute that identifies it, and retrieve the object in the microflow.

### Error Code: CE6898

* **CE6898 error message** – *Parameter '{ParameterName}' is associated to a persistable entity with an offline synchronization mode over path '{Path}', which is not allowed in a microflow called from a nanoflow on pages that are accessible through an offline-based navigation profile.*
* **Cause** – If a parameter of the microflow is an object or a list of a non-persistable entity that is associated, directly or indirectly, with a persistable entity that does not have the **Online** synchronization mode. The path in the message shows the associations that lead to that entity.
* **Fix** – Use a non-persistable entity that has no association path to such an entity.

### Error Code: CE6899

* **CE6899 error message** – *Return type '{EntityName}' is associated to a persistable entity over path '{Path}', which is not allowed in a microflow called from a nanoflow on pages that are accessible through an offline-based navigation profile.*
* **Cause** – If the microflow returns an object or a list of a non-persistable entity that is associated, directly or indirectly, with a persistable entity that does not have the **Online** synchronization mode.
* **Fix** – Return a non-persistable entity that has no association path to such an entity.

## Synchronization Mode Consistency Errors {#sync-modes}

These errors are related to the synchronization mode of entities, which you configure with **Configure synchronization** in the navigation profile. For more information, see the [Customizable Synchronization](/refguide10/mobile/building-efficient-mobile-apps/offlinefirst-data/synchronization/#customizable-synchronization) section of *Offline Synchronization* and [Online Synchronization Mode](/refguide10/mobile/building-efficient-mobile-apps/offlinefirst-data/online-sync-mode/).

To change the synchronization mode of an entity, open **Navigation**, select the offline navigation profile, click **Configure synchronization**, and select a mode for the entity.

### Error Code: CE0559

* **CE0559 error message** – *Multiple synchronization configurations found for entity '{EntityName}'.*
* **Cause** – If the navigation profile contains more than one synchronization configuration for the same entity.
* **Fix** – Open **Navigation**, select the profile, click **Configure synchronization**, and configure the synchronization mode of the entity again so that only one configuration remains.

### Error Code: CE1686

* **CE1686 error message** – *Specialization '{Specialization}' should have an offline synchronization mode as its generalization ('{Generalization}') has an offline synchronization mode*
* **Cause** – If an entity has the **Online** synchronization mode, but one of its generalizations does not. Objects of the specialization can be sent to the device as objects of the generalization, and the device must be able to store them.
* **Fix** – Do one of the following:
    * Select a synchronization mode other than **Online** for the specialization.
    * Set the synchronization mode of the generalization to **Online**.

### Error Code: CE2011

* **CE2011 error message** – *Cannot query the entity {EntityName} which is an entity with an offline sync mode, because of the specializations with an online sync mode: {SpecializationNames}*
* **Cause** – If a data source or a **Retrieve** activity retrieves objects of an entity that does not have the **Online** synchronization mode, while one or more of its specializations do. Retrieving the generalization also retrieves its specializations, and these are not stored in the same place.
* **Fix** – Do one of the following:
    * Give all entities in the generalization hierarchy the same kind of synchronization mode.
    * Retrieve a specialization instead of the generalization.

### Error Code: CE2012

* **CE2012 error message** – *Cannot query the entity {EntityName} which is an entity with an online sync mode, because of the specializations with an offline sync mode: {SpecializationNames}*
* **Cause** – If a data source or a **Retrieve** activity retrieves objects of an entity with the **Online** synchronization mode, while one or more of its specializations do not have that mode.
* **Fix** – Do one of the following:
    * Give all entities in the generalization hierarchy the same kind of synchronization mode.
    * Retrieve a specialization instead of the generalization.

### Error Code: CE2994

* **CE2994 error message** – *Cannot refer to entity '{Entity}' (having '{Mode}' synchronization mode) in an XPath constraint, because it has a conflicting synchronization mode with the source entity '{SourceEntity}' (having '{SourceMode}' synchronization mode) of the XPath constraint.*
* **Cause** – If an XPath constraint on an entity that does not have the **Online** synchronization mode refers to an entity that does, or the other way around. The constraint is evaluated either on the device or on the server, and the data of the other entity is not available or can be different there.
* **Fix** – Do one of the following:
    * Remove the entity from the XPath constraint.
    * Give both entities the same kind of synchronization mode.

### Error Code: CE2995

* **CE2995 error message** – *Cannot refer to association '{Association}' in an XPath constraint, because it is owned by entity '{Entity}' (having '{Mode}' synchronization mode) which has a conflicting synchronization mode with the source entity '{SourceEntity}' (having '{SourceMode}' synchronization mode) of the XPath constraint.*
* **Cause** – If an XPath constraint on an entity that does not have the **Online** synchronization mode uses an association that is owned by an entity that does, or the other way around.
* **Fix** – Do one of the following:
    * Remove the association from the XPath constraint.
    * Give both entities the same kind of synchronization mode.

### Error Code: CE6043

* **CE6043 error message** – *The {Entity} can't be synchronized for the offline apps, because it is not persistable.*
* **Cause** – If the synchronization configuration of the navigation profile contains a non-persistable entity. This can happen when you change the **Persistable** property of an entity after configuring its synchronization mode.
* **Fix** – Do one of the following:
    * Reset the synchronization mode of the entity in **Configure synchronization**.
    * Make the entity persistable.

### Error Code: CE6798

* **CE6798 error message** – *The entity '{EntityName}' set to online synchronization mode cannot be used in the non-pluggable widget '{WidgetName}'.*
* **Cause** – If a data widget that is not a pluggable widget, for example a data grid or a template grid, uses an entity with the **Online** synchronization mode as its data source.
* **Fix** – Do one of the following:
    * Replace the widget with a pluggable data widget.
    * Select a synchronization mode other than **Online** for the entity.

## Synchronization Activity Consistency Errors {#sync-activities}

These errors occur in the [Synchronize](/refguide10/synchronize/), [Synchronize to device](/refguide10/synchronize-to-device/), and [Clear from device](/refguide10/clear-from-device/) activities.

### Error Code: CE0040

* **CE0040 error message** – *The 'Object' or the 'List' property is required.*
* **Cause** – If no object or list is selected in a **Synchronize to device** activity.
* **Fix** – Select the object or list that you want to synchronize to the device.

### Error Code: CE2004

* **CE2004 error message** – *No variables to synchronize have been selected.*
* **Cause** – If a **Synchronize** activity is set to work on selected objects, but no object or list is selected.
* **Fix** – Select at least one object or list, or change the type of the activity.

### Error Code: CE2005

* **CE2005 error message** – *Cannot synchronize non-persistable entities. Variable '{VariableName}' is a non-persistable object or list.*
* **Cause** – If a variable that is selected in a **Synchronize** activity contains an object or a list of a non-persistable entity. Only persistable objects are stored in the local database.
* **Fix** – Deselect the variable.

### Error Code: CE2006

* **CE2006 error message** – *Cannot synchronize '{EntityName}'. Variable '{VariableName}' is an object or list of entity with online synchronization mode.*
* **Cause** – If a variable that is selected in a **Synchronize** activity contains an object or a list of an entity with the **Online** synchronization mode. Objects of such an entity are not stored on the device, so there is nothing to synchronize.
* **Fix** – Deselect the variable.

### Error Code: CE2009

* **CE2009 error message** – *The 'Entity' property is required for this action.*
* **Cause** – If no entity is selected in a **Clear from device** activity.
* **Fix** – Select the entity of which you want to clear the objects.

### Error Code: CE2010

* **CE2010 error message** – *Entity '{EntityName}' must be a persistable entity.*
* **Cause** – If the entity that is selected in a **Clear from device** activity is non-persistable.
* **Fix** – Select a persistable entity.

### Error Code: CE6788

* **CE6788 error message** – *Cannot synchronize non-persistable entities to a device. Variable '{VariableName}' is a non-persistable object or list.*
* **Cause** – If the variable that is selected in a **Synchronize to device** activity contains an object or a list of a non-persistable entity.
* **Fix** – Select an object or a list of a persistable entity.

### Error Code: CE6789

* **CE6789 error message** – *Variable should be an object or a list.*
* **Cause** – If a variable that is selected in a **Synchronize** or **Synchronize to device** activity is not an object or a list. This can happen when the type of the variable changes after you selected it.
* **Fix** – Select a variable that contains an object or a list.

### Error Code: CE6799

* **CE6799 error message** – *Cannot synchronize online entities to a device. Variable '{VariableName}' is an object or list of entity with online synchronization mode.*
* **Cause** – If the variable that is selected in a **Synchronize to device** activity contains an object or a list of an entity with the **Online** synchronization mode. Objects of such an entity are not stored on the device.
* **Fix** – Select an object or a list of an entity that does not have the **Online** synchronization mode.

### Error Code: CE6801

* **CE6801 error message** – *Cannot synchronize external file entities to a device. Variable '{VariableName}' is an external file object or list.*
* **Cause** – If the variable that is selected in a **Synchronize to device** activity contains an object or a list of an external file entity.
* **Fix** – Select an object or a list of an entity that is not an external file entity.

## Read More

* [Consistency Errors](/refguide10/consistency-errors/)
* [Offline-First Data](/refguide10/mobile/building-efficient-mobile-apps/offlinefirst-data/)
* [Offline Best Practices](/refguide10/mobile/building-efficient-mobile-apps/offlinefirst-data/best-practices/)
* [Offline Synchronization](/refguide10/mobile/building-efficient-mobile-apps/offlinefirst-data/synchronization/)
* [Online Synchronization Mode](/refguide10/mobile/building-efficient-mobile-apps/offlinefirst-data/online-sync-mode/)
