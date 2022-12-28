1. [Intro](#1-intro)
2. [Active pages](#2-active-pages)
3. [Background events](#3-background-events)
4. [UI controls](#4-ui-controls)
5. [Info display](#5-info-display)
6. [Main section](#6-main-section)
7. [Constructs section](#7-constructs-section)
8. [Embedded section](#8-embedded-section)
9. [Controls section](#9-controls-section)
10. [Codes section](#10-codes-section)
11. [Ruby editor](#11-ruby-editor)
11. [Load sessions](#12-load-sessions)
13. [Selection rules](#12-selection-rules)
14. [Settings](#13-settings)
15. [Hotkeys](#14-hotkeys)

## 1 Intro

The userscript TranslatorAssist is primarily a user interface (UI) which gives translators the ability to more quickly format HTML text and manipulate notes. It also performs several background events on the page as well.

## 2 Active pages

The UI itself will only activate on POSTS/SHOW pages. There is also a setting menu on the user settings page.

| Page          | URL path format |
|:-------------:|:----------------|
| POSTS/SHOW    | `/posts/1234`   |
| User settings | `/settings`     |

## 3 Background events

1. Last noted check

    When opening a post for the first time on a tab, if there been new notes within the last X minutes (default: 15), TranslatorAssist will show a notice detailing how long ago the last note was created.

2. New noter check

    While translate mode is active (blue border around the page), TranslatorAssist will check to see if there has been any new noter other than yourself on the post every X minutes (default: 5). This is to help prevent two or more translators clashing with each other.

    **Note:** This check will only take place if the page is visible.

## 4 UI controls

The UI will appear when translate mode is activated on a POSTS/SHOW page. This can be done either by clicking "Add note" underneath the **Options** section in the side menu, or by using the hotkey "n".

When the UI is shown, it can be dragged around by clicking down on the dragzone of the UI, indicated when the mouse pointer becomes a cross with arrows ([[/images/TranslatorAssist/drag_cursor.1.png|alt=Drag cursor]]). Releasing the click button will leave the UI in its new location.

The UI can be resized by clicking either the `-` or `+` buttons near the top. The default size is 14, with the minimum being 9 and the maximum being 18.

The UI can be closed with the **Close** button in the top right of the UI.

[[/images/TranslatorAssist/close_button.1.png|alt=Close button]]

When the UI is closed in this fashion, it will minimize to the **Options** section in the side menu as a green "Translator assist" link.

[[/images/TranslatorAssist/post_option.1.png|alt=Post option]]

These two modes can be toggled by using the hotkey "alt+t".

The other way the UI can be closed is when translate mode is deactivated, which can be done the same way as activating it.

The position/size of the UI can be reset with the **Reset** button at the top, next to the **Close** button mentioned above. It can also be reset by using the hotkey `alt+r` .

The position/size of the UI will be saved whenever the page is refreshed with F5 or the tab is closed.

## 5 Info display

The info display contains a few items of interest:

[[/images/TranslatorAssist/info_display.1.png|alt=Info display]]

- **Last noted:** When a post was last noted by someone other than yourself.
- **Updated by:** The username of the person that created/updated the notes.
- **Total notes:** The total number of starting notes on a page.
- **Embedded:** Whether embedded notes are active or not on the page.

## 6 Main section

The main section is where HTML tags and styles are inserted or updated in a note's edit box.

[[/images/TranslatorAssist/main_section.2.png|alt=Main section]]

### 6.1 Blocks

Each button in the blocks section will either insert a new HTML tag or update the tagname of an existing tag.

#### 6.1.1 Insertions

Insertions will normally start out blank. If the tag is a `<div>` or `<span>` block, and the **Initialize** checkbox is selected, then the styles set in the **Styles** section will be applied to the block upon initialization.

#### 6.1.2 Updates

Updates the tag name of both the open and close tags.

### 6.2 Styles

The different style inputs can either be cleared, copied to, used to update an existing HTML block, or used to initialize a new HTML block.

#### 6.2.1 Load

Opens the [sessions dialog](#12-load-sessions), allowing a user to load, save, or delete a session.

#### 6.2.2 Clear

Clicking the **Clear** button at the bottom of the UI will clear all of the style inputs.

#### 6.2.3 Copy

Clicking the **Copy** button at the bottom of the UI will copy all styles from a selected HTML tag to the text inputs on the UI.

For styles which don't exist in the copied tag, the inputs will be cleared out.

#### 6.2.4 Apply

Clicking the **Apply** button at the bottom of the UI will copy all styles from the text inputs on the UI to the selected HTML tag, if the tag is a `<div>` or `<span>` block.

Styles are merged with the styles in the in the tag depending on whether the **Overwrite** checkbox is selected or not. Styles which are set in the text inputs will overwrite the same styles on the HTML tag. When in overwrite mode, styles which are not set in the text inputs will be cleared out on the HTML tag, though only for styles which have an actual text input.

### 6.3 Actions

Each button in the actions section provides additional functionality for working with individual HTML blocks.

### 6.3.1 Delete

Clicking **Delete** will remove the selected HTML tag.

### 6.3.2 Undo

Clicking **Undo** will undo the last action performed. Any typing in the edit box will clear all actions.

### 6.3.2 Redo

Clicking **Redo** will undo the last action performed. Any typing in the edit box will clear all actions.

### 6.4 Process

Each button in the process section will process the entirety of HTML text in a note's edit menu, and either manipulate it, or present information on it.

### 6.4.1 Fix

Clicking **Fix** will apply HTML close tags to those that are missing, plus remove stray HTML close tags.

### 6.4.2 Sanitize

Clicking **Sanitize** will run the HTML through the note filter on Danbooru, removing any tag, style, or attribute which is not allowed, plus fix any HTML errors like missing or extra tags.

### 6.4.1 Fix

Clicking **Validate** will run HTML/CSS validation on the text and present all warnings to the user, however the text will remain unmodified.

## 7 Constructs section

This section contains HTML and styles which require an advanced interface.

[[/images/TranslatorAssist/constructs_section.1.png|alt=Constructs section]]

### 7.1 Text shadow

Text shadows mirror the text they are copying, which can be further specified by position, bluriness, and color. Multiple shadows can be specified as a comma-separated list. Each shadow in the list appears beneath all of the previous shadows, with the first appearing beneath the text itself.

The different text shadow inputs can either be cleared, copied to, or used to update an existing block.

#### 7.1.1 Text inputs

- **Size:** Value of the X/Y coordinates.
- **Blur:** Bluriness spread of the shadow.
- **Color:** Color of the shadow.

#### 7.1.2 Grid

Each checkbox cooresponds to a coordinate, with the center corresponding to the position of the text itself.

There are also four controls to facilitate selecting the inputs.

- *All* - Selects all
- *Sides* - Selects the sides
- *Corners* - Selects the corners
- *None* - Selects none

#### 7.1.3 Checkboxes

- **Append:** Selecting this will append the text shadows instead of replacing the existing ones.

#### 7.1.3 Clear

Clicking the **Clear** button at the bottom of the UI will clear all of the text shadow inputs.

#### 7.1.4 Copy

Clicking the **Copy** button at the bottom of the UI will copy the text shadows from a selected HTML tag to the text shadow inputs on the UI. If there is more than one text shadow style, meaning a different size, bluriness, and color, then it will only copy the text shadows for the first style, up to the point which it changes to a different style.

#### 7.1.5 Apply

Clicking the **Apply** button at the bottom of the UI will copy all styles from the text shadow inputs on the UI to the selected HTML tag. Any text shadows which are currently on the HTML tag will be overwritten.

#### 7.2 Ruby

Ruby tags allow the user to specify text which will appear over other text, similar to how Furigana works in Japanese. There is a small example in this section which demonstrates this. The ruby tag requires its own UI, which can be accessed by clicking the **Open Ruby Editor** button.

## 8 Embedded section

This section contains controls and styles for embedded notes, which are notes that are opaque with the text written on the note box itself, instead of appearing as popup text.

[[/images/TranslatorAssist/embedded_section.1.png|alt=Embedded section]]

### 8.1 Toggle

There is a toggle at the top which will change the embedded mode for notes on a page without requiring the refresh of the page itself. It will also change the embedded status in the **Info display**. The rest of the section will be shown depending upon whether embedded mode is enabled or not.

### 8.2 Embedded block

Embedded notes are controlled by the presence of an HTML block with the class `note-box-attributes` . Certain styles present on that block will get applied to the note box as a whole.

#### 8.2.1 Add

Adds an embedded block. If the **Initialize** checkbox is set, the block will get added with the styles set in the **Embedded styles** subsection. Otherwise, it will be added with an empty `style=""` attribute.

#### 8.2.2 Remove

Removes an embedded block.

#### 8.2.2 Set level

The Z-axis of each embedded note box can be controlled by adding a "level-N" class to the HTML block, with valid numbers ranging from 1 to 5. Clicking the **Set level** button will add/set this class if the **Level** dropdown is set, otherwise it will remove any existing `level-N` class.

### 8.3 Embedded styles

The different style inputs can either be cleared, copied to, used to update an existing HTML block, or used to initialize a new HTML block.

#### 8.3.1 Clear

Clicking the **Clear** button at the bottom of the UI will clear all of the style inputs.

#### 8.3.2 Copy

Clicking the **Copy** button at the bottom of the UI will copy all styles from the embedded tag if it exists to the text inputs on the UI. For styles which don't exist in the copied tag, the inputs will be cleared out.

#### 8.3.3 Apply

Clicking the **Apply** button at the bottom of the UI will copy all styles from the text inputs on the UI to the embedded tag. Styles are merged with the styles in the in the tag depending on whether the **Overwrite** checkbox is selected or not. Styles which are set in the text inputs will overwrite the same styles on the HTML tag. When in overwrite mode, styles which are not set in the text inputs will be cleared out on the HTML tag, though only for styles which have an actual text input.

## 9 Controls section

This section contains controls to change the position/size of a note or perform an action on it.

[[/images/TranslatorAssist/controls_section.1.png|alt=Controls section]]

### 9.1 Placement

The position/size of a selected note can be changed by clicking the appropriate arrow button. Notes can be selected (indicated by a blue border) by clicking on them, or by using **Next** or **Previous** in the **Actions** subsection. Holding the button will continue moving/resizing the note box until the click is released.

When moving/resizing a note, the updated position/size will be detailed in a column on the right side of the buttons. To get this info without moving/resizing a note, click the **Get** button in the middle instead.

### 9.2 Actions

Each button will perform a specific action on a select note, or select a certain note.

- **Save:** Saves a note.
- **Edit:** Opens the edit dialog.
- **Delete:** Deletes a note.
    - New notes will simply be removed from the window.
- **Reset:** Restores the note back to the position/size and with the same HTML as on the server.
- **Show:** Shows both the note box and note popup, even if they are hidden.
- **Hide:** Hides both the note box and note popup, even if they are shown.
- **Next:** Selects the next note, going by creation order.
    - When no notes are selected, it will select the first note created.
- **Previous:** Selects the previous note, going by creation order.
    - When no notes are selected, it will select the last note created.
- **Unselect:** Unselects the selected note.
- **Copy:** Copies the currently selected note.
    - The selection changes to the new note.
    - **Note:** The new note is not saved to the database yet.
        - Either open the edit menu and click save.
        - Or use the save function on the **Controls** section of TranslatorAssist.

## 10 Codes section

The codes section places the character as indicated on the button at cursor if no text is selected, and replacing any text which is selected.

[[/images/TranslatorAssist/codes_section.1.png|alt=Codes section]]

### 10.1 HTML characters

These characters can conflict with HTML structures, so they have ampersand codes which are used when the button is clicked.

### 10.2 Special characters

The shown character will be placed as is when the button is clicked.

### 10.3. Dash characters

Different types of dashes, given text labels to more easily set them apart. The actual character will be placed though when the button is clicked.

### 10.4. Space characters

Different types of spaces, given text labels to more easily set them apart. The ampersand codes will be placed when the button is clicked, since it can be difficult to tell them apart otherwise.

## 11 Ruby editor

The ruby editor is a separate UI from the main UI due to the complexity of the ruby tag.

[[/images/TranslatorAssist/ruby_editor.1.png|alt=Ruby editor]]

It can either be pinned to the page (default) or pinned to the window, which can be toggled by clicking the pin icon next to the X button in the top right of the editor.

### 11.1 Styles

The **Overall** tab will apply those styles to the entire tag, and the **Top/Bottom** tabs will apply those styles to the respective top or bottom text.

### 11.2 Text

The **Top** and **Bottom** textareas specify how many segments will form the entirety of the ruby block. This can be used to better space out the top text, since it will be centered over its corresponding bottom text.

### 11.3 Controls

All of the inputs and text areas can either be cleared, copied to, insert a new ruby block, or update an existing ruby block.

#### 11.3.1 Clear

Clicking the **Clear** button at the bottom of the ruby editor will clear all of the sytle inputs and textareas.

#### 11.3.2 Copy

Clicking the **Copy** button at the bottom of the ruby editor will copy all styles and text from a selected ruby tag to the inputs on the editor. For styles or text which don't exist in the copied tag, the inputs will be cleared out.

#### 11.3.3 Apply

Clicking the **Apply** button at the bottom of the editor will either create a new ruby block or update an existing ruby block, depending upon whether a ruby tag is selected in the note editor.

##### 11.3.3.1 New

The styles and text are used for a new ruby block at the cursor position in the note editor.

##### 11.3.3.2 Replace

The styles and text are used to replace the existing ruby block.

#### 11.3.4 Close

Closes the ruby editor.

## 12 Load sessions

This dialog is used to save a set of inputs, which can then be reloaded at a later time.

[[/images/TranslatorAssist/load_sessions.1.png|alt=Load sessions]]

It will save the current set of inputs for the panel which is currently visible, as denoted in parentheses at the top of the dialog.

### 12.1 Save

Clicking the **Save** button at the bottom of the dialog will save the current set of inputs.

If one session is selected, it will replace the existing set of inputs with the new ones.

If no sessions are selected, it will create a new one and append it to the end.

### 12.2 Rename

Clicking the **Save** button at the bottom of the dialog will rename the currently selected session. Only one session should be selected.

### 12.3 Delete

Clicking the **Delete** button at the bottom of the dialog will delete the currently selected sessions. There are links at the top of the list, *All*, *None*, *Invert*, to help with the selection process.

### 12.4 Load

Clicking any of the session names will load the saved set of inputs for that session into the currently visible panel.

## 13 Selection rules

These rules are used to determine whether a particular operation will be allowed or not, what area will be affected, and what will be selected after the action completes.

### 13.1 Definitions

- *Inside a tag* - From the start of an HTML tag (to the left of the "<") to just before the end (to the left of the ">").
- *Outside a tag* - Any area which is not inside a tag, which includes the end (to the right of the ">").

### 13.2 Checks

| Action                | Selection start                 | Selection end                   | Other                                        |
|-----------------------|---------------------------------|---------------------------------|----------------------------------------------|
| **HTML add**          | Outside any open/close HTML tag | - Not inside a tag <br> - Must not flow out of any parent tags if they exist <br> - Must not flow into any child tags if they exist |   |
| **HTML change**       | Inside any open/close HTML tag  | N/A                             |                                              |
| **HTML delete**       | Inside any open/close HTML tag  | N/A                             |                                              |
| **HTML undo**         | N/A                             | N/A                             |                                              |
| **HTML redo**         | N/A                             | N/A                             |                                              |
| **HTML copy**         | Inside an open HTML tag         | N/A                             |                                              |
| **HTML apply**        | Inside an open HTML tag         | N/A                             |                                              |
| **HTML fix**          | N/A                             | N/A                             |                                              |
| **HTML sanitize**     | N/A                             | N/A                             |                                              |
| **HTML validate**     | N/A                             | N/A                             |                                              |
| **Text shadow copy**  | Inside an open HTML tag         | N/A                             |                                              |
| **Text shadow apply** | Inside an open HTML tag         | N/A                             |                                              |
| **Embedded add**      | N/A                             | N/A                             | No existing embedded tag                     |
| **Embedded remove**   | N/A                             | N/A                             | Has existing embedded tag                    |
| **Set level**         | N/A                             | N/A                             | Has existing embedded tag                    |
| **Embedded copy**     | Inside an open HTML tag         | N/A                             |                                              |
| **Embedded apply**    | Inside an open HTML tag         | N/A                             |                                              |
| **Ruby copy**         | Inside an open ruby tag         | N/A                             |                                              |
| **Ruby add**          | Outside an open/close HTML tag  | N/A                             | Cursor can be at the start of a non-ruby tag |
| **Ruby change**       | Inside an open ruby tag         | N/A                             |                                              |

### 13.3 Affected area

| Action                | Area                                                                      |
|-----------------------|---------------------------------------------------------------------------|
| **HTML add**          | To the right of the selection start, and to the left of the selection end |
| **HTML change**       | Matching open and close tags of the selected HTML block                   |
| **HTML delete**       | Matching open and close tags of the selected HTML block                   |
| **HTML apply**        | Open tag of the selected HTML block                                       |
| **HTML fix**          | All HTML                                                                  |
| **HTML sanitize**     | All HTML                                                                  |
| **Text shadow apply** | Open tag of the selected HTML block                                       |
| **Embedded add**      | End of the note editor textarea                                           |
| **Embedded remove**   | Embedded block if it exists                                               |
| **Set level**         | Open tag of the embedded block if it exists                               |
| **Embedded apply**    | Open tag of the embedded block if it exists                               |
| **Ruby add**          | To the right of the selection start                                       |
| **Ruby change**       | Selected ruby block                                                       |

### 13.4 Selection after action

| Action                | Selection                                                          |
|-----------------------|--------------------------------------------------------------------|
| **HTML add**          | The entire HTML block including any contents                       |
| **HTML change**       | Open tag of the selected HTML block, not including the "<" and ">" |
| **HTML delete**       | Nothing                                                            |
| **HTML apply**        | Open tag of the selected HTML block                                |
| **HTML fix**          | Nothing                                                            |
| **HTML sanitize**     | Nothing                                                            |
| **Text shadow apply** | Open tag of the selected HTML block                                |
| **Embedded add**      | N/A                                                                |
| **Embedded remove**   | N/A                                                                |
| **Set level**         | N/A                                                                |
| **Embedded apply**    | Open tag of the embedded block if it exists                        |
| **Ruby add**          | The entire ruby block                                              |
| **Ruby change**       | The entire ruby block                                              |

## 14 Settings

TranslatorAssist has multiple settings which can be modified to alter the functionality and look of the userscript. These settings can be modified from Danbooru's settings page.

**Example:** https://danbooru.donmai.us/settings

Once on the page, the settings can be found at **Userscript Menus** >> **TranslatorAssist** .

### 14.1 General settings

- **Script enabled:** Select which domains for the userscript to be active on. (default: all domains)
    - The userscript will always be active on the settings page regardless.
- **Close notice enabled:** Will show a notice when minimizing the UI as a reminder on how to restore it. (default: true)

### 14.2 Last noted settings

- **Check last noted enabled:** Will show a notice when first navigating to a post if it has been noted within the last X minutes. (default: true)
- **Last noted cutoff:** The number of minutes to use for the "Check last noted" check. (default: 15)
- **Query last noter enabled:** Will query for the last noter when the UI is first opened. (default: true)
    - This information gets populated in the **Info display** on the UI.
- **Last noter cache time:** Number of minutes to store the results of the query last noter data. (default: 5)
- **Filter last noter enabled:** Filters out self edits for the last noter check. (default: true)
- **New noter check enabled:** Will check every X minutes for a new noter when translate mode is active. (default: true)
- **New noter check interval:** Sets the interval in minutes for the new noter check. (default: 5)

### 14.3 Main settings

Setting that affect the **Main** section.

- **Available html tags:** The list of HTML tags that will be available for use in the **Blocks** subsection.
- **Available CSS styles:** The list of CSS styles that will be available for use in the **Styles** subsection.

### 14.4 Constructs settings

Settings that affect the **Constructs** section.

- **Text shadow enabled:** - Will show the text shadow subsection.
- **Ruby enabled:** - Will show the ruby subsection.
- **Available ruby styles:** The list of CSS styles that will be available for use in the **Ruby** menu.

**Note:** If text shadow and ruby are disabled, the entire **Constructs** section will be hidden.

### 14.5 Embedded settings

Settings that affect the **Embedded** section.

- **Embedded enabled:** - Will show the **Embedded** section.
- **Available embedded styles:** The list of CSS styles that will be available for use in the **Embedded** section.

### 14.5 Controls settings

Settings that affect the **Controls** section.

- **Controls enabled:** - Will show the **Controls** section.

### 14.5 Controls settings

Settings that affect the **Codes** section (the ♥ tab).

- **Codes enabled:** - Will show the **Codes** section.

## 15 Hotkeys

| Key combo | Description                        |
|-----------|------------------------------------|
| N         | Activate/deactivate translate mode |
| Alt + T   | Toggle minimized/full view of UI   |
| Alt + R   | Reset the position/size of the UI  |
