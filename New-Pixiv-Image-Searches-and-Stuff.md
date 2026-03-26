1. [Intro](#1-intro)
2. [Active pages](#2-active-pages)
3. [Side menu](#3-side-menu)
4. [Artwork menu](#4-artwork-menu)
5. [Info dialog](#5-info-dialog)
6. [Previews dialog](#6-previews-dialog)
7. [Settings menu](#7-settings-menu)
8. [Hotkeys](#8-hotkeys)

## 1 Intro

The userscript New Pixiv Image Search and Stuff provides various user interfaces for interacting with artworks on Pixiv.

## 2 Active pages

The following is the list of page types that the userscript currently handles.

- **Tag**
  - Example: https://www.pixiv.net/en/tags/original
- **Tag works**
  - Example: https://www.pixiv.net/en/tags/original/artworks
  - Example: https://www.pixiv.net/en/tags/original/illustrations
  - Example: https://www.pixiv.net/en/tags/original/manga
  - Example: https://www.pixiv.net/en/tags/original/novels
- **User**
  - Example: https://www.pixiv.net/en/users/1234
- **User works**
  - Example: https://www.pixiv.net/en/users/1234/illustrations
  - Example: https://www.pixiv.net/en/users/1234/manga
  - Example: https://www.pixiv.net/en/users/1234/novels
  - Example: https://www.pixiv.net/en/users/1234/artworks
- **User tag works**
  - Example: https://www.pixiv.net/en/users/1234/illustrations/original
  - Example: https://www.pixiv.net/en/users/1234/manga/original
  - Example: https://www.pixiv.net/en/users/1234/novels/original
  - Example: https://www.pixiv.net/en/users/1234/artworks/original
- **Bookmarks**
  - Example: https://www.pixiv.net/en/users/1234/bookmarks/artworks
  - Example: https://www.pixiv.net/en/users/1234/bookmarks/novels
- **Tag bookmarks**
  - Example: https://www.pixiv.net/en/users/1234/bookmarks/artworks/original
  - Example: https://www.pixiv.net/en/users/1234/bookmarks/novels/original
- **Series**
  - Example: https://www.pixiv.net/user/1234/series/5678
- **Artwork**
  - Example: https://www.pixiv.net/en/artworks/1234

## 3 Side menu

The side menu is available on all active pages, and shows status information, has various controls, with an optional statistics or tag panels. It shows up by default in the top left corner, and can be dragged around clicking and dragging the titlebar, and it's position gets saved between page loads. It's visibility can be toggled by clicking the "New NPISAS" link in any artwork menu, or by using the "Alt + 0" hotkey. Whenver the visibility is toggled off, it's position will be reset back to the top left corner of the page.

Any "?" links can be hovered/clicked to show the details for the nearby control.

### 3.1 Info tab

[[/images/NPISAS/side_menu-info.1.png|alt=Side menu]]

- **Page max:** The maximum artwork ID on the current page. Hover to show the artwork's time value.
- **Page min:** The minimum artwork ID on the current page. Hover to show the artwork's time value.
- **Time range:** The time range on the current page.
- **Local records:** The total number of local records. These are the post IDs set manually or with the image search.
- **Network errors:** Shows the total number of network errors experienced on the current page.

<details>
  <summary><strong>[Show detailed information]</strong></summary>

#### 3.1.1 Local records

- `L-click`: Refresh the count for the number of records.

#### 3.1.2 Network errors

- `L-click`: See the full error messages.

<hr>

</details>

### 3.2 Controls tab

[[/images/NPISAS/side_menu-controls.1.png|alt=Side menu]]

- **Confirm upload:** Whether to prompt the user when uploading the full artwork from the artwork menu.
- **Confirm download:** Whether to prompt the user when dowloading all images from the artwork menu.
- **Image indicators:** Toggles the visibility of all image indicators. This includes the viewed, AI, R-18, image count, and favorite icon.
- **Count views:** Enables/disables whether views of artworks are counted when viewed on the page.

### 3.3 Statistics tab

[[/images/NPISAS/side_menu-statistics.1.png|alt=Side menu]]

- Shows the total number of artworks by category on the current page thus far.

> **Note:** Not available on the Artwork view.

### 3.3 Tags tab

[[/images/NPISAS/side_menu-tags.1.png|alt=Side menu]]

- Shows the top tags on the current page. Is limited to 10 tags.

> **Note:** Not available on the Artwork view.

### 3.4 Settings

Clicking the **Settings** button will open up the settings menu.

## 4 Artwork menu

The artwork menu is available on all active pages.

On preview-type pages, it appears below the illust and artist captions.

[[/images/NPISAS/artwork_menu-preview.1.png|alt=Side menu]]

On an artwork page, it appears below the artist section, which is to the right of the main image at the top of the page.

[[/images/NPISAS/artwork_menu-main.1.png|alt=Side menu]]

The artwork menu has the following buttons.

- **New NPISAS:** Toggles the visibility of the side menu.
- **Info:** Shows a dialog with all of the information for that artwork.
- **?:** Hover to show the help for each of the artwork menu buttons.
- `danbooru results`: This will show either "no sources" or a Danbooru post link.
- `local results`: This will show either "no local" or a Danbooru post link.
- **Search:** Performs an image or URL search.
- **Upload:** Performs an upload operation.
- **Download:** Performs an download operation.

### 4.1 Danbooru results

On single image artworks, left-clicking this button will bring up the previews dialog, which shows all of the image previews, as well as the image dimensions and file sizes.

On multi image artworks, left-clicking this button also brings up the previews dialog with all of the above, with the addition of it showing the **Sources** addon.

By holding down the `ctrl` key, the underlying post link can be accessed, which can be left/right clicked.

If there is a more recent image on Pixiv than on Danbooru, the post link will be colored purple. Otherwise it will be colored green.

### 4.2 Local results

On single image artworks, left-clicking this button will allow posts to be manually added/removed.

On multi image artworks, left-clicking this button brings up the previews dialog, with it showing the **Unified** addon.

By holding down the `ctrl` key, the underlying post link can be accessed, which can be left/right clicked.

### 4.3 Search

On single image artworks, left-clicking this button perform an image search.

On multi image artworks, left-clicking this button brings up the previews dialog, with it showing the **Search** addon.

Right-clicking this button will perform a `pixivid:` search.

By holding down the `ctrl` key, the underlying search link can be accessed (only on single images), which can be left/right clicked.

### 4.4 Upload

On single image artworks, left/right-clicking will upload the artwork.

On multi image artworks, left-clicking this button brings up the previews dialog, with it showing the **Upload** addon. Right-clicking will upload the artwork.

By holding down the `ctrl` key, the underlying upload link can be accessed (for the full artwork), which can be left/right clicked.

### 4.5 Download

On single image artworks, left/right-clicking will download the image.

On multi image artworks, left-clicking this button brings up the previews dialog, with it showing the **Download** addon. Right-clicking will download all images.

By holding down the `ctrl` key, the underlying download link can be accessed (only on single images), which can be left/right clicked. This link only gets loaded once the preview dialog has been accessed at least once (through the danbooru results button). The link will be colored blue when it has a download link.

## 5 Info dialog

At the top of the dialog is the artwork title, then commentary.

Beneath that is a section with the following information:

- **Uploaded**: upload datetime.
- **Bookmarks**: total number of bookmarks.
- **Type**: illust or manga.
- **Reading**: scroll or book.
- **Original**: true or false.
- **AI**: true or false.
- **Tags**: list of tags on the artwork.
  - Tags that are locked (set by the user) are denoted with an "O", and an "X" otherwise.
  - Tags with a translation are colored green and with the translation to the side of the tag.
- **pxuser**: a link to the artist's account.
  - *Name*: The user's name.
  - *Account*: The user's account.
  - *View all artworks*: a link to the user's artworks page.
  - *View all bookmarks*: a link to the user's bookmarks page.

At the bottom of the dialog is the time that this information was last queried. The information can be updated by clicking the dialog's "Reload" button at the bottom.

## 6 Previews dialog

Shows all of the previews for the artwork. Beneath each preview iamge is the file size and image dimensions. The image previews and file sizes are only loaded as the image comes into view. If the file size cannot be loaded with the standard method, then it leaves a "load size" link. Clicking this link uses an alternate method of getting the size, which requires downloading the full image, which can be lengthy depending on the file size.

At the bottom of the dialog is the time that this information was last queried. The information can be updated by clicking the dialog's "Reload" button at the bottom.

When the artwork is multi image, there are a variety of addons which will appear beneath the file size and image dimensions.

### 6.1 Source addon

Shows a post ID link or "no sources" for each image.

If the post IDs link is green, then the latest image has been uploaded to Danbooru.

If the post IDs link is purple, then there is a more recent version on Pixiv than on Danbooru.

Can be switched to with the "Q" hotkey.

### 6.2 Search addon

On the left side is the local result. On the right side is the **Search** link.

Clicking the local result allows for the posts to be manually set. The post ID link can be directly right-clicked without holding down the `ctrl` key.

Left-clicking the **Search** link performs a similar search for that image. The underlying search link can be directly right-clicked without holding down the `ctrl` key.

Can be switched to with the "W" hotkey.

### 6.3 Upload addon

Left-clicking will upload that image.

The underlying upload link can be right-clicked can be directly right-clicked without holding down the `ctrl` key.

Can be switched to with the "E" hotkey.

### 6.4 Download addon

Left-clicking will download that image.

The underlying download link can be right-clicked can be directly right-clicked without holding down the `ctrl` key.

Can be switched to with the "R" hotkey.

### 6.5 Unified addon

Shows both the danbooru results and local results in one addon. The colors match what they do underneath the **Sources** and **Search** addon respectively.

Can be switched to with the "T" hotkey.

## 7 Settings menu

This can be accessed via the "Settings" button in the side menu, or by using the "Alt + M" hotkey.

Clicking the tabs at the top will switch to that particular section.

The settings can be saved by clicking the **Save** button, or by using the "Alt + S" hotkey.

The settings can be reset to their defaults by clicking the **Factory reset** button, or by using the "Alt + R" hotkey.

The settings menu can be closed with the **Close** button, or by using the "Alt + C" hotkey.

## 8 Hotkeys

| Key combo | Description                        |
|:---------:|:-----------------------------------|
| Alt + 0   | Toggle the side menu               |
| Q         | Switches to the sources addon      |
| W         | Switches to the search addon       |
| E         | Switches to the upload addon       |
| R         | Switches to the download addon     |
| T         | Switches to the unified addon      |
| Alt + M   | Open settings menu                 |
| Alt + C   | Close settings menu                |
| Alt + S   | Save menu settings                 |
| Alt + R   | Reset menu settings                |
