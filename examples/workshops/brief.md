# Workshop finder specimen

This fictional community workshop page exercises a real website task: find an appropriate event from a short catalog. Names, dates and availability are sample content, not a live organization or booking service.

Audience: a resident choosing a beginner-friendly activity. Success: filter the catalog, read the time and category, and recover from no results. Booking is outside this specimen's scope.

Visual choice: a warm editorial directory with a large title, restrained green accents, and numbered cards. An image-heavy carousel was rejected because it would hide comparable event information and require assets without improving this task. All copy and CSS are original; there are no external assets or dependencies.

States: all events; query matches; no matches; reset. There is no network-loading state because the catalog is embedded. Controls remain native and feedback uses a live region. The filter is case-insensitive and trims surrounding whitespace.

Open `index.html` in a browser. Search for `clay` (one event), `beginner` (two), and `zzzz` (empty state). Reset restores all three. Tab through the input and reset control; verify visible focus. Repeat at 375px and 1280px, and at 200% zoom. No submission, storage, tracking, booking, or external request occurs.

Evaluation status: this is a functional specimen, not evidence of production or client acceptance. Browser, screen-reader, contrast and performance results must be recorded by the reviewer who actually runs them. Local logic tests alone cannot establish visual quality.

## December 22, 2026 bounded browser trial

Applied Minerva to the real specimen page (fictional content), not the owner's personal website. Baseline heading size `clamp(3rem,8vw,6rem)` pushed search below a large wrapping headline. Selected a tighter editorial heading, `clamp(2.25rem,6vw,4.5rem)`, instead of removing the introductory copy: this keeps task context while exposing controls sooner.

Automated Edge/Playwright browser checks used fresh temporary outputs. At viewport widths 375 / 1280 / 320 CSS pixels, the search input top moved from 525.84 / 623.80 / 553.73 to 428.52 / 465.58 / 498.11 pixels. All six before/after cases passed: `clay` = 1, `beginner` = 2, `zzzz` = 0, keyboard Tab/Enter reset = 3; initial Tab focused the query with a solid outline; no horizontal overflow or page errors. These are automation results, not a learner pilot.

Agent visual inspection of the 375px candidate shows the complete search row and first card heading in the initial 900px viewport. The headline remains prominent but uses three lines rather than four. This is a layout observation, not independent aesthetic validation.

WCAG relative-luminance calculation for declared colors: text #183c31 on #f6f2e9 = 10.87:1; on #fffef9 = 12.02:1; focus #a1421b on those backgrounds = 5.68:1 / 6.28:1. This does not audit every rendered pixel or placeholder. Actual browser zoom, screen-reader announcements and real-user acceptance remain unperformed; 320px viewport checks establish narrow reflow only.

Reproducible local receipts: temporary directory `minerva-browser-6ac64971-5c7b-471c-9f82-075ee9a533cd` contains preserved `before.html`, `brief-before.md`, `check.cjs`, `results.json`, and before/after PNGs for all three widths. Run `node check.cjs` in a fresh copy after changing its output directory and local Playwright/site paths; do not overwrite earlier evidence. The test used the existing Augusto Playwright installation read-only. No package installation, network service, build or publication occurred.
