# local-llm-gpu-tests: review instructions for Copilot

A public results page for local LLM tests on home GPUs: `index.html` (plain HTML and JavaScript, no build step, d3 from
`vendor/`) reads `data/runs.json`, `data/tests.json` and `data/bench.json` and shows tables, charts, filters, a comparison
of set-ups and Markdown exports. Published with GitHub Pages; data under CC BY 4.0.

Review in English. Flag these as high severity:

## Privacy
- Anything from the tester's home network in data, page or text: real question names, IP addresses, host or device names,
  people, places, e-mail addresses. Test questions appear only as neutral codes per set (core41-07, g40-12, ...).
- Private test scores or question texts in the Markdown export; the export holds hardware, model, engine, settings,
  start command and benchmark results only.
- Secrets or tokens of any kind.

## Data and page correctness
- A change to the data format that the page does not handle, or a field the page reads that some rows lack (old rows
  must keep working: filter, sort, chart and export them).
- Numbers shown with the wrong unit or rounding (tok/s, seconds per call, prefill at 16K/64K, accept %, draft length),
  or a mean, change % or range computed from already rounded values.
- Engine versions always written in full (for example `v0.11.0-ampere.4`), never "old" or "new" engine or a short form.
- Every engine set-up keeps its config download / start command; a new engine or version needs one.
- Filters, sorting, the comparison and the time line must still work together after the change (a filter that empties a
  chart or a table must say so, not show a blank area).
- JavaScript errors in the console, or code that fails when a JSON file is missing or empty.

## Layout
- The page uses the full width; check layouts at about 2500 px and about 1000 px wide, light and dark.
- Clickable buttons have colour: the main action filled with the accent colour, other buttons with an accent outline.
- Controls must not jump around when other controls change.

## Licence and credits
- Keep the CC BY 4.0 notice and the credit link in README and page; d3 keeps its ISC licence in `vendor/`.
- A vendored library is pinned to a version in its file name and has its licence file next to it.

## Conventions
- README describes every page feature and file; a new feature or data file updates README in the same PR.
- Code comments give the general reason, never a version tag or a history note.
- When a PR fixes a pattern in one place, check whether the same pattern exists elsewhere and point it out.

Keep comments short and concrete; skip pure style nits that do not affect behaviour or readability.
