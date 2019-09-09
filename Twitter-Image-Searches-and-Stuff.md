1. [Installation](#1-installation)
2. [Help menus](#2-help-menus)
3. [Twitter page types](#3-twitter-page-types)
4. [Side menu](#4-side-menu)
5. [Image menu](#5-image-menu)
6. [IQDB query](#6-iqdb-query)
7. [Advanced tooltips](#7-advanced-tooltips)
8. [Tweet highlights](#8-tweet-highlights)
9. [Tweet indicators](#9-tweet-indicators))
10. [Autoclick IQDB](#10-autoclick-iqdb)
11. [Tweet statistics](#11-tweet-statistics)
12. [Tweet view addons](#12-tweet-view-addons)
13. [Hotkeys](#13-hotkeys)

## 1 Installation

When first installed there should be a link in the **Side Menu** with the text "**Install Database**" located on the **Database version** line. Clicking this will download and install the Tweet Database. This can take several minutes, and moving the focus away from the page will halt the process. There is a load counter during this process that shows the installation progress which will be finished when it reaches zero.

## 2 Help menus

There are many help links "**( ? )**" in various places on the interface which have information on the function(s) of nearby controls. Hover over the "**?**" or click it to display that information.

## 3 Twitter page types

The page type is referenced several times in this guide and is described by the following.

* **Regular timeline**
  * Example: `https://twitter.com/some_account`
* **Media timeline**
  * `/media` in the URL.
  * `/search` in the URL, when the ``from:`` and ``filter:images`` metatags are used.
* **Tweet view**
  * Example: `https://twitter.com/some_account/status/12345678`

## 4 Side menu

The side menu is available on most pages which shows status information and has various controls.

[[/images/TISAS/side_menu.1.png|alt=Side menu]]

* **Database version:** Will contain the database version #, or a link to Upgrade/Install the database.
* **Current records:** How far behind the database records are from what is on Danbooru.
* **Total records:** The current number of records.
* **Artist highlights:** Enables tweet fading/hiding based upon their favorite score.
* **Current fade level:** Alters the current fade level.
* **Current hide level:** Alters the current fade level.
* **Autoclick IQDB:** Enables auto-clicking the IQDB link in the tweet image menu.
* **Tweet indicators:** Shows tweet indicators and their controls.
* **Network errors:** Shows the total number of network errors experienced on the current page.
* **Settings:** Opens up the user settings menu (see User settings below).

<details>
  <summary><strong>[Show detailed information]</strong></summary>

### 4.1 Database version

* `L-click`:
  * *Version #*: Query Danbooru for the latest record position to use.
     * Useful for when the records are very far behind as shown by **Current records**.
     * > **WARNING!** This may cause records to be missed.
  * *Upgrade database*: Download and merge the remote Tweet Database to local records.
  * *Install database*: Download and install the remote Tweet Database.
* `R-click` (*version # only*): Opens a new tab to the records start position on Danbooru.

### 4.2 Current records

* `L-click`: Keep querying Danbooru until the local records are current with Danbooru.

### 4.3 Total records

* `L-click`: Refresh the count for the number of records.

### 4.4 Artist highlights

* `L-click`: Toggle states between enabled/disabled.
  * The display shows the action to perform: **Enable** => `enabled`, **Disable** => `disabled`.


>  **Note:** 
>  * This setting only affects the  media timeline.

### 4.5 Current fade level

### 4.6 Current hide level

### 4.7 Autoclick IQDB

* `L-click`: Toggle states between enabled/disabled.
  * The display shows the action to perform: **Enable** => `enabled`, **Disable** => `disabled`.

>  **Note:**
> * This setting only affects the media timeline.

### 4.8 Tweet indicators

* `L-click`: Toggle states between showed/hidden.
  * The display shows the action to perform: **Show** => `showed`, **Hide** => `hidden`.

> **Note:**
> * This setting is global across Twitter.

### 4.9 Network errors

</details>

[Database version]: https://github.com/BrokenEagle/JavaScripts/wiki/Twitter-Image-Searches-and-Stuff-(under-construction)#121-database-version

## 5 Image menu

An image menu will be displayed on applicable tweets which shows tweet status information and has various controls.

<ul>
<li><strong>No posts found</strong>:</li>
    <ul><li>
        <table><tbody>
            <tr>
                <td>Initial menu</td>
                <td>[[/images/TISAS/image_menu.1.png|alt=Image menu 1]]</td>
            </tr>
            <tr>
                <td>Nothing found</td>
                <td>[[/images/TISAS/image_menu.2.png|alt=Image menu 2]]</td>
            </tr>
        </tbody></table>
    </li></ul>
</li>
<li><strong>Posts found</strong>:</li>
    <ul><li>
        <table><tbody>
            <tr>
                <td>Single post</td>
                <td>[[/images/TISAS/image_menu.3.png|alt=Image menu 3]]</td>
            </tr>
            <tr>
                <td>Multiple posts</td>
                <td>[[/images/TISAS/image_menu.4.png|alt=Image menu 4]]</td>
            </tr>
        </tbody></table>
    </li></ul>
</li>
</ul>

- **no source** - Nothing was found in the database.
- Post-type link:
  - **post ####** - One post was found matching in the Tweet Database for that Tweet.
  - **# sources** - More than one post was found matching in the Tweet Database for that Tweet.
- **Check URL** - Queries Danbooru for the tweet URL.
- **Check IQDB** - Queries Danbooru for an image match.
- **no results** - Nothing was found on the database.

<details>
  <summary><strong>[Show detailed information]</strong></summary>

### 5.1 No source

* `L-click`: Add posts manually to the tweet.

### 5.2 Post-type link

* `L-click`: Depends on the setting of **Confirm delete** in the settings menu.
  * `enabled` - Add/remove posts from the tweet.
  * `disabled` - Open post link to Danbooru.
* `R-click`:  Open post link to Danbooru.

### 5.3 Check URL

* `L-click`: Performs a URL query to Danbooru.

> **Note:** 
> * Matches are automatically added to the Tweet Database.

### 5.4 Check IQDB

* `L-click`: Performs an image query to Danbooru.

> **Note:** 
> * Queries with more than one image will be presented with a confirmation dialog.
> * Matches are not automatically added to the Tweet Database, and must be confirmed by the user.

### 5.5 No results

* `L-click`: Reset the "**Check IQDB**" link.

</details>

## 6 IQDB query

Will query Danbooru for similar images and process results if there are any.

<details>
  <summary><strong>[Show detailed information]</strong></summary>

### 6.1 Query confirmation

When more than one image is present, a dialog will be presented asking the user to select which images to query.

[[/images/TISAS/iqdb_confirm.1.png|alt=IQDB Confirm]]

Those highlighted in blue will be queried. Clicking an image will toggle its selected state. Clicking "**Submit**" will execute the query and clicking "**Cancel**" will back out.

### 6.2 Result score coloration

If results are found, a post-type link is shown with a color based upon the highest similarity % score of the results returned, with the score cutoff being 80%.

**Similarity score table:**

* `95-100%`: Green
* ` 90-95%`: Blue
* ` 85-90%`: Orange
* ` 80-85%`: Red

### 6.2 Save confirmation

Clicking the link will provide the user with a prompt asking the user to confirm the post IDs being saved.

[[/images/TISAS/iqdb_save.1.png|alt=IQDB Save]]

Clicking "**OK**" will save the post IDs to the Tweet Database and clicking "**Cancel**" will back out.

</details>

## 7 Advanced tooltips

When these are enabled via the **Settings Menu**, a popup tooltip with more information will be shown while hovering over a post-type link. 

* Danbooru results that match a Twitter image are highlighted by a green border.
* Left clicking a result will toggle the selection status indicated by a black border (black == selected).
* Right clicking the image will allow the post to be opened into a new tab.

When confirming the results by clicking the post-type link, any posts that are selected will be deleted while those that are not will be saved.

<details>
  <summary><strong>[Show detailed information]</strong></summary>

### 7.1 Tweet results

[[/images/TISAS/tweet_results.1.png|alt=Tweet results]]

* When the **Delete all** checkbox is selected, all results will be deleted regardless of result selection status.

### 7.2 IQDB results

[[/images/TISAS/iqdb_results.1.png|alt=IQDB results]]

* Each tweet image on the left is presented next to the list of matching results if there are any.
* All results start out as unselected and therefore will be saved. 

> **Note:** Results are only saved if the post-type link is clicked and the results are confirmed.

</details>

## 8 Tweet highlights

When score highlights are enabled via the **Settings Menu**, tweets are compared against other nearby Tweets based on their favorite count. 

> **Note:** Only available on the media timeline.

<details>
  <summary><strong>[Show detailed information]</strong></summary>

### 8.1 Border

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

### 8.2 Fading/hiding

Tweets can be faded or hidden based upon their score category. The default levels for these can be adjusted in the settings menu.  Additionally, the page level can adjusted by clicking the current level "+" or "-" links in the side menu.

> **Note:** 
> * This effect can be disabled on a per artist basis using the control "**Artist highlights**" in the side menu.

</details>

## 9 Tweet indicators

When these are enabled via the **Settings Menu**, individual tweets or all Tweets from an artist can be marked permanently or temporarily.

<details>
  <summary><strong>[Show detailed information]</strong></summary>

### 9.1 Indicators

Shown at the top of a tweet.

[[/images/TISAS/indicator_display.1.png|alt=Indicator display]]

* (A) - permanent artist
* (T) - permanent tweet
* (a) - temporary artist
* (t) - temporary tweet

### 9.2 Controls

Shown at the bottom of a tweet.

[[/images/TISAS/indicator_controls.1.png|alt=Indicator controls]]

* **Mark**: permanent
* **Count**: temporary

> **Note:**
> * Tweet indicator controls can be shown/hidden from the side menu.

### 9.3 Counter

Displays the current count of the temporarily marked tweets on the page.

[[/images/TISAS/indicator_counter.1.png|alt=Indicator counter]]

* Left side - artist count
* Right side - tweet count

> **Note:**
> * The tweet indicator counter can be shown/hidden from the side menu.

</details>

## 10 Autoclick IQDB

When this is enabled via the **Settings Menu**, the script will automatically click the "**Check IQDB**" links. The availability of this setting varies by page type as described bellow.

* **Regular timeline**: Unavailable
* **Media timeline**: Must be enabled in the **Side Menu** on a per-artist basis.
* **Tweet view**: Active

## 11 Tweet statistics

When this is enabled via the **Settings Menu**, the tweet statistics will be shown beneath the side menu.

[[/images/TISAS/tweet_statistics.1.png|alt=Tweet statistics]]

The average number of replies, retweets, and favorites are shown for the current timeline. Clicking one of the headers in the first two rows will narrow the search results by those categories. Clicking "Total" will reset it back to showing all.

> **Note:** Not available on the Tweet view.

## 12 Tweet view addons

There are several additional UI enhancements available for the Tweet view alone.

<details>
  <summary><strong>[Show detailed information]</strong></summary>

### 12.1 Media link

When this is enabled via the **Settings Menu**, it shows a **Media** link which will navigate to the tweet creator's media timeline (`/media/`).

[[/images/TISAS/media_link.1.png|alt=Media link]]

It is shown in the upper right of the tweet next to the **Follow** link.

### 12.2 Download original

When this is enabled via the **Settings Menu**, it shows a **Download original** section with links which will download the original image/video.

[[/images/TISAS/download_original.1.png|alt=Download original]]

* `L-click`: Downloads the image/video.
* `R-click`: Can open the original image/video into a new tab.
* All images: Downloads all of the images.
  * Only shown on tweets with more than one image. 

This section can be shown above or below the images, and is settable via the **Settings menu**.

</details>

## 13 Hotkeys

| Key combo | Description                        |
|:---------:|:-----------------------------------|
| Alt + M   | Open settings menu                 |
| Alt + C   | Close settings menu                |
| Alt + S   | Save menu settings                 |
| Alt + R   | Reset menu settings                |
| Alt + H   | Enable/Disable Tweet fading/hiding |
| Alt + I   | Show/Hide Tweet indicator controls |
| Alt + Q   | Enable/Disable Auto IQDB clicking  |
| Alt + -   | Decrease fade level                |
| Alt + =   | Increase fade level                |
| Alt + [   | Decrease hide level                |
| Alt + ]   | Increase hide level                |
