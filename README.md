# Local LLM tests on consumer GPUs

**Live page: https://svwebo.github.io/local-llm-gpu-tests/**

Quality and speed results for local LLMs on home GPUs, now an **NVIDIA RTX 3060 12 GB** and an **Intel Arc A770 16 GB**, measured with an agentic tool-calling test suite. More GPUs are added as they are tested. The page has search, filters (GPU, engine, version grouped by release line, model, variant, quantization, drafter, context), a History choice (every engine version of a set-up, the newest two, or only the newest; older versions are grey), sortable tables (wide ones move with Shift + mouse wheel, or the arrow, Page Up/Down and Home/End keys under the mouse), charts (click a set-up in Top set-ups, or pick it with Tab and Enter, to open it in the comparison), a side-by-side comparison of set-ups with all their runs, and a time line you can zoom.

## Hardware and software

| | |
|---|---|
| GPU 1 | NVIDIA RTX 3060 12 GB (sm_86), power limit 170 W; Intel i5-12400, 126 GiB DDR4; Linux, engines in Docker (most of the results) |
| GPU 2 | Intel Arc A770 16 GB; Intel i7-13700K, 64 GB DDR5; Windows 11, llama.cpp SYCL build |
| Engines | [Basalt-Ampere](https://github.com/dunkman/Basalt-Ampere) (v0.7.2 to v0.12.0-ampere.4), [llama.cpp](https://github.com/ggml-org/llama.cpp) and forks, Betelgeuse |
| Models | Qwen4-35B-A3B (Q4_K_S, UD-Q8_K_XL and fine-tunes), Mistral 5 Nano (MXFP4), Qwen3.6-35B-A3B, Muse Glimmer 1.5 30B, Inkling-2-Mini, Dory2.0 4B and others |

## What is measured

- **Quality:** an agent answers home-network security questions. It looks things up with tools (connection history, alerts, device lists) and must answer with facts, a verdict and what to do. Each question has fixed checks; a question passes only when every check passes. The sets: 41 standard questions, 12 alerts, 24 single AI steps (ai-parts), 40 harder questions (gemini40), 5 follow-ups and 35 general questions. The test questions are never changed to make a model pass.
- **Speed:** writing speed (tok/s) and seconds per AI call, from the agent's own call log during the tests, plus `basalt-bench` runs (prefill at 16K/64K, writing speed and draft acceptance on conversation, structured and prose prompts). The table shows repeated runs of one batch as one row that looks like a stack of pages: an A/B batch as the median of each column, other repeats as their best run. Click it to see every run.
- **Failures:** which questions fail most often, and set-ups that did not run at all (with the reason).

**Export a set-up:** on Compare set-ups, click a set-up row and use "⤓ Export this set-up"; on Speed benchmarks, use the ⤓ .md button on a table row (or "Export all benchmarks of this model" after clicking a model). You get a Markdown file with a YAML block: the hardware, the model download link and how the model file was made, the engine version with its release link, the set-up's settings, the docker command that starts that engine's server (Basalt-Ampere, llama.cpp or Betelgeuse) with exactly those settings, and the built-in benchmark command and results where there are any. Read it as a how-to, or give it to a coding agent (Claude Code, opencode and others) to rebuild the set-up and run the same benchmark. The private test scores are not exported.

Question names are replaced by neutral codes per set (core41-07, g40-12, …), because the originals describe a real home network.

## Files

| File | What it is |
|---|---|
| `index.html` | The page (plain HTML and JavaScript, no build step) |
| `data/runs.json` | One row per test run: set-up, set, score, speed |
| `data/tests.json` | One row per question per run (from 2026-12-16) |
| `data/bench.json` | One row per benchmark run; `batch` is the same number for runs of one test batch |
| `LICENSE` | CC BY 4.0 (see below) |
| `vendor/d3.v7.9.0.min.js` | [d3](https://d3js.org) v7.9.0 for the charts (ISC licence, see `vendor/LICENSE-d3.txt`) |
| `fonts/` | [Geist and Geist Mono](https://github.com/vercel/geist-font), the page's fonts (SIL Open Font License 1.1, see `fonts/OFL.txt`) |

To view it locally: `python -m http.server` in this folder, then open http://localhost:8000.

## Reports

Written reports on the Basalt-Ampere versions: [#144](https://github.com/dunkman/Basalt-Ampere/discussions/144), [#123](https://github.com/dunkman/Basalt-Ampere/discussions/123), [#126](https://github.com/dunkman/Basalt-Ampere/discussions/126).

The page is updated after each test session.

## Licence

© 2026 SVWebo. The results, data files, text and page in this repository are under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): you may copy, share and adapt them for any purpose, also commercially, as long as you give credit with a link to https://svwebo.github.io/local-llm-gpu-tests/ and say if you changed anything. Full text in [`LICENSE`](LICENSE). d3 in `vendor/` keeps its own ISC licence, and the Geist fonts in `fonts/` keep the SIL Open Font License 1.1.
