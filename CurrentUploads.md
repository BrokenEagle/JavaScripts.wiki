1. [Intro](#1-intro)
2. [Active pages](#2-active-pages)
3. [User interface](#3-user-interface)
4. [Table](#4-table)
5. [Chart](#5-chart)
6. [Statistics controls](#6-statistics-controls)
7. [Select controls](#7-select-controls)
8. [Copyright section](#8-copyright-section)
9. [Autocomplete](#9-autocomplete)
10. [Settings](#10-settings)

## 1 Intro

The userscript CurrentUploads provides a user interface (UI) that shows the uploads/approvals for users as well as various statistics.

## 2 Active pages

The UI is available only on the site map.

| Page              | URL path format         |
|:-----------------:|:------------------------|
| Site map          | `/static/site_map`      |
| User settings     | `/settings`             |

## 3 User interface

The UI is hidden until the "Uploads/Approvals" link underneath the **Reports** section is clicked.

[[/images/CurrentUploads/toggle_link.1.png|alt=Toggle link]]

After clicking that link, the UI will open underneath the site map.

[[/images/CurrentUploads/user_interface.1.png|alt=User interface]]

The UI shows the current user's uploads every time the user interface is opened in a table format.

The columns are the various periods available, which can be modified in the user settings.

The rows include the total uploads, as well as breaking it down by copyright.

The total uploads row is always first. The copyright rows are by default ordered by the daily column, using the user's uploads, from highest to lowest postcount.

## 4 Table

When the table is loading, there is an activity counter showing how many network requests are still waiting to complete.

### 4.1 Column controls

There are either one or two controls available in the table header.

### 4.1.1 Order controls

The order of the copyright rows can be changed by clicking the table headers.

[[/images/CurrentUploads/column_controls.1.png|alt=Column controls]]

There are four different orderings available:

- User uploads
  - high-to-low
  - low-to-high
- Site uploads
  - high-to-low
  - low-to-high

The text underneath the table on the right side indicates the current order being shown.

**Example:** *Copyrights ordered by user postcount; Day period; H -> L*

### 4.1.2 Period link

A table header that is a link and has an offset background can be clicked to load all of that user's uploads for that period.

When querying the uploads for that period, it provides the user with a counter showing how many pages are left, with each page being 100 posts.

**Note:** The statistics for the daily period will always be available.

### 4.2 Chart controls

The first row has cells which can be clicked, differentiated by the different color of those cells.

[[/images/CurrentUploads/chart_toggle_controls.1.png|alt=Chart toggle controls]]

Clicking these cells will show a [chart](#5-chart) for that period underneath the table.

### 4.3 Hover statistics

Cells with available statistics have a dotted underline underneath the post counts. Hovering these links will show a tooltip next to the post count.

[[/images/CurrentUploads/hover_statistics.1.png|alt=Hover statistics]]

To load the statistics for a column's cells, click the [period link](#412-period-link) for that column.

**Note:** Due to storage limitations, the **Year** and **All-time** periods only have hover statistics for the total uploads row.

## 5 Chart

This is an example of the chart that gets shown when the [chart controls](#42-chart-controls) are clicked.

[[/images/CurrentUploads/period_chart.1.png|alt=Period chart]]

A message will be displayed to the user if that period has not been loaded yet. Clicking the [period link](#412-period-link) will load the data for that period.

## 6 Statistics controls

There is a row of controls underneath the table that control the statistics for both the table and the chart.

[[/images/CurrentUploads/statistics_controls.1.png|alt=Statistics controls]]

The currently shown statistic will be bolded. Clicking any link will switch to that statistic. This selection is saved for the next time the UI is opened.

Once a new statistic is selected, the changes will be immediate for the [hover statistics](#43-hover-statistics) in the table.

The [chart](#5-chart) requires clicking the [chart control](#42-chart-controls) in the table again before the new selection is reflected.

## 7 Select controls

There are several select controls at the bottom of the user intereface.

[[/images/CurrentUploads/select_controls.1.png|alt=Select controls]]

### 7.1 Username input

The first is a text input which is used to select a user to query.

Once a user is added to that input, clicking the **Submit** button will reload the table with that selected user.

### 7.2 Override

The userscript by default only shows the table if there have been uploads for the selected user within the last 24 hours. If not, it will instead show a message indicating that there are not enough uploads. This default behavior can be overridden by clicking the **Override** input.

### 7.3 Approvals

The userscript by default only shows uploads and upload statistics. This can be switched to approvals by clicking the **Approvals** input.

### 7.4 Refresh

The **Refresh** button is used by the [copyright section](#8-copyright-section).

## 8 Copyright section

The copyright controls are by default hidden. Clicking the **<** to the left side of the **Copyright** word will open them up.

[[/images/CurrentUploads/copyright_controls.1.png|alt=Copyright controls]]

### 8.1 Copyrights counter

Unseen in the image above is a network counter. It shows up to the right side of the **Copyright** when visible, and indicates how many network requests are still waiting to complete.

### 8.2 Copyright periods

There are several periods controls above the copyrights. Clicking these will update the list of copyrights available.

**Note:** The **Weekly** and **Monthly** periods will require querying the network when first loaded.

### 8.2 Copyrights list

Below the period selection are the list of copyrights. The currently shown copyrights will be bolded. Clicking a copyright will change this selection.

Clicking the **Refresh** button in the [select controls](#74-refresh) will update the copyrights in the table.

**Note:** Refreshing a new copyright will require querying the network when first loaded.

### 8.4 Manual copyright controls

The **Manual** link will allow for copyrights to be manually added to the table.

[[/images/CurrentUploads/manual_copyright_controls.1.png|alt=Manual copyright controls]]

Entering a copyright and clicking **Add** will add that copyright the copyright selection.

Clicking the **Refresh** button in the [select controls](#74-refresh) will update the copyrights in the table.

**Note:** This does not change the currently selected copyrights from the [copyrights list](#82-copyrights-list).

## 9 Autocomplete

The username and manual tag inputs have an optional autocomplete available if the IndexedAutocomplete userscript is also present.

## 10 Settings

CurrentUploads has multiple settings which can be modified to alter the functionality of the userscript. These settings can be modified from Danbooru's settings page.

**Example:** https://danbooru.donmai.us/settings

Once on the page, the settings can be found at **Userscripts** >> **CurrentUploads** .

### 8.1 General settings

- **Script enabled:** Select which domains for the userscript to be active on. (default: all domains)
    - The userscript will always be active on the settings page regardless.

### 8.2 Display settings

- **Copyrights merge:** This will merge all implied copyrights into their base copyright.
- **Copyrights enabled:** Shows copyrights in the uploads table. Otherwise, only the total uploads will be shown.
- **Copyrights threshold:** The maximum number of copyrights to show in the uploads table. Entering 0 will disable this.
- **Postcount threshold:** The minimum postcount before showing a copyright. Entering 0 will disable this.
- **Periods shown:** The period columns to show in the table. *Daily* is unchangeable, and will always be available.