---
name: "slide-study-notes"
description: "Turn lecture slides (PDF/PPTX) into a bilingual (繁中＋English terms) study-notes web artifact with original slide images, plain-language explanations and worked examples."
---

# Slide Study Notes

Build and keep growing one study-notes web page (a hand-built HTML artifact) from lecture slides the user provides. Each covered slide gets its original image plus an explanation in Traditional Chinese with English terms, plain-language analogies and worked numbers.

## Defaults (unless the user says otherwise)

- Language: Traditional Chinese (繁體中文). Every technical term appears as 中文（English）on first use in a section, e.g. 詞頻飽和（Term Frequency Saturation）、長度正規化（Document Length Normalization）、邊際化（marginalization）. Spell out acronyms with their full name and origin (e.g. BM25 = Okapi Best Matching 25; TF-IDF = Term Frequency × Inverse Document Frequency).
- Output: ONE self-contained HTML page published as an artifact, plus slide images as separate files in a `figs/` folder. Not a Docs artifact, not a .md file.
- Look: Claude-site palette. Ivory ground #faf9f5, oat panels #f0eee6, ink #141413, clay accent #c96442 (dark: #262624 ground, #faf9f5 ink, #d97757 accent). Headings Source Serif 4 / Noto Serif TC; body Inter / Noto Sans TC. Slide images sit in a white framed `figure.slide` so they read in dark mode.
- Width: content column `.wrap{max-width:1040px}` (not 900px) — the user finds the wider page easier to read.
- Slides one per row, always: every `figure.slide` takes the full content width. Never place slide images side by side (no two-column grid, no `.pair`/`.two` around figures) — side-by-side slides are too small to read. Two related slides = two figures stacked one after the other.

## Workflow

### 1. Read the slides

- Slides already visible in context (pasted text/images) need no re-reading. For a PDF: `pdftotext -f N -l N -layout` for text, `pdftoppm -f N -l N -r 110 -png` to render pages, and Read the PNG to actually look at diagrams/charts before explaining them.
- Page numbers: the PDF page number and the number printed on the slide can differ (e.g. printed = PDF + 1 from some page on). Build the map once (`pdftotext` each page, grab the trailing number). When the user's page request is ambiguous, cover both interpretations and say so in one line. Label sections by PDF page and add the printed number in parentheses, e.g. 「P45–P46（投影片 46–47）」.
- Check neighbours: a results slide usually needs the preceding method slide for context (e.g. Late Chunking results need the Late Chunking slide).

### 2. Get the original images

- Prefer the embedded figure at native resolution: `pdfimages -list -f N -l N`, then `pdfimages -png`. Use it when the user asks for one chart from a slide (e.g. only the left chart).
- Otherwise render the whole page with `pdftoppm -r 110` (≈1467×825). Crop with PIL when only part is wanted (e.g. a formula without the slide title).
- When the user asks to replace a typeset formula with the slide's own formula, use the slide image, and put a table under it mapping each formula part → meaning.
- Name files descriptively: `figs/p42-idf.png`, `figs/p57-selfrag.png`. Give `<img>` real width/height, `loading="lazy"`, and a descriptive alt.

### 3. Write each section

Order inside a section:

1. Tag (page numbers, paper/author if on slide) + an `<h2>` that states the point as a finding, not a topic.
2. One-sentence `.point` summary.
3. Original slide image (figure + caption with source credit if the slide credits one).
4. Table: on-slide English label → 中文 → meaning (axes, legends, symbols, formula parts).
5. Explanation: what the slide is trying to show, usually as 2–3 numbered takeaways.
6. Worked example with real arithmetic, every intermediate value shown (e.g. a table row for length normalization, then TF component, then IDF × TF, then total). Run the arithmetic in code before writing it.
7. 白話 plain-language analogy (ramen reviews, pizza slices, weather and being late, etc.).
8. Links to related sections (`<a href="#p49">P49</a>`) and how it connects to earlier/later slides and to modern practice (e.g. DPR → today's embedding models, BART → today's decoder-only LLMs, LangChain/LangGraph equivalents).

Keep honesty markers visible but brief, in a small `.src` line:

- values read off a chart by eye → 「目測估計」
- facts added from the paper or general knowledge, not on the slide → 「補充說明」
- numbers derived by you → 「依投影片數字推算」

### 4. Page skeleton (first build)

- Header band: title, one-line lead, and a clickable route diagram of the topic's pipeline whose stations link to sections, with page tags.
- A row of section links (`nav.scroll`, sticky above 900px); add a link for every new section.
- Sections in slide order.
- A short knowledge-check quiz at the end (`<details>` per question, answer + one-line reason).
- Formulas: MathJax 3 tex-svg from cdn.jsdelivr.net (pinned 3.2.2); use `\( \)` inline and `$$ $$` display. Escape `<` in TeX as `&lt;` inside HTML.
- Optional interactive figure where it teaches something (e.g. sliders for k₁ and document length on a saturation curve). Draw SVG at real pixel size with a ResizeObserver; label both axes in English + 中文.
- Tables of numbers: `td.n` right-aligned, highlight the best/result value in the accent colour; wordy tables use `.stack` so they read on a phone.
- Wrap the script in `{ }` and run `node --check` on the extracted script before publishing.

### Final check (before every publish)

- Headings carry the original English: list every `<h2>` and `<h3>` (e.g. `grep -n '<h2>\|<h3>' index.html | sed 's/<[^>]*>//g'`) and confirm each Chinese technical term in a heading appears as 中文（English）, e.g. 情節記憶（Episodic Memory）、新近度（Recency）. Where the slide has its own English title or phrase, use that wording (e.g. Who Decides the Steps?、Lecture Summary). Fix every heading that is missing it, not just the one the user pointed out.
- Every `href="#…"` matches an existing `id`, and every `figs/*.png` referenced exists (and no unused image is published).
- Layout: `.wrap` is max-width 1040px, and no `figure.slide` sits inside a multi-column grid or flex row.
- `node --check` passes on the extracted script.

### 5. Publish and update

- First publish: `publish_files` with `index.html` + every `figs/*.png`, title, icon "book".
- Every later change: edit the local HTML (Python string replace with an assert that the anchor occurs exactly once), then `publish_files` with slug, `base_version` = the last returned version, `mode: "patch"`, sending only changed/new files. If a script fails mid-edit, nothing was written — fix and rerun rather than publishing.
- When the user says "放在 X 後面/前面", insert at exactly that anchor. When new content overlaps an older paragraph, replace the older one rather than repeating it, and say so.
- When a chat explanation is good and the user says 加入／放入文件, carry it into the page faithfully (same tables, examples and conclusion), adapted to HTML.
- After each publish, reply with the link and a short list of what changed and where; mention anything marked as estimated or supplementary.

## Answering questions between edits

The user often asks conceptual questions (什麼是邊際化? 這圖到底想講什麼? 算這個分數可以幹嘛?) before asking to add them. Answer in chat first: lead with the direct answer, then a labeled breakdown, a worked example, and a 一句話 summary. Correct partial understandings explicitly (「對了一半」) and name the missing part. Offer to add it to the notes; do not add it until asked.