# NATSR Unified

Chrome extension (Manifest V3) for **natsrunified.losscontrol360.com**. Same side
panel and workflows as the NSR extension: AI review of a survey's form with an
Accept / Reject queue, knowledge-base saves, AI photo descriptions with AI Sort,
and one button that syncs a whole survey.

Engineering notes: [CONTEXT.md](CONTEXT.md).

## Install

1. `chrome://extensions` → turn on **Developer mode**.
2. **Load unpacked** → pick this `NATSRUnified` folder.
3. Reload any NatsrUnified tabs that were already open.
4. Click the toolbar icon to open the side panel.

## Supported surveys

Any survey type and any form works. There is no survey-type, form-name or
section check: a page with an open form runs the standard verify flow, and
General Information saves the address. "Orarius Underwriting Exterior" keeps
its special handling (inspection comments saved first, then the questions).
"Unsupported page" now only appears when a page has no form open.

| Page | Button | What it does |
|---|---|---|
| General Information | Sync and Verify with AI | Order photos, the survey address, and the Orarius form when the survey has one |
| Orarius Underwriting Exterior | Sync and Verify with AI | Saves the inspection comments to the knowledge base, then sends the questions for AI review |
| Order/Edit Photos panel (ORDER button, any page) | Display Description | Sends the photos for AI descriptions; then AI Sort / Original |

## Sync and Verify with AI on General Information

Nothing runs by itself. Press **Sync and Verify with AI** on General
Information and, in background tabs beside yours, it does:

1. **Order Photos** - opens the Order/Edit Photos panel in a background tab,
   gets AI descriptions for every photo, closes the tab. Nothing is saved.
2. **General Information** - saves the address.
3. **Orarius Underwriting Exterior** (only if the survey has that form) - saves
   the inspection comments, then gets the AI answers for the questions.

The progress ring, title and subtitle follow the work: the photo downloads,
then the backend wait, then each form step. When it is done the **Results**
block offers:

- **Answers** takes the survey tab to the form; the review queue appears at
  once.
- **Order Photos** opens the Order/Edit Photos panel on the page you are on;
  **AI Sort** is ready.
- **View photos ↗** opens every photo with the AI's notes in a separate window.

Closing the side panel stops a run. Press the button again to re-run the survey.

## Address

Every page of a survey with an address shows it with **Copy**, **Google** and
**Maps**. Maps opens the platform's own map coordinates when it has them.

## Nothing is written without a click

The extension never saves the survey. Answers reach the form only when you
press Accept, and photo labels / order only change in the open Order/Edit Photos
panel when you use AI Sort - you still press the platform's own save buttons.