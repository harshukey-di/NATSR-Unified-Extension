# NATSR Unified Extension: change log

Major changes only.

**Testing status:** none of this has been loaded in Chrome or run against the
live backend. It was checked for syntax, with small Node scripts using stubs.

---

## 1. Any form and any survey type

Before, only two survey types ("Exterior Homeowner New Business" and "Renewal
Request") and forms matching a known title and section headings were accepted.

- The survey-type check is gone: every survey type is accepted, including a blank
  one. The type is still read and sent to the backend.
- Form matching no longer needs a known title or section headings. Any open form
  runs the standard verify flow, where every visible question goes to
  `/verify-direct`.
- "Orarius Underwriting Exterior" keeps its special handling.
- General Information works for every survey type.
- "Unsupported page" now appears only when no form is open.
- Changed in `common/forms.js`, `sidepanel/sidepanel.js` and the README.

## 2. Fix for lowercase survey URLs

The whole-survey run (then called autopilot) stayed on "Waiting" because the
survey URL is `/inspection/<id>` in lowercase, and the code only matched
`/Inspection/`. The survey ID came back empty, so the run never started.

- The ID matching is now case-insensitive (`common/forms.js`, `viewer/viewer.js`).
- `manifest.json` now matches both `/Inspection/*` and `/inspection/*`.

## 3. Inspection comments saved first on any form

A form with a question labelled "Inspection comments…" now saves it to
`/knowledge` first and then verifies the remaining questions, the same as
Orarius. Forms without that question run plain verify. The label is set in
`DEFAULT_COVER_FIELDS` in `common/forms.js`.

## 4. The Orarius step only for the Orarius form

The whole-survey sync's third step appears only when the survey has an "Orarius
Underwriting Exterior" form, and is labelled with that name. Before a run it
shows only if the open page is an Orarius form. After a run it stays only if the
survey has the Orarius link. The Answers button is hidden when there is no such
step.

## 5. "Sync and Verify with AI" replaces autopilot

- On General Information, the main button (earlier "Save to SmartFill", then
  "Run autopilot") is now **Sync and Verify with AI**. One click does what
  autopilot did, in background tabs: order photos, the survey address (saved to
  SmartFill), and the Orarius form when the survey has one. The button shows
  "Syncing…" and is disabled while it works.
- On form pages the button has the same name and the same behaviour as before.
  The label now reads "and" instead of "&".
- Autopilot is removed. Nothing starts by itself when a survey opens. The
  autopilot card (step list, "Run again"), the Config switch "Start autopilot
  automatically" and every "autopilot" label in the panel, activity log, photo
  viewer message and README are gone.
- The **Quick links** (Order Photos, Answers, View photos) stay on every survey
  page where the card used to be. Each link is greyed out until the sync has
  produced what it opens. They are the only way to jump to the saved review
  queue and to open the photo viewer window. If a sync finds no Orarius form on
  the survey, the Answers link is hidden.
- Code and saved-data names still use "autopilot" internally, so results already
  saved keep loading.
- Changed in `sidepanel/sidepanel.js`, `sidepanel/sidepanel.html`,
  `viewer/viewer.js` and the README.

## 6. Progress ring follows the sync

The ring, title and subtitle on the Status card follow the actual work of a
General Information sync, not a fixed animation.

- Each step has a weight: photos count most, then the Orarius form, then General
  Information.
- The photo step moves with the download count ("Fetching images… 6 / 12"). Form
  steps move with the progress the worker reports. The subtitle names the
  current step and what it is doing.
- During the single long wait on the backend after the photo upload, the ring
  drifts forward slowly (up to about 90% of that step) so it does not look
  frozen. Those in-between percentages are estimates.
- The ring never moves backwards, and reaches 100% at the end, with "Sync
  complete" or "Finished with N failed step(s)".
- Switching pages during a run no longer blanks the ring, and a finished result
  is cleared if you are on a different page.
- Changed in `sidepanel/sidepanel.js` and `sidepanel/sidepanel.html`.

## 7. CrossCover price quote in the side panel

- General Information pages for CrossCover surveys show a "Price quote" block
  with a "Get quote" button. The quote is fetched on click, because each one runs
  a live address search (up to about a minute).
- The panel sends the Customer, Inspection Type Category, Survey Type and
  Address read from the page, plus the address's latitude and longitude as
  numbers. If the page has no coordinates, they are left out of the request.
  Changing the coordinates clears a quote already on screen.
- A result with `status: ok` shows the total, base price, restaurants at $75 each,
  and the $500 cap if applied. Any other result shows "Needs manual review"
  with the API's notes. The quote number is not shown.
- The extension calls `/lms/pricing/price-quote` on the backend directly, with
  no key in the extension. This works once the backend owner removes the key
  requirement on that route, which they are doing.
- Changed in `content/generalinfo.js`, `content/content.js`, `background/background.js`,
  `sidepanel/sidepanel.html`, `sidepanel/sidepanel.css` and `sidepanel/sidepanel.js`.

## 8. Quick links to the survey's other pages

The Quick links block on the Home tab now has a row of page links above Order
Photos and Answers:

- **General Information**, **CrossCover Cover**, **CrossCover: Core** and
  **NSR: Wind / Hail Supplement**, in two columns. One click takes the survey
  tab to that page.
- The links are found from the survey's own left-hand form list (capitals and
  spacing ignored), so a survey that does not have a page does not show that
  link. "CrossCover Pricing" is not included.
- The page you are on shows a tick, and a click on it says you are already
  there. While a page loads the button reads "Opening…".
- The list is read once per survey, and again on the next detection if the page
  was not ready.
- Changed in `content/content.js`, `sidepanel/sidepanel.js`,
  `sidepanel/sidepanel.html` and `sidepanel/sidepanel.css`.

---

## Notes

- Not changed: the whole-survey sync can only be started from General
  Information, cleanup of old survey-type code, the hard-coded "v 4.2.0" footer,
  and `CONTEXT.md`, which still describes the old two-form scope and autopilot.