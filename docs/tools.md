# Tools

Generated from the live `tools/list` of https://www.occavia.com/api/mcp on 2026-12-16. All tools are read-only (`readOnlyHint: true`, `destructiveHint: false`).

## `create_wedding_seating_plan`

**Create a wedding seating plan**

Use this when the user wants a seating chart or table plan for a wedding or reception: seat a list of guests at tables, decide how many tables are needed, keep families, couples or friends together, keep certain guests apart, or see the reception floor plan. It seats everyone automatically and opens an interactive plan where the user can drag guests between tables, add or resize tables, and switch to a tilted room view. Also use it to change a plan made earlier in the conversation (move, swap, add, remove or rename guests, or change the tables): call it again with the full guest list, the change, and `assignments` for every guest who should stay where they are. If the user gives a number of guests but no names, call it straight away with placeholder names ("Guest 1", "Guest 2", ...) and say they can paste the real names later; if they give neither names nor a number, ask for one of them. Do not use it for venue search, for a ceremony order of service, or for classroom, office or restaurant seating. Never invent real-looking guest names.

| Input | Type | Required | Description |
|---|---|---|---|
| `guests` | array of object | yes | Every invited guest or party. If the user gave only a number, pass placeholder names such as "Guest 1" and say so. |
| `table_style` | string (round, long, mixed) |  | Round tables of 8 (default), long banquet tables of 12, or a mix. Ignored when `tables` is given. |
| `table_count` | integer |  | How many guest tables, when the user said so ("15 tables"). |
| `seats_per_table` | integer |  | Chairs at each table, when the user said so ("tables of 10"). |
| `tables` | array of object |  | An exact list of tables, when the user described them one by one. Overrides table_count and seats_per_table. |
| `keep_together` | array of array |  | Sets of guest names that must share a table, for example [["Maria Rossi","Luca Rossi"]]. |
| `keep_apart` | array of array |  | Sets of guest names that must not share a table. |
| `assignments` | array of object |  | Guests the user has already placed. They are seated first and auto-seat never moves them. |
| `auto_seat` | boolean |  | Default true. Pass false to lay out the tables and leave every guest unseated. |

## `calculate_wedding_budget`

**Split a wedding budget**

Use this when the user asks how to divide a wedding (or birthday party) budget: how much to spend on the venue, catering, photography, flowers, attire, music and the rest, or what a total budget means per guest. Returns a recommended split by category that adds up exactly to the total. Do not use it for real vendor prices or quotes, for tracking payments already made, for currency conversion, or for budgets that are not for a wedding or birthday party.

| Input | Type | Required | Description |
|---|---|---|---|
| `total_budget` | number | yes | The whole budget in whole currency units, for example 20000. |
| `currency` | string |  | ISO 4217 code of the currency the user is using, for example USD, EUR, GBP, GEL, TRY, AED. Default USD. |
| `guests` | integer |  | Guest count, to show the cost per guest. |
| `occasion` | string (wedding, birthday) |  | wedding (default) or birthday. |

## `create_wedding_checklist`

**Create a wedding checklist**

Use this when the user wants a wedding planning checklist, a to-do list or a month-by-month planning timeline, asks what to do next for their wedding, what should already be done by now, or what is left in the final weeks. Returns 40 tasks in 8 stages from 12+ months before to the wedding day; with a wedding date it marks the stage the couple is in now (the date is optional: without it the full list is returned). Pass `completed_task_ids` to tick tasks the user says are done. Do not use it for a day-of minute-by-minute schedule, for vendor recommendations, or for non-wedding events.

| Input | Type | Required | Description |
|---|---|---|---|
| `wedding_date` | string |  | The wedding date, as YYYY-MM-DD (for example 2027-06-19). |
| `today` | string |  | Today's date where the user is, as YYYY-MM-DD. Pass it when you know it; otherwise the server's date is used. |
| `completed_task_ids` | array of string |  | Ids of tasks already done, taken from an earlier result of this tool (for example "venue", "photographer"). |

## `plan_wedding_invitation_timeline`

**Plan when to send wedding invitations**

Use this when the user asks when to send save-the-dates or wedding invitations, when the RSVP deadline should be, or when to send final details to guests. Returns the exact calendar date for each of the four steps, counted back from the wedding date. Do not use it for the full planning checklist (use create_wedding_checklist), for invitation wording or design, or for events other than weddings.

| Input | Type | Required | Description |
|---|---|---|---|
| `wedding_date` | string | yes | The wedding date, as YYYY-MM-DD (for example 2027-06-19). |
| `today` | string |  | Today's date where the user is, as YYYY-MM-DD. Pass it when you know it; otherwise the server's date is used. |

## `get_wedding_countdown`

**Count down to the wedding**

Use this when the user asks how many days, weeks or months are left until their wedding date, or wants a live countdown to it. Do not use it for general date arithmetic that has nothing to do with a wedding or event date.

| Input | Type | Required | Description |
|---|---|---|---|
| `wedding_date` | string | yes | The wedding date, as YYYY-MM-DD (for example 2027-06-19). |
| `today` | string |  | Today's date where the user is, as YYYY-MM-DD. Pass it when you know it; otherwise the server's date is used. |

## `create_wedding_qr_code`

**Create a QR code**

Use this when the user wants a QR code for a wedding or event: for an invitation or wedding website link, an RSVP page, a photo-sharing link, a playlist or a map location, to print on invitations, signs or table cards. Returns a scannable QR code image. Do not use it to read or scan an existing QR code, for payment or Wi-Fi QR formats, or for links the user has not given.

| Input | Type | Required | Description |
|---|---|---|---|
| `content` | string | yes | The link or short text to encode, exactly as the user gave it. |
| `caption` | string |  | A short line shown under the code, for example "Scan to RSVP". |
