01. [Intro](#1-intro)
02. [Active pages](#2-active-pages)
03. [Background events](#3-background-events)
04. [Navigation Controls](#4-navigation-controls)
05. [Subscribe controls](#5-subscribe-controls)
06. [Events UI](#6-events-ui)
07. [Home Page](#7-home-page)
08. [Event Page](#8-event-page)
09. [Error page](#9-error-page)
10. [Settings](#10-settings)

## 1 Intro

The userscript EventListener checks for events based on varying filter criteria, with a user interface (UI) for displaying found events to the user.

## 2 Active pages

The script is active on all pages.

## 3 Background events

At each page load, the userscript may check for new events depending upon the event timeout for enabled events. The UI on each open Danbooru tab will be updated when this happens. The user may also be notified if there are any new events depending on user settings.

## 4 Navigation Controls

The userscript places an `Events(##)` link in the top navigation bar. When there are new events, it will be colored red. Clicking this link will open the [events UI](#6-events-ui).

## 5 Subscribe controls

[[/images/EventListener/navigation_bar.1.png|alt=navigation bar]]

If the page can be subscribed, the userscript displays `Subscribe [hide/show]` in the secondary navigation bar. It allows the subscription links for the page to be shown/hidden.

The subscription links are placed beneath the subnavigation bar. All available enabled events for that item will be shown. Orange indicates unsubscribed. Green indicates subscribed.

On the post and user pages, if there is more than one enabled event for that item, then an **All** link is added which will subscribe/unsubscibe from all events. If both notes and artist commentaries are enabled, then a **Translations** link is added which subsribes/unsubscribes from both.

## 6. Events UI

[[/images/EventListener/event_tabs.1.png|alt=event tabs]]

The userscript's main UI for displaying event status and events to the user. When there are new events, the tab for that event type will be highlighted green. Clicking the **Close** tab will return back to Danbooru.

## 7 Home Page

[[/images/EventListener/home_page.1.png|alt=home page]]

Includes a section for each enabled event. When there are new events ,the heading for that event type will be highlighted green.

Each section includes the following information.

- **New:** The number of new events.
- **Available:** The number of all found events.

Each section has one or two subsections with the following information, depending on if an event is both a subscribe type and post query type.

- **Last found:** The time of the last found event.
- **Last seen:** The time of the most recent item seen from Danbooru.
- **Last checked:** The time when the last check occurred.
- **Next check:** The time when the next check will occur.
- **Pages left:** Indicates whether there are more pages left to check. Also used as a counter when checked manually via the check controls.

Each subsection will have the following controls.

- **Check more:** Checks the same amount of pages as a normal check. Normally takes only a few seconds.
- **Check all:** Checks all pages until there are no more pages left to check.
- **Reset**: Skips all pages and sets the event position to the most recent on Dabooru.
- **Refresh**: Reloads all of the time values.

## 8 Event Page

When visiting an event page, it'll load the first 20 events, ordered by the most recent. New events that that get loaded are marked as seen, and the **New** count gets updated on the home page. If there are no more new events, then the new event highlights on the home page and event tab are removed.

### 8.1 Header

[[/images/EventListener/event_controls.1.png|alt=event controls]]

Shows the current page information at the top, along with a paginator which can be used to change pages if there are more than 20 events.

Below that are two sets of controls.

The first are **Select** controls which can be used to mass update all of the checkboxes on the page.

- **all**: Selects all checkboxes.
- **none**: Unselects all checkboxes.
- **invert**: Inverts the selection of all checkboxes.

The second are **Mark Read** controls which can be used to remove found events.

- **selected**: Removes all selected events.
- **page**: Remoes all events on the current page. Only shown if there are more than 20 events.
- **all**: Removes all events across all pages.

### 8.2 Body

[[/images/EventListener/event_items.1.png|alt=event items]]

Contains a table of each item for the current page, with the inclusion of an additional two columns at the left.

The first column is a checkbox, which can be used to individually mark items as read. New items will be highlighted green.

The second column is the find source, showing which filters found the event.

Some event types have additional links, which can be used to show more information about that event.

- **dmail:** Shows the full dmail.
- **forum:** Shows the full forum post.
- **wiki:** Shows the wiki diff.
- **pool:**
    - **diff:**: Shows the pool diff.
    - **posts:** Shows the added/removed posts.

## 9 Error page

If there is an error loading the events from Danbooru, then an error page is displayed which gives the user a few options.

- page link: Opens a new tab showing the items from the current page as they appear on Danbooru. Left-clicking will mark all events as seen.
- reload page: Will try reloading the page.
- mark page: Removes all events from the current page.

## 10 Settings

EventListener has multiple settings which can be modified to alter the functionality and look of the userscript. These settings can be modified from Danbooru's settings page.

**Example:** https://danbooru.donmai.us/settings

Once on the page, the settings can be found at **Userscript Menus** >> **EventListener** .

### 10.1 General settings

- **Script enabled:** Select which domains for the userscript to be active on. (default: all domains)
    - The userscript will always be active on the settings page regardless.

### 10.2 Display settings

- **Display event notice:** Whether to show a popup notice to the user when new events are found. (default: true)
- **Events order:** The order of how events get rendered on the home page and in the events tab.

### 10.3 Network settings

- **Recheck interval:** How often to check for new events. (# of minutes, default: 60, min: 5)
    - Each event type and source keeps track of it's own interval.

### 10.4 Filter settings

- **Filter user events:** Filters out events created by the user.
- **Filter untranslated commentary:** Filters out artist commentaries without translated sections.
- **Filter autofeedback:** Filters out feedback created automatically by Danbooru.
- **Filter BUR edits:** Filters out post edits created by DanbooruBot.
- **Filter autobans:** Filters out bans created by DanbooruBot.
- **Filter post edits:** A list of tags. Filters out post edits if one of the tags is added/removed from a post. (space-separated)
- **Filter users:** Filter out all events created by this list of users. (user ID, comma-separated)

### 10.5 Subscribe event settings

Settings that affect the the subscribe type source, where subscriptions are item-based.

- **Subscribe events enabled:** List of events that can be subscribed. (default: comment, note, commentary, forum)
    - Will add subscribe links to the page of all subscribable items.
- **Show creator events:** Will autosubscribe all uploads of the user. Will also subscribe all forum topics where the user is the original poster. (default: false)
- **Show parent events:** Will include post edit events that parent subscribed items. Requires an additional network call. (default: false)

**Note:** At least one item must be subscribed for each subscribed type, or else that type will be considered disabled. Setting **show creator events** bypasses this.

### 10.6 User event settings

Settings that affect the the subscribe type source, where subscriptions are user-based.

- **User events enabled:** List of events that can be subscribed. (default: none)
    - Will add subscribe links to the page of all users.

**Note:** Having a user subscribed for an event type bypasses the need to subscribe to an item.

### 10.7 Post query event settings

Settings that affect the the post query type source. Unless noted otherwise, all queries use the same tags format as used for post queries.

- **Post query events enabled:** List of events that can be subscribed. (default: none)
- **Comment query:** Post query string.
- **Note query:** Post query string.
- **Commentary query:** Post query string.
- **Approval query:** Post query string.
- **Flag query:** Post query string.
- **Appeal query:** Post query string.
- **Edit query:**
    - Tags prepended with a "+" adds a search using `added_tags_include_any`.
    - Tags prepended with a "-" adds a search using `removed_tags_include_any`.
    - Tags prepended with a "~" adds a search using `any_changed_tags`.
    - Non-prepended tags adds a search using `all_changed_tags`.

**Note:** If the corresponding query setting is blank, then all events of a subscribed event will be shown.

### 10.8 Other event settings

Settings that affect the the other type source.

- **Other events enabled:** List of events that can be subscribed. (default: dmail)
- **Subscribed mod actions:** List of mod action categories that can be subscribed. (default: none)
    - Only affects things if the mod action event is subscribed.
