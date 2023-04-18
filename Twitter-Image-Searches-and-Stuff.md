1. [Installation](#1-installation)
2. [Help menus](#2-help-menus)
3. [Twitter page types](#3-twitter-page-types)
4. [Side menu](#4-side-menu)
5. [Tweet menu](#5-tweet-menu)
6. [Image menu](#6-image-menu)
7. [IQDB query](#7-iqdb-query)
8. [Advanced tooltips](#8-advanced-tooltips)
9. [Tweet highlights](#9-tweet-highlights)
10. [Tweet addons](#10-tweet-addons)
11. [Hotkeys](#11-hotkeys)

## 1 Installation

When first installed there should be a link in the **Side Menu**, under the **Info** tab, with the text "**Install Database**" located on the **Database version** line. Clicking this will download and install the Tweet Database.

If there is difficulty getting the database to download, it can always be installed manually. The database download links can be found on [topic #16342](https://danbooru.donmai.us/forum_topics/16342) on the Danbooru forum.

Once started, the process can take several minutes, and moving the focus away from the page will halt the process. There is a load counter during this process that shows the installation progress which will be finished when it reaches zero.

## 2 Help menus

There are many help links "**( ? )**" in various places on the interface which have information on the function(s) of nearby controls. Hover over the "**?**" or click it to display that information.

## 3 Twitter page types

The page type is referenced several times in this guide and is described by the following.

- **Regular timeline**
  - Example: `https://twitter.com/some_account`
- **Media timeline**
  - `/media` in the URL.
  - `/search` in the URL, when the ``from:`` and ``filter:images`` metatags are used.
- **Tweet view**
  - Example: `https://twitter.com/some_account/status/12345678`

## 4 Side menu

The side menu is available on most pages which shows status information and has various controls.

### 4.1 Info tab

[[/images/TISAS/side_menu-info.1.png|alt=Side menu]]

- **Database version:** Will contain the database version #, or a link to Upgrade/Install the database.
- **Current records:** How far behind the database records are from what is on Danbooru.
- **Total records:** The current number of records.
- **Available sauce:** Shows the total amount of API usage left available.
- **Network errors:** Shows the total number of network errors experienced on the current page.

<details>
  <summary><strong>[Show detailed information]</strong></summary>

#### 4.1.1 Database version

- `L-click`:
  - *Version #*: Query Danbooru for the latest record position to use.
     * Useful for when the records are very far behind as shown by **Current records**.
     * > **WARNING!** This may cause records to be missed.
  - *Upgrade database*: Download and merge the remote Tweet Database to local records.
  - *Install database*: Download and install the remote Tweet Database.
- `R-click` (*version # only*): Opens a new tab to the records start position on Danbooru.

#### 4.1.2 Current records

- `L-click`: Keep querying Danbooru until the local records are current with Danbooru.

#### 4.1.3 Total records

- `L-click`: Refresh the count for the number of records.

#### 4.1.4 Available sauce

- This only populates when clicking the **Sauce** link
- Results are kept for only 1 hour.

#### 4.1.5 Network errors

- `L-click`: See the full error messages.

<hr>

</details>

### 4.2 Controls tab

[[/images/TISAS/side_menu-controls.1.png|alt=Side menu]]

- **Download links:** Shows the download section with the download links.
- **View indicators:** Shows additional highlights on tweets that have already been viewed
- **Autoclick IQDB:** Enables auto-clicking the IQDB link in the tweet image menu.
- **Page navigation:** Blocks the page from automatically refreshing or navigating to an external site.

<details>
  <summary><strong>[Show detailed information]</strong></summary>

#### 4.2.1 Download links

When this is enabled via the **Settings Menu**, it shows a **Download** section with links which will download the original image/video.

[[/images/TISAS/download_original.2.png|alt=Download original]]

- Page availability
  - **All pages**: Available
- Download controls
  - `L-click`: Downloads the image/video.
  - `R-click`: Can open the original image/video into a new tab.
  - All images: Downloads all of the images.
    * Only shown on tweets with more than one image. 
- Menu controls
  - `L-click`: Toggle states between shown/hidden.
    * The display shows the action to perform: **Show** => `shown`, **Hide** => `hidden`.

> **Note:** The counter next to the **Download** text is there to show the number of images waiting to download.

#### 4.2.2 Autoclick IQDB

When this is enabled via the **Settings Menu**, the script will automatically click the "**Check IQDB**" links. The availability of this setting varies by page type as described bellow.

- Page availability
  - **Regular timeline**: Unavailable
  - **Media timeline**: Must be enabled in the **Side Menu** on a per-artist basis.
  - **Tweet view**: Active
- Menu controls
  - `L-click`: Toggle states between enabled/disabled.
    * The display shows the action to perform: **Enable** => `enabled`, **Disable** => `disabled`.

#### 4.2.3 View indicators

When this is enabled via the **Settings Menu**, the last viewed time will be presented for both tweets and timelines. When **Show** is selected from the side menu controls, it renders a grey vertical bar on the left side of a previously viewed tweet.

- Page availability
  - **All timelines**: Available
  - **Tweet view**: Unavailable
    * It still records the tweet as viewed, but shows no additional highlights.
- Time ago values
  - Hovering over these gives the absolute time (UTC) that a tweet/timeline was viewed.
- Menu controls
  - `L-click`: Toggle states between shown/hidden.
    * The display shows the action to perform: **Show** => `shown`, **Hide** => `hidden`.

#### 4.2.4 Page navigation

- Page availability
  - **All pages**: Available
- Menu controls
  - `L-click`: Toggle states between locked/unlocked.
    * The display shows the action to perform: **Lock** => `locked`, **Unlock** => `unlocked`.

<hr>

</details>

### 4.3 Statistics tab

[[/images/TISAS/side_menu-statistics.1.png|alt=Side menu]]

- Shows the total number of tweets by category on the current timeline thus far.
- Also shows the average number of replies, retweets, and favorites.
- Clicking one of the headers in the first two rows will narrow the search results by those categories.
- Clicking **Total** will reset it back to showing all.

> **Note:** Not available on the Tweet view.

### 4.4 Settings

Clicking the **Settings** button will open up the settings menu, which contains all of the configuration settings, as well as import/export/install controls.

## 5 Tweet menu

The tweet menu currently has three sections: header, [image menu](#5-image-menu), [download section](#421-download-links).

- Left-clicking the **NTISAS** header on any tweet will hide/show the side menu.

## 6 Image menu

An image menu will be displayed on applicable tweets which shows tweet status information and has various controls.

<ul>
<li><strong>Query menu</strong>:</li>
    <ul><li>
        <table><tbody>
            <tr>
                <td>Initial state</td>
                <td>[[/images/TISAS/image_menu-initial.1.png|alt=Image menu initial]]</td>
            </tr>
            <tr>
                <td>Nothing found</td>
                <td>[[/images/TISAS/image_menu-not_found.1.png|alt=Image menu not found]]</td>
            </tr>
        </tbody></table>
    </li></ul>
</li>
<li><strong>Posts menu</strong>:</li>
    <ul><li>
        <table><tbody>
            <tr>
                <td>Single post</td>
                <td>[[/images/TISAS/image_menu-single_post.1.png|alt=Image menu single post]]</td>
            </tr>
            <tr>
                <td>Multiple posts</td>
                <td>[[/images/TISAS/image_menu-multiple_posts.1.png|alt=Image menu multiple_posts]]</td>
            </tr>
        </tbody></table>
    </li></ul>
</li>
</ul>

### 6.1 Query menu

- Query controls
  - **URL** - Queries Danbooru for the tweet URL.
  - **IQDB** - Queries Danbooru for an image match.
  - **Sauce** - Queries SauceNAO for an image match.
  - **Cancel** - Closes the query menu and opens the posts menu.
- Query results
  - **no source** - Nothing was found in the database.
  - **no results** - No image matches were found.

> **Note:** If the **Cancel** control is not present, then it means that the tweet currently has no saved results.

### 6.2 Posts menu

- Posts controls
  - **Merge** - Opens the query menu to do further queries and merge the results.
- Posts results
  - **post ####** - One post was found matching in the Tweet Database for that Tweet.
  - **# sources** - More than one post was found matching in the Tweet Database for that Tweet.

> **Note:** If the **Merge** control is not present, then the results have not yet been confirmed and will be lost if the tweet is scrolled out of view. To confirm the results, left click the post link, and click **OK** on the popup menu.

<details>
  <summary><strong>[Show detailed information]</strong></summary>

### 6.3 Controls

Each control has various click functions available.

### 6.3.1 URL

- `L-click`: Performs a URL query to Danbooru.

Matches are automatically added to the Tweet Database.

### 6.3.2 IQDB/Sauce

- `L-click`: Performs an image query to Danbooru/SauceNAO.

Queries with more than one image will be presented with a confirmation dialog. Matches are not automatically added to the Tweet Database, and must be confirmed by the user.

#### 6.3.3 Post-type link

##### 6.3.3.1 Before confirm

[[/images/TISAS/results_confirm.1.png|alt=Results Confirm]]

- `L-click`: Save posts to a tweet.
- `R-click`: Open post link to Danbooru.

##### 6.3.3.2 After confirm

[[/images/TISAS/results_delete.1.png|alt=Results Delete]]

- `L-click`: Add/remove posts from the tweet.
- `R-click`:  Open post link to Danbooru.

#### 6.3.4 No source

[[/images/TISAS/results_manual.1.png|alt=Results Manual]]

- `L-click`: Add posts manually to the tweet.

### 6.5 No results

- `L-click`: Reset the "**IQDB/Sauce**" link.

### 6.6 Merge

- `L-click`: Opens the query menu for further queries.

### 6.7 Cancel

- `L-click`: Closes the query menu and returns to the posts menu.

<hr>

</details>

## 7 IQDB/Sauce query

Will query Danbooru for similar images and process results if there are any.

<details>
  <summary><strong>[Show detailed information]</strong></summary>

### 7.1 Query confirmation

When more than one image is present, a dialog will be presented asking the user to select which images to query.

[[/images/TISAS/iqdb_confirm.2.png|alt=IQDB Confirm]]

- All previews start out as selected, indicated by a blue border (blue == selected).
- Left clicking a preview will toggle the selection status.
- **All/None/Invert** will change all selected states according to the control.

Clicking "**Submit**" will execute the query and clicking "**Cancel**" will back out.

### 7.2 Result score coloration

If results are found, a post-type link is shown with a color based upon the highest similarity % score of the results returned, with the score cutoff being 80%.

-*Similarity score table:**

- `95-100%`: Green
- ` 90-95%`: Blue
- ` 85-90%`: Orange
- ` 80-85%`: Red

### 7.3 Save confirmation

Clicking the link will provide the user with a prompt asking the user to confirm the post IDs being saved.

[[/images/TISAS/results_confirm.1.png|alt=Results Confirm]]

Clicking "**OK**" will save the post IDs to the Tweet Database and clicking "**Cancel**" will back out.

<hr>

</details>

## 8 Advanced tooltips

When these are enabled via the **Settings Menu**, a popup tooltip with more information will be shown while hovering over a post-type link. 

- Danbooru results that match a Twitter image are highlighted by a green border.
- Left clicking a result will toggle the selection status indicated by a black border (black == selected).
- Right clicking the image will allow the post to be opened into a new tab.

When confirming the results by clicking the post-type link, any posts that are selected will be deleted while those that are not will be saved.

<details>
  <summary><strong>[Show detailed information]</strong></summary>

### 8.1 Tweet results

[[/images/TISAS/tweet_results.2.png|alt=Tweet results]]

- Selected posts will be removed once confirmed.
- Additional controls are available when there is more than one result.
  - **All** - unselects all
  - **None** - selects all
  - **Invert** - inverts the selection

### 8.2 IQDB results

[[/images/TISAS/iqdb_results.2.png|alt=IQDB results]]

- Each tweet image on the left is presented next to the list of matching results if there are any.
- Selected posts will be removed once confirmed.
- Additional controls are available when there is more than one result.
  - **All** - unselects all
  - **None** - selects all
  - **Invert** - inverts the selection
- Results are only saved if the post-type link is clicked and the results are confirmed.
  - If the tweet is scrolled out of view, then the results are lost and will need to be queried again.

<hr>

</details>

## 9 Tweet highlights

When score highlights are enabled via the **Settings Menu**, tweets are compared against other nearby Tweets based on their favorite count. 

> **Note:** Only available on the media timeline.

<details>
  <summary><strong>[Show detailed information]</strong></summary>

### 9.1 Border

They are then given a colored border given based upon that comparison.

| Category      | Color  |
|:--------------|:-------| 
| Excellent     | red    |
| Good          | orange |
| Above average | green  |
| Fair          | blue   |
| Below average | purple |
| Poor          | black  |

<details>
  <summary><strong>[Show score calculations]</strong></summary>

A quartile system is used to assign tweets to various categories noted above. 

| Category      | Calculation               |
|:--------------|:--------------------------| 
| Excellent     | `((Q3 + Max) / 2) -> Max` |
| Good          | `Q3 -> ((Q3 + Max) / 2)`  |
| Above average | `Q2 -> Q3`                |
| Fair          | `Q1 -> Q2`                |
| Below average | `((Q1 + Min) / 2) -> Q1`  |
| Poor          | `Min -> ((Q1 + Min) / 2   |

</details>

<hr>

</details>

## 10 Tweet addons

There are several additional UI enhancements available for the Tweet view alone.

<details>
  <summary><strong>[Show detailed information]</strong></summary>

### 10.1 Media link

When this is enabled via the **Settings Menu**, it shows a **Media** link which will navigate to the tweet creator's media timeline (`/media/`).

[[/images/TISAS/media_link.1.png|alt=Media link]]

It is shown in the upper right of the tweet next to the **Follow** link.

<hr>

</details>

## 11 Hotkeys

| Key combo | Description                        |
|:---------:|:-----------------------------------|
| Alt + 1   | Switch to info tab                 |
| Alt + 2   | Switch to controls tab             |
| Alt + 3   | Switch to statistics tab           |
| Alt + D   | Show/hide downloads section        |
| Alt + V   | Show/hide view indicators          |
| Alt + Q   | Enable/Disable Auto IQDB clicking  |
| Alt + M   | Open settings menu                 |
| Alt + C   | Close settings menu                |
| Alt + S   | Save menu settings                 |
| Alt + R   | Reset menu settings                |
