---
title: "Rich Text"
url: /appstore/widgets/rich-text/
description: "Describes the configuration and usage of the Rich Text widget, which is available in the Mendix Marketplace."
#If moving or renaming this doc file, implement a temporary redirect and let the respective team know they should update the URL in the product. See Mapping to Products for more details.
---

## Introduction

{{% alert color="info" %}}
This documentation applies to Rich Text widget versions 4.0 and above. Starting with version 5.0.0, the widget uses the Tiptap editor library instead of Quill. The content is still stored as HTML in the attribute.

For documentation on Rich Text widget versions 3 with TinyMCE, see [Rich Text v3](/appstore/widgets/rich-text-v3/).
For documentation on Rich Text widget versions 2 with CKEditor4, see [Rich Text v2](/appstore/widgets/rich-text-v2/).

{{% /alert %}}

The [Rich Text](https://marketplace.mendix.com/link/component/74889/) widget provides the user with an WYSIWYG editor, where the user can enter and edit rich-text content. The widget automatically converts the rich-text content into a string in HTML format, which can be stored in an attribute of an entity.

{{< figure src="/attachments/appstore/platform-supported-content/widgets/rich-text/rich-text-v4.png" alt="Example" >}}

### Features

* Allows the user to enter and format text in a WYSIWYG editor
* Configures which buttons are available on the toolbar of the editor
* Automatically outputs the formatted text in a string in HTML format
* Sanitizes the user's input automatically
* Supports spelling and grammar checker in the editor
* Supports code highlight, which enables the user to insert code fragments and have a live preview with highlighted syntax
* Lets the user resize images, videos, and other embedded content by dragging a corner, which keeps the aspect ratio
* Shows the editor's toolbar, dialogs, and help texts in the page language, with bundled translations for English, Dutch, German, French, and Spanish (other languages fall back to English); available in Rich Text version 5 and above
* Lets the user set the number that a numbered list starts at with the **Start at** field in the numbered list options; available in Rich Text version 5.2.0 and above

{{% alert color="info" %}}
Unlike Rich Text v3, this version no longer hosts the editor inside a sandboxed `iframe`. Thus, page styling will directly affect the rich text's styling.
{{% /alert %}}

## Configuration

To configure this widget, follow these steps:

1. Place the rich text widget in a data view, list view, or a template grid with a data source that has a string attribute to store the rich-text content.
1. Double-click the rich text widget to open the **Edit Rich Text** dialog box.
1. Configure the widget using the properties described in the sections below.

### General Tab

* **Data source**
    * **Value attribute** (required) – Sets a String attribute to store the rich-text content.
* **General** 
    * **Show label** 
        * **Yes** – If selected, you can define the label caption.
            * **Label caption** – Defines the label caption of the widget that is displayed on the page.
        * **No** (default) – If selected, there is no label for this widget on the page.
    * **Enable status bar** – Displays a status bar at the bottom of the editor with document metrics (default: **No**). Configure the metric with **Status bar content** on the **Advanced** tab.
* **Toolbar**
    * **Toolbar** – Displays a toolbar preset; this property is not available when **Location** is set to **Hide**.
        * **Basic** (default) – if selected, the following menu will be shown: 
            * bold italic underline strikethrough | bullist numlist checklist | outdent indent ltr/rtl | link image video | removeformat
        * **Standard** – If selected, the following menu will be shown: 
            * undo redo | bold italic underline strikethrough | bullist numlist checklist | outdent indent ltr/rtl | alignleft aligncenter alignright alignjustify | fontfamily fontsize forecolor backcolor | link image video | blockquote code codeblock (view/edit)code | removeformat | table | fullscreen
        * **Full** – If selected, the following menu will be shown: 
            * undo redo | bold italic underline strikethrough | superscript subscript | bullist numlist checklist | outdent indent ltr/rtl | alignleft aligncenter alignright alignjustify | fontfamily fontsize forecolor backcolor | link image video | heading | blockquote code codeblock (view/edit)code | removeformat | table | fullscreen | keyboard shortcuts help
        * **Custom** – Allows you to make your own menubar selection on the **Custom toolbar** tab.

        {{% alert color="info" %}}The toolbar lists above apply to Rich Text version 5 and above. The numbered list button offers the **1, 2, 3**, **a, b, c**, and **i, ii, iii** list styles.{{% /alert %}}

    * **Location** 
        * **Sticky** – If selected, toolbar will be placed on the top of the editor and sticky position will apply upon scrolled.
        * **Top** (default) – If selected, toolbar will be placed on the top of the editor.
        * **Bottom** – If selected, toolbar will be placed on the bottom of the editor.
        * **Hide** – If selected, toolbar will be hidden or not shown.

* **Editable** – Determines when the user can edit content in the editor and when it is read-only.
    * **Read-only style** - Determines the style of the rich text widget when set to read-only. 
        * **Rich text** (default) – Shows disabled rich text with a similar look and feel as when it is enabled.
        * **Bordered** – Shows content only with a surrounding border.
        * **Read panel** – Shows only an HTML rendering of rich text content. 

    For more information, see the [Editability Section](/refguide/common-widget-properties/#editability) in *Properties Common in the Page Editor*.

* **Visible** – determines if the widget is visible on the page.
    For more information, see the [Visibility Section](/refguide/common-widget-properties/#visibility-properties) in *Properties Common in the Page Editor*.
    
### Custom Toolbar Tab

* **Custom** – Allows you to make your toolbar with customized options. The properties on this tab are available when **Toolbar** is set to **Custom**.
    * **Toolbar group** 
        * **Basic** (default) – If selected, you can select which of the following toolbar groups are available in the toolbar:
            * **Edit History** - Items: undo, redo.
            * **Font style** - Items: bold, italic, underline, strikethrough.
            * **Font script** - Items: superscript, subscript.
            * **List** - Items: bullist numlist checklist.
            * **Indentation** - Items: outdent, indent, ltr rtl.
            * **Embedded media** - Items: link, image, video.
            * **Alignment** - Items: alignleft aligncenter alignjustify alignright.
            * **Syntax** - Items: blockquote, code, codeblock, (view/edit)code.
            * **Font colors** - Items: fontfamily, fontsize, forecolor, backcolor.
            * **Content type** - Items: header.
            * **View** - Items: fullscreen.
            * **Removal** - Items: clear.
            * **Table** - Items: table.
            * **Keyboard shortcuts** - Items: a help button that opens a dialog listing the keyboard shortcuts (available in rich text version 5 and above). The button is only shown when all the other toolbar groups are enabled.
        * **Advanced** – If selected, you can configure buttons for different toolbar groups:

            {{% alert color="info" %}}All the toolbar groups that you configure will be available in the toolbar. With vertical bars or separator options ("|"), you can separate different toolbar groups. Each button is shown only once, even if it is added more than once. In Rich Text version 5 and above, the **Lower Alpha List** and **Formula** buttons are not shown; use the list style options of the **Ordered List** button instead of **Lower Alpha List**.{{% /alert %}}

            * **New** – opens the **Edit Advanced Groups Item** dialog box where you can add a new button to a toolbar group
                * **Button** – specifies the button to be included in the toolbar
            * **Delete** – deletes the selected button
            * **Edit** – opens the **Edit Advanced Groups Item** dialog box where you can make changes to the selected button 

### Dimensions Tab

* **Width unit** – The width of the widget.
    * **Percentage** (default) – Specifies the width in relation to the rest of the elements on the page.
    * **Pixels** – Specifies the width in pixels.
* **Width** – Used as an appropriate CSS value (default: 100).
* **Height unit** – The height of the widget.
    * **Auto** – The height adjusts to the content, within the limits of the **Minimum height** and **Maximum height** properties.
    * **Pixels** (default) – Specifies the height in pixels.
    * **Percentage** – Specifies the height as a percentage of the parent's height.
    * **Viewport** – Specifies the height as a percentage of the viewport's height.
* **Height** – Used as an appropriate CSS value (default: 250); not available when **Height unit** is set to **Auto**.

The following properties are available when **Height unit** is set to **Auto**:

* **Minimum Height unit** – The unit of the **Minimum height** property: **None**, **Pixels** (default), **Percentage**, or **Viewport**.
* **Minimum height** – The minimum height of the widget (default: 250); not available when **Minimum Height unit** is set to **None**.
* **Maximum Height unit** – The unit of the **Maximum height** property: **None** (default), **Pixels**, **Percentage**, or **Viewport**.
* **Maximum height** – The maximum height of the widget (default: 250); not available when **Maximum Height unit** is set to **None**.
* **Vertical Overflow** – Determines what happens when the content is higher than the maximum height: **Auto** (default), **Scroll**, or **Hidden**; not available when **Maximum Height unit** is set to **None**.

### Events Tab

* **On change** – Specifies an action to execute when the user changes the value of the editor.
    * **On change type** - Specifies which type of event that will trigger the on change action. This property is available when an **On change** action is set.
        * **When user leaves input field** (default) - If selected, an on change action will be triggered when user moves focus out of the editor.
        * **While user is entering data** - If selected, an on change action will be triggered each time a data change occurs.
* **On enter** – Specifies an action to execute when the user focuses on the editor.
* **On leave** – Specifies an action to execute when the user move focus out of the editor.
* **On load** – Specifies an action to execute after the editor is fully loaded in the DOM.

### Advanced Tab

* **Enable spell checking** – Configures to use the browser’s native spell checker (default: **No**).
* **Enable link URL validation** – If enabled, only valid URLs are accepted in links (default: **Yes**). Disable it to allow non-standard URLs in links. Available in Rich Text version 4.12.0 and above.
* **Custom fonts** – Configures extra fonts selection for the font family.
* **Selectable images** – Configures image entity source to allow rich text to use images from entity instead of base64 string.
* **Content** – Holds the widget that the user selects or uploads images with, such as a file uploader widget. This property is available when **Selectable images** is set. For details, see the *Image From Entity* section below.
* **Enable default upload** – If enabled, the user can upload images from the device, using the upload tab of the image dialog, dragging and dropping image files onto the editor, or pasting images from the clipboard; uploaded images are embedded in the content as base64 strings (default: **Yes**). This property is available when **Selectable images** is set.
* **Status bar content** - Configures counter display on the status bar; available when **Enable status bar** is set to **Yes**:
    * **Word count** (default) – Displays the number of words in the status bar.
    * **Character count (text only)** – Displays the number of characters displayed in the editor.
    * **Character count (including HTML)** – Displays the number of characters saved into the attribute value. This includes the HTML tag inserted for the formatting of rich text.
* **Style data format** - Available from rich text version 5 and above. This allows user to use classnames for the styling of rich text's content.
    * **Inline** - Uses inline styles on styling the HTML content. This is the current and default option. Inline styling is more reliable in styling the content. But using inline styles meant that the data cannot be parsed in [strict-CSP environment](/howto/security/csp/).
    * **Class** - Uses class name to style the HTML content. Use this setting if rich text is deployed in a strict CSP environment.
* **Dialog style** – Determines how the insert image, insert video, and insert link dialogs are presented; available in Rich Text version 5.1.0 and above.
    * **Inline** (default) – Anchors the dialog to the toolbar button it was opened from.
    * **Focused** – Shows the dialog centered on the screen over a dimmed page, and keeps the keyboard focus inside the dialog until it is closed.

### Common Tab

For more information, see [Common Section](/refguide/common-widget-properties/#common-properties) in *Properties Common in the Page Editor*.

## Advanced Configuration

### Custom Fonts

This advance configuration allows you to add extra font list to the font family selection in Rich Text widget.

#### Prerequisites

Before use, please ensure you meet the following prerequisites:

* Prior to adding a new font, the font files and font family have to already be included in your project. To add font files into the project, you can put the font files inside your styles/web directory.
* Define font family in styling. You will need to define the new font by adding the font face custom styling.

    ```css
	@font-face {
	  font-family: 'Your-font-family-name';
	  src: url('YourFontFile.ttf') format('truetype');
	  font-weight: 100;
	  font-style: normal;
	}
    ```

#### Adding a Custom Font 

{{% alert color="info" %}}
This feature is available from Rich Text version 4.7.0 and above.
{{% /alert %}}

To add a new custom font, simply click the **Advanced** tab and click new on custom font:

* **Font name** – this is the font name that will be use to display the font on font-family selection in Rich Text toolbar.
* **Font style** – this is the font-family declaration that you have set previously in font-face styling.

#### Display Custom Font with Correct Styling in the Toolbar

**Font name variable** is an optional configuration that user can employ to display custom fonts, in their own styling, on the font-family toolbar selection.

The new font name will be display in the toolbar with data-value attribute as `data-value="your-font-name"`. The name will be derived from **Font name** configuration by set it to lower case, and replace all spaces (" ") with dashes ("-"). You can use this custom styling to display it correctly in the toolbar:

```css
.widget-rich-text .toolbar-dropdown-item[data-value=your-font-name] {
    font-family: 'Your-font-family-name';
}
```

{{% alert color="info" %}}
The selector above applies to Rich Text version 5 and above. In Rich Text version 4, use `.widget-rich-text .ql-toolbar [data-value=your-font-name]:before` instead.
{{% /alert %}}

### Image From Entity

{{% alert color="info" %}}
This feature is available from Rich Text version 4.8.0 and above.
{{% /alert %}}

The default image upload and selection method of Rich Text is to use base64 string as the image source. This has found to be troublesome if the image size is too large that causes the string value attribute to be big. By using image source from entity, Rich Text will use the image URL instead of base64.

#### Using File Uploader Widget

The default and recommended way of uploading and selecting images from entity in Rich Text widget is to use [File Uploader](/appstore/modules/file-uploader/) module.

##### Prerequisites

Entity that being used for Rich Text data source value attribute have to use FileUploadContext entity generalization.

{{< figure src="/attachments/appstore/platform-supported-content/widgets/rich-text/entity-with-file-upload-context.png" alt="Rich text entity with FileUploadContext generalization" >}}

##### Configuration

Use following configuration information to set up the file uploader widget:

1. Set selectable images:
    1. Rich text needs to know the source of image entity to be display. Click the **Advanced** tab > **Selectable images**, then choose association to **UploadedImage_FileUploadContext/UploadedImage** entity.
    1. By selecting this, Rich Text will display a dropzone for image upload widget.

1. Configure the image upload widget:
    1. Drag and drop file uploader widget to the available image upload dropzone underneath Rich Text widget.
    1. Open the file uploader widget configuration and select **Images** as the **Upload mode**.
    1. On the **Advanced** tab of file uploader widget, set **Enable custom buttons** to **Yes** and add a custom buttons.
    1. Set **Default file action** to **Yes** on the custom button and call the [nanoflow to select images](#configuring-image-selection-nanoflow) as the action.

#### Using Another Widget as Image Selector

User can also configure to use another widget as the image selector for Rich Text. This widget have to has access to the System.Image object.

##### Prerequisites

To use another widget as an image selector for Rich Text, ensure you meet the following prerequisites:

* Entity that being used for Rich Text data source value attribute have to use has association to System.Image entity:

    {{< figure src="/attachments/appstore/platform-supported-content/widgets/rich-text/entity-with-system-image.png" alt="Rich text entity with FileUploadContext generalization" >}}

* The custom widget needs to have access to the System.Image object and able to call nanoflow action when image being selected.
* It is not mandatory that the custom widget have upload image functionality (for example, it is also possible to use [Gallery](/appstore/modules/gallery/) and [Image](/appstore/widgets/image/) widgets with onClick), because the Rich Text widget only needs the selection action call.

##### Configuration

Configuration instructions for using another widget as an image selector are as follows:

1. Selectable images:
    1. Rich text needs to know the source of image entity to be display. So, after clicking **Advanced** > **Selectable images**, choose the association to the **System.Image** entity.
    1. By selecting this, Rich Text will display a dropzone for image upload widget.

1. Configuring the image upload widget:
    1. Drag and drop the custom widget to the available image upload dropzone underneath Rich Text widget.
    1. Use the same **System.Image** association as the datasource.
    1. Set the action to call the [nanoflow to select images](#configuring-image-selection-nanoflow) as necessary.

#### Configuring Image Selection Nanoflow

The nanoflow is needed to trigger image object selection and returning the flow back to Rich Text widget:

{{< figure src="/attachments/appstore/platform-supported-content/widgets/rich-text/image-selection-nanoflow.png" alt="Image selection nanoflow" >}}

To configure the nanoflow, do the following:

1. Set the nanoflow parameter:
    1. The nanoflow needs to have access to the **System.Image** entity. Set this as the parameter.
    1. In case of using File Uploader, this should be automatically set up when creating the nanoflow from custom action button.

1. Get the object GUID:
    1. The first step of the nanoflow is to get the GUID from the image object. 
    1. Set call to JavaScript action GetGuid provided by [Nanoflow Commons](/appstore/modules/nanoflow-commons/) module.

1. Trigger image selection JavaScript (required to pass the GUID of the image object back to Rich Text):
    1. Create a new JavaScript action and add a string parameter.
    1. In this example, we will name the parameter *fileGuid* and *selectImage* as the Javascript action:

        {{< figure src="/attachments/appstore/platform-supported-content/widgets/rich-text/js-action-setup.png" alt="Javascript action configuration" >}}

Use the following code in the JavaScript action:

```Javascript
export async function selectImage(fileGuid) {
	// BEGIN USER CODE
	const img = {
		id: fileGuid,
		url: mx.data.getDocumentUrl(fileGuid, Date.now(), false)
	}
	 const customEvent = new CustomEvent("imageSelected", { bubbles: true, detail: img });
	 window.getSelection().anchorNode.dispatchEvent(customEvent);	
	// END USER CODE
}
```

This code will trigger a new event called **imageSelected** and bubble up the event back to Rich Text widget to continue the flow. The user then can use the **image id** instead of **base64 string** as the image source.

## Keyboard Shortcuts

<table>
    <tr>
        <th>Formatting</th>
        <th>Paragraph</th>
        <th>History</th>
        <th>Accessibility</th>
    </tr>
    <tr>
        <td>
            <table>
                <tr><th>Action</th><th>Shortcut</th></tr>
                <tr><td>Bold</td><td>Ctrl+B</td></tr>
                <tr><td>Italic</td><td>Ctrl+I</td></tr>
                <tr><td>Underline</td><td>Ctrl+U</td></tr>
                <tr><td>Strikethrough</td><td>Ctrl+Shift+S</td></tr>
                <tr><td>Inline code</td><td>Ctrl+E</td></tr>
                <tr><td>Superscript</td><td>Ctrl+.</td></tr>
                <tr><td>Subscript</td><td>Ctrl+,</td></tr>
            </table>
        </td>
        <td>
            <table>
                <tr><th>Action</th><th>Shortcut</th></tr>
                <tr><td>Blockquote</td><td>Ctrl+Shift+B</td></tr>
                <tr><td>Bullet list</td><td>Ctrl+Shift+8</td></tr>
                <tr><td>Ordered list</td><td>Ctrl+Shift+7</td></tr>
                <tr><td>Increase indent</td><td>Ctrl+]</td></tr>
                <tr><td>Decrease indent</td><td>Ctrl+[</td></tr>
            </table>
        </td>
        <td>
            <table>
                <tr><th>Action</th><th>Shortcut</th></tr>
                <tr><td>Undo</td><td>Ctrl+Z</td></tr>
                <tr><td>Redo</td><td>Ctrl+Y</td></tr>
            </table>
        </td>
        <td>
            <table>
                <tr><th>Action</th><th>Shortcut</th></tr>
                <tr><td>Focus toolbar</td><td>Alt+F10</td></tr>
                <tr><td>Focus status bar</td><td>Alt+F11</td></tr>
                <tr><td>Return to editor / exit fullscreen</td><td>Escape</td></tr>
            </table>
        </td>
    </tr>
</table>

When the cursor is in the editor, press <kbd>Tab</kbd> to increase the indentation, or <kbd>Shift</kbd> + <kbd>Tab</kbd> to decrease it. In a table, these keys move the cursor to the next or previous cell. The focus stays in the editor. To move the focus to the toolbar, press <kbd>Alt</kbd> + <kbd>F10</kbd>.

## Limitations

Rich Text version 4 still has limitations that we will continue improving in the future. Current notable limitations are as follows:

* Tables only support basic formatting. The following formatting options are not yet supported:
    * Nested tables
    * Table header
    * Table caption

In Rich Text version 5 and above, new tables have a table header row.

Rich Text version 5 offers "class" styling to allow Rich Text to works in a strict CSP environment. This  has limitations that we will continue to improve in the future. Current notable limitations are as follows:

* Resizing image, video, and tables does not work properly
* Switching format from inline to class causes partial data loss on styling
