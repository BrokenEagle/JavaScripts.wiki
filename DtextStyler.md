1. [Intro](#1-intro)
2. [Active pages](#2-active-pages)
3. [User interface](#3-user-interface)
4. [Definitions](#4-definitions)
5. [Markup controls](#5-markup-controls)
    1. [Font](#51-font)
    2. [Special](#52-special)
    3. [Blocks](#53-blocks)
    4. [Links](#54-links)
    5. [Tables](#55-tables)
6. [Markup actions](#6-markup-actions)

## 1 Intro

The userscript DtextStyler is primarily a user interface (UI) which gives users the ability to more quickly format DText markup.

## 2 Active pages

The UI itself will activate on a page depending on whether there is an available DText input or not. There is also a setting menu on the user settings page.

| Page              | URL path format         | Available types             |
|:-----------------:|:------------------------|:----------------------------|
| POSTS/SHOW        | `/posts/1234`           | artist commentary, comments |
| UPLOADS/SHOW      | `/uploads/1234`         | artist commentary           |
| COMMENTS/INDEX    | `/comments  `           | comments                    |
| FORUM_TOPICS/SHOW | `/forum_topics/1234`    | forum posts                 |
| FORUM_TOPICS/NEW  | `/forum_topics/new`     | forum posts                 |
| WIKI_PAGES/EDIT   | `/wiki_pages/blah/edit` | wiki pages                  |
| WIKI_PAGES/NEW    | `/wiki_pages/new`       | wiki pages                  |
| POOLS/EDIT        | `/pools/1234/edit`      | pools                       |
| POOLS/NEW         | `/pools/new`            | pools                       |
| DMAILS/NEW        | `/dmails/new`           | dmails                      |
| User settings     | `/settings`             | N/A                         |

## 3 User interface

The UI will appear when a DText input becomes available. It will be present as long as the DText input is present.

[[/images/DtextStyler/user_interface.1.png|alt=User interface]]

## 4 Definitions

- **Markup tag:** Open and close tags take the form of `[tag]` and `[/tag]` respectively.
- **Inline:** The placement of inline markup tags does not matter, and will not affect the output.
- **Block:** The placement of block markup tags does matter, and needs to go at the start of a line. Additionally, the open tag must have a blank line before, and the end tag must have a blank line after.

## 5 Markup controls

Markup can either be inline, block, or both. Markup which can be either will be inline or block depending on whether the open and close markup tags are both at the start of the line.

Unless otherwise specified, the text that will be selected after the control is clicked will be the entirety of the affected text, which includes both the open and close markup tags.

### 5.1 Font

Font markup is **inline**.

[[/images/DtextStyler/font_controls.1.png|alt=Font controls]]

#### 5.1.1 Bold

Will surround the selected text with the open `[b]` and close `[\b]` markup tags, which will make the selected text bold when rendered.

- **Example:** `[b]bold text[/b]`
- **Output:** **bold text**

#### 5.1.2 Italic

Will surround the selected text with the open `[i]` and close `[\i]` markup tags, which will make the selected text italic when rendered.

- **Example:** `[i]italic text[/i]`
- **Output:** *italic text*

#### 5.1.3 Underline

Will surround the selected text with the open `[u]` and close `[\u]` markup tags, which will underline the selected text when rendered.

- **Example:** `[u]underline text[/u]`
- **Output:** [[/images/DtextStyler/underline_text.1.png|alt=Underline text]]

#### 5.1.4 Strikethrough

Will surround the selected text with the open `[s]` and close `[\s]` markup tags, which will strikethrough the selected text when rendered.

- **Example:** `[s]strikethrough text[/s]`
- **Output:** ~~strikethrough text~~

### 5.2 Special

Special markup is **inline/block**. When both open and close tags are at the start of the line, DtextStyler will enforce there to be a blank line before and after the open and close markup tags.

[[/images/DtextStyler/special_controls.1.png|alt=Special controls]]

#### 5.2.1 Translate

Will surround the selected text with the open `[tn]` and close `[\tn]` markup tags, which will format the selected text with the translated text style.

- **Example:** `Can be used to specially mark text ([tn]special text[/tn]).`
- **Output:** Can be used to specially mark text (<sub>special text</sub>).

#### 5.2.2 Spoiler

Will surround the selected text with the open `[spoiler]` and close `[\spoiler]` markup tags, will hide the selected text until hovered over by the mouse pointer.

- **Example:** `Can be used to hide [spoiler]sensitive text[/spoiler].`
- **Output:** Can be used to hide ██████████████.

#### 5.2.3 Code

Will surround the selected text with the open `[code]` and close `[\code]` markup tags, which will format the selected text with the code text style.

- **Example:**

```
[code]
#page {
    display: none;
}
[/code]
```
- **Output:**

```
#page {
    display: none;
}
```

**Note:** Code text style enforces the preservation of whitespace.

#### 5.2.4 No DText

Will surround the selected text with the open `[nodtext]` and close `[\nodtext]` markup tags, which will turn off all Dtext processing for the surrounded text.

- **Example:** `[nodtext]Can be used to show markup like [b].[/nodtext]`
- **Output:** Can be used to show markup like [b].

### 5.3 Blocks

Block markup is **block**. DtextStyler will enforce there to be a blank line before and after the open and close markup tags.

[[/images/DtextStyler/block_controls.1.png|alt=Block controls]]

#### 5.3.1 Quote

Will surround the selected text with the open `[quote]` and close `[\quote]` markup tags, which will place the selected text into a quote container.

- **Example:**

```
[quote]

This is a quote block.

[/quote]
```

- **Output:**

> This is a quote block.

#### 5.3.2 Expand

Will surround the selected text with the open `[expand]` and close `[\expand]` markup tags, which will place the selected text into a expand container.

- **Example:**

```
[expand]

This is an expand block.

[/expand]
```

- **Output:**

[[/images/DtextStyler/expand_block.1.png|alt=Expand block]]

### 5.4 Links

Links are **inline**.

[[/images/DtextStyler/link_controls.1.png|alt=Link controls]]

#### 5.4.1 Textile

Will surround the selected text with the open `"` and close  `":[url]` , leaving `url` selected. The text surrounded by quotes is what will be shown, and the `url` portion will be the HTTP link.

- **Example:** `"List of emoticons":[https://en.wikipedia.org/wiki/List_of_emoticons]`
- **Output:** <a href="https://en.wikipedia.org/wiki/List_of_emoticons">List of emoticons</a>

#### 5.4.2 Wiki

Will surround the selected text with the open `[[` and close `]]`, which will create a link to the Danbooru wiki using the selected text.

- **Example:** `[[Tag Group:Symbols]]`
- **Output:** <a href="https://danbooru.donmai.us/wiki_pages/tag_group%3Asymbols">Tag Group:Symbols</a>

#### 5.4.3 Named

Will surround the selected text with the open `[[wiki_name|` and close `]]`, which will create a named link with the selected text being displayed, leaving `wiki_name` selected. The `wiki_text` portion needs to be replaced with the name of the Danbooru wiki.

- **Example:** `[[kantai_collection|Kancolle]]`
- **Output:** <a href="https://danbooru.donmai.us/wiki_pages/kantai_collection">Kancolle</a>

#### 5.4.4 Search

Will surround the selected text with the open `{{` and close `}}`, which will create a Danbooru post search link using the selected text.

- **Example:** `{{1girl solo}}`
- **Output:** <a href="https://danbooru.donmai.us/posts?tags=1girl%20solo">1girl solo</a>

### 5.5 Tables

Tables are **block**, and require the selected text to be in comma-separated value (CSV) format.

[[/images/DtextStyler/table_controls.1.png|alt=Table controls]]

#### 5.5.1 Full table

The first row will be the headers for the table, and the remaining rows will be the data.

- **Example:**

```
a,b,c
1,2,3
```

- **Output:**

| a | b | c |
|---|---|---|
| 1 | 2 | 3 |

#### 5.5.1 Headless table

Has no headers; all of the rows are data.

- **Example:**

```
a,b,c
1,2,3
```

- **Output:**

<table>
<tbody>
<tr>
<td>a</td>
<td>b</td>
<td>c</td>
</tr>
<tr>
<td>1</td>
<td>2</td>
<td>3</td>
</tr>
</tbody>
</table>

## 6 Markup actions

Everytime a markdown control is used, it stores the prior state in a buffer for each dtext input, plus it removes all states to the right of the current position. Typing in the dtext input clears all states.

[[/images/DtextStyler/action_controls.1.png|alt=Action controls]]

### 6.1 Undo

Goes back one position in the buffer.

### 6.2 Redo

Goes forward one position in the buffer.
