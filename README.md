# Connections table: sort + date filter redesign

Single file, no build: open `index.html` directly (it only loads Inter and Material Symbols from Google Fonts). All data is made up.

## What changed vs the live Connections page

| Live today | This prototype |
|---|---|
| Last Synced: neutral ⇅, then an arrow. Date Of Connection: calendar icon plus a bare arrow. First Sync and Sync Frequency: nothing. | One sort control, identical on Last Synced, Date Of Connection and First Sync. |
| Date filter is a calendar icon inside a column header. | Date filter is a toolbar chip next to Status, with a field picker (Connected / Last Synced / First Sync), presets and a range calendar. |
| "02nd December 2026, 12:21 PM" on one line, which forces the horizontal scroll. | "2 Dec 2026" with the time dimmed on a second line. |

## Sort control behaviour
- The whole header label is the button. Idle shows a faint up/down pair, hover darkens it, active turns the label blue and shows one arrow that rotates for ascending vs descending.
- First click is newest first, then it toggles. The tooltip always names the next action ("Sort oldest first"), because an arrow alone is ambiguous for dates.
- Rows with no date always sink to the bottom, in both directions.
- `aria-sort` is set on the active header.

## Filter panel (dates live inside it)
Mirrors the live Connections **Filter** button. Click **Filter** and only the category list opens. Click a category and a second dropdown opens beside it, level with that row (it slides up if it would pass the bottom of the window). Click the open category again, or Filter, to close. One **Apply** commits everything.
- Category list: Status, Integration Type, Sync Frequency, CSM, Category, then a **Dates** group with Date Of Connection, Last Synced and First Sync. The live "Tools" category is not modelled here.
- Non-date categories: checkboxes with Select All / Clear All and a count per option.
- Date categories: presets (Today … Last month) plus a range calendar. Click one day, then a second, to set a custom range. Future days are disabled.
- Each date field has its own range, so "Connected: Last 30 days" and "Last Synced: Last 7 days" can apply together. Different categories combine with AND; values inside one category combine with OR.
- Everything is staged until Apply. Escape or clicking away discards it. Clicking a table header leaves the panel open.
- Applied filters show as chips next to the button (click to edit, × to remove) and as a count on the button. Rows with no value in a filtered date field are excluded.
- Default is Status: Active, as on the live page.

To make another column sortable, add `sort:"<field>"` to its entry in `COLS` in `index.html`.
