# Front roll center predictor

A single-file web page (HTML, CSS and JavaScript; works offline) that predicts the front roll center of a
GM metric G-body race car after a ride-height change.

Live page: https://grobed.github.io/front-roll-center/

- Enter the measured suspension points once (defaults are measurements taken on the car in 2008).
- Enter a proposed LF and RF ride height (lower control-arm pivot to the floor) and, optionally, a wheel spacer change.
- The page holds the arm and spindle lengths fixed, solves each side's linkage with the tire on the floor, and
  shows the new roll center, instant centers, camber change, track and a drawing.

With no changes entered it reproduces the original 2008 spreadsheet result
(2.60″ right of centerline, 2.66″ below the floor).

## Saving

The data lives inside the page in a `<script type="application/json" id="doc-data">` block, so a saved
copy works like a document:

- **Save** writes the data into the page. In Chrome or Edge the first save asks where to save, and later saves
  overwrite that file. Other browsers download an updated copy.
- **Save As…** saves to a new file.
- **Import…** loads data from a `.json` export or another saved copy of the page.
- **Export JSON** downloads only the data.

Data you enter stays in your browser and your saved files; the page sends nothing anywhere.

## Background

[CONVERSATION.md](CONVERSATION.md) is a read-only snapshot of the conversation in which this tool was planned and built,
including the assumptions behind the calculation.
