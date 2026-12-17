# NATSR Unified Extension: change log

Major changes only.

**Testing status:** none of this has been loaded in Chrome or run against the
live backend. It was checked for syntax, with small Node scripts using stubs.

---

## 1. Supported survey types, any form on them

Before, only two survey types ("Exterior Homeowner New Business" and "Renewal
Request") worked, and a form also had to match a known title and section
headings. Now:

- The supported survey types are the keys of the backend's question-answering
  registry (16 types, from WKFC Property Standard to Exterior Homeowner New
  Business). Any other survey type, or a blank one, shows "Unsupported page".
- The page's type is matched to a key when it equals it or starts with it
  (capitals and spacing ignored), so "Abbreviated: Non-Hab Prop" and
  "Hab Package - Exterior - Virtual" are supported. The backend is sent the
  registry name ("Abbreviated: Non-Hab"), which fixes its
  "Unknown survey_type" error.
- On a supported survey type, any open form runs the standard verify flow. The
  title and section-heading checks are gone. "Orarius Underwriting Exterior"
  keeps its special handling, and so does any form with an "Inspection
  comments" field (saved to `/knowledge` first, then the questions verified).
- General Information and Order Photos follow the same survey-type check.
- Changed in `common/forms.js`, `content/content.js`, `sidepanel/sidepanel.js`,
  `background/background.js` and the README.

## 2. Fix for lowercase survey URLs

The whole-survey run (then called autopilot) stayed on "Waiting" because the
survey URL is `/inspection/<id>` in lowercase, and the code only matched
`/Inspection/`. The survey ID came back empty, so the run never started.

- The ID matching is now case-insensitive (`common/forms.js`, `viewer/viewer.js`).
- `manifest.json` now matches both `/Inspection/*` and `/inspection/*`.

## 3. The Orarius step only for the Orarius form

The whole-survey sync's third step appears only when the survey has an "Orarius
Underwriting Exterior" form, and is labelled with that name. Before a run it
shows only if the open page is an Orarius form. After a run it stays only if the
survey has the Orarius link. The Answers button is hidden when there is no such
step.

## 4. "Sync and Verify with AI" replaces autopilot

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
- **On/off switch.** Everything for Sync and Verify with AI (mode strip, Status
  and Sync card, review queue, Order Photos, Quick links, whole-survey run) is
  wrapped in `#sync-ai-wrapper` in `sidepanel/sidepanel.html` and switched by one
  constant, `SYNC_AI_ENABLED`, in `sidepanel/sidepanel.js`. It is set to `false`
  in this build. Setting it to `true` brings the old behaviour back unchanged,
  because the original detection code is kept as `renderDetectionWithSync()`.
  Three places in `sidepanel.js` check the switch: `renderDetection()`, the
  `PAGE_DETECTED` handler (`onAutopilotDetection()`) and `renderAutopilot()`.

## 5. Progress ring follows the sync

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

## 6. Price quote in the side panel

- General Information pages for CrossCover surveys show a "Price quote" block
  with a "Get quote" button. The quote is fetched on click, because each one runs
  a live address search (up to about a minute).
- Price quotes are only for CrossCover. The block is shown only when the
  Customer is CrossCover, and the background worker also refuses any other
  customer without calling the pricing API.
- The panel sends the Customer, Inspection Type Category, Survey Type and
  Address read from the page, plus the address's latitude and longitude as
  numbers. If the page has no coordinates, they are left out of the request.
  Changing the coordinates clears a quote already on screen.
- A result with `status: ok` shows the total, base price, restaurants at $75 each,
  and the $500 cap if applied. Any other result shows "Needs manual review"
  with the API's notes. The quote number is not shown.
- A status badge shows what the pricing API decided: OK, NEEDS REVIEW or NOT
  FOUND, with a line saying why (rate-sheet conflict, restaurant check unclear,
  or restaurant check confidence not high). A total from a review result is
  marked "not final".
- Under the result, every business the address lookup found is listed (for
  example "Wendy's (fast food restaurant)"), so the restaurant count can be
  checked. Nothing is listed when the lookup found none.
- The extension calls `/lms/pricing/price-quote` on the backend directly, with
  no key in the extension. This works once the backend owner removes the key
  requirement on that route, which they are doing.
- Changed in `content/generalinfo.js`, `content/content.js`, `background/background.js`,
  `sidepanel/sidepanel.html`, `sidepanel/sidepanel.css` and `sidepanel/sidepanel.js`.
- Price quote now shows up to four property photos (Street View left, centre and right,
  or one satellite image) with a label and   date under each. Photos that fail to load are hidden.
- Price quote photos open in a popup in the middle of the survey page, with a count, previous/next and a close button.
- New photo viewer design: dark blurred backdrop and a rounded card, title bar
  with the photo label and the date as a tag, round previous/next arrows over
  the photo, and a thumbnail strip with the "1 / 3" count underneath. On a phone
  width window the card fills the screen.
- Zoom in the viewer, up to 600% and centred on the pointer: mouse wheel, the
  zoom in/out buttons, the `+` and `-` keys, double-click (250% and back), and
  two-finger pinch. A zoomed photo can be dragged. The reset button or `0` returns
  to 100%, and moving to another photo resets the zoom.
- Changed in `sidepanel/sidepanel.js` (`showPricePhotoPopup()`).
- Price quote now works for every customer, not only CrossCover. The Price quote block shows on General Information for any survey, and the pricing API says "no price set up" for customers it does not price.
Price quote display follows the pricing API guide of 16 Dec 2026:
- Status badge: OK, NEEDS REVIEW or NO PRICE SET UP.
- "No price" plus the API's notes when there is no total.
- Breakdown line: base price, restaurants (when they were checked, including 0) and the Wind Form with its distance from 
  the coast. Totals that need review are marked "estimate".
- The business list shows only when the restaurant check used Google or a web search.
- Up to four property photos; four sit in a 2 x 2 grid.

## 7. Quick links to the survey's other pages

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

## 8. General Information page only

The extension now works only on the General Information page: the detection
card, the survey type, the address (copy, Google, Maps) and the price quote.

- The detection card reads "General Information" with a SUPPORTED badge on that
  page. On any other page of the survey it reads "Open the General Information
  page" with NOT SUPPORTED, and the survey type, address and price quote are
  hidden.
- Sync and Verify with AI is switched off (see section 4), so form pages, Order
  Photos and Quick links no longer show.
- Changed in `sidepanel/sidepanel.js` (`renderDetectionGeneralInfo()`) and
  `sidepanel/sidepanel.html`.

---

## Notes

- Not changed: the whole-survey sync can only be started from General
  Information, cleanup of old survey-type code, the hard-coded "v 4.2.0" footer,
  and `CONTEXT.md`, which still describes the old two-form scope and autopilot.