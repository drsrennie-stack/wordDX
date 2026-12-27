# Compliance Notes: WordDx (Medical Word Challenge)

## 1. Project, files, date

- Project: Medical Wordle (WordDx)
- Files covered: `index.html` (inline CSS and JS, 1,003-term word bank inline; fonts from Google Fonts), `manifest.webmanifest`, and the icons (`icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `favicon-32.png`). The icons are decorative app icons with no text alternative needed.
- Date: December 6, 2026 (version 2: Spring 2027 minimal look, circle tiles, scoring and ranks, 1,003 terms)

## 2. WCAG version and level by criterion

Target: WCAG 2.2 AA minimum, AAA where achievable.

| Criterion | Level | Status | How it is met |
|---|---|---|---|
| 1.1.1 Non-text content | A | Pass | The WordDx logo is built from letter circles marked `aria-hidden`, and the h1 carries the text "WordDx" for screen readers. Circle rows and the rank badge are `aria-hidden`; every guess row has a text alternative, and the rank meter has an accessible label. |
| 1.3.1 Info and relationships | A | Pass | Landmarks (`main`, `footer`), heading order h1 > h2 > h3, `fieldset` and `legend` radio groups, `label for` + `id`, board as an ordered list of guesses, level stats as `dl` lists. |
| 1.3.2 Meaningful sequence | A | Pass | DOM order matches visual order. |
| 1.4.1 Use of color | A | Pass | The tile states differ by shape, not only by color: solid filled circle (right spot), thick solid ring (wrong spot), dashed ring (not in word). On the keyboard: solid fill, ring, and dashed outline with strikethrough. Screen reader text names each state. No green is used. |
| 1.4.3 Contrast (minimum) | AA | Pass | See section 3. |
| 1.4.6 Contrast (enhanced) | AAA | Pass for most text | Most text pairs are 7:1 or higher. Four pairs reach AA only (6.2 to 6.9:1); see section 3. |
| 1.4.10 Reflow | AA | Pass | Verified at 360px with 8-letter words: no horizontal scroll. Tile size scales with word length. |
| 1.4.11 Non-text contrast | AA | Pass | Controls have navy borders (18:1) or a navy-outlined selected state. Dashed "not in word" rings are 3.54:1. The faint outline of an unused circle (1.43:1) is decorative, because unused circles carry no information and cannot be operated. |
| 1.4.12 Text spacing | AA | Pass | No fixed-height text containers. |
| 2.1.1 Keyboard | A | Pass | Type letters, Enter to submit, Backspace to delete. Every control is a native button, radio, or summary. |
| 2.1.2 No keyboard trap | A | Pass | No modal dialogs. |
| 2.3.3 Animation from interactions | AAA | Pass | The logo pop-in, tile flip, row shake, and the typed-letter scale are turned off under `prefers-reduced-motion`. |
| 2.4.1 Bypass blocks | A | Pass | "Skip to the game" link. |
| 2.4.3 Focus order | A | Pass | Level, length, Show hint, New word, on-screen keyboard, then progress. At the end of a round, focus moves to the result heading; "Play another word" returns focus to the board. |
| 2.4.6 Headings and labels | AA | Pass | Descriptive headings and legends. |
| 2.4.7 / 2.4.11 Focus visible, not obscured | AA | Pass | 3px maroon outline with offset on every control (7.3:1 on the page). |
| 2.5.8 Target size (minimum) | AA | Pass | Buttons, segments, and length circles are at least 44px; keys are at least 28px wide by 50px tall on a 360px screen. |
| 3.3.1 Error identification | A | Pass | A short guess is announced in text ("Not enough letters..."). |
| 4.1.2 Name, role, value | A | Pass | Keys carry `aria-label` with their state. The hint button uses `aria-expanded` and `aria-controls`. The current level's stats card is labeled "(current level)". |
| 4.1.3 Status messages | AA | Pass | Share and invite buttons report "Shared" or "Copied" in `role="status"` regions. Polite `aria-live` regions announce typed letters, each guess result, the hint, the final term with its definition, points earned, and promotions. |

## 3. Color contrast audit

| Foreground | Background | Ratio | Result |
|---|---|---|---|
| Navy #0B1530 (all lettering) | Off-white #FAFAF9 | 17.27:1 | AAA |
| Navy #0B1530 | White #FFFFFF (panels) | 18.04:1 | AAA |
| White (right-spot circle, selected length, keys) | Navy #0B1530 | 18.04:1 | AAA |
| Navy #0B1530 (keys, level segments) | Tint #ECEFF4 | 15.65:1 | AAA |
| Maroon #8B3A2E (labels, wrong-spot letter, category pill) | White / off-white | 7.66 / 7.33:1 | AAA |
| Maroon #8B3A2E (wrong-spot key) | Tint #ECEFF4 | 6.64:1 | AA |
| White (primary button, rank badge) | Maroon #8B3A2E | 7.66:1 | AAA |
| Gray #4A5A63 (supporting text, not-in-word letters) | White / off-white | 7.16 / 6.85:1 | AAA / AA |
| Gray #4A5A63 (segment notes) | Tint #ECEFF4 | 6.21:1 | AA |
| Navy #0B1530 (promotion pill) | Gold #B8924A | 6.23:1 | AA |
| Dashed ring #7D8A93 | White | 3.54:1 | Pass (3:1 non-text) |

Palette: navy lettering, maroon (not terra cotta) for accents and actions, gold only as a small accent. No sage, cream, or green.

## 4. Keyboard navigation flow verified

Tested in headless Chrome (Playwright) at 360px and 900px:

1. Tab order: skip link, then level radios (arrow keys move between them), then length radios, then Show hint, New word, and each on-screen key.
2. Letters typed anywhere on the page fill the current row. Enter submits, and Backspace deletes.
3. Enter on a focused button activates that button and does not submit a guess. Enter while a level or length radio has focus submits the guess.
4. After a mouse or touch click on a button, focus is released, so the physical Enter key submits the guess.
5. At the end of a round, focus moves to the result heading.

## 5. Screen reader testing

- Verified programmatically: guess-row text alternatives, live announcements after each guess, the short-guess message, the end-of-round message with the definition and points, key labels that update with each state, and the labels on the rank meter and rank pill.
- Not yet tested with a live screen reader. To do: VoiceOver (macOS Safari, iOS) and NVDA (Windows).

## 5b. Progress backup (added Dec 2026)

- "Back up or move my progress" is a native details/summary. The paste field has a visible label tied by for/id, 16px text (no iOS zoom), and a 3px navy focus ring. Result messages go to a role="status" region.
- A maroon-bordered notice (role="status") appears only when saved data is blocked or the page is open inside an in-app browser. Navy #0B1530 on white is 18.6:1 (AAA).
- Share image og-image.png has og:image:alt text.

## 5c. Topics and levels (added Dec 2026)

- New Topic fieldset (Medical, Sports, Bible, Brands, Science, History) uses the same native radio cards as Level: fieldset/legend, label for/id, keyboard arrows, visible focus, navy selected state (18.6:1 white on navy).
- Level names are now Novice, Intermediate, Scholar for every topic. The top tagline changes with the topic; the result heading says "Solved" (or "Diagnosed" for Medical) and receives focus as before.
- Sports (336), Bible (543), Brands (303), Science (338) and History (340) word lists were drafted, then checked by a separate accuracy reviewer before release. On phones the six topic cards show in two columns with names only; descriptions return on wider screens.

## 6. Known limitations and remediation plan

- Guesses are checked against allowed-words.txt (about 114,000 English words from the MIT-licensed word-list package, plus every game term and common anatomy words). Words built from common medical prefixes and suffixes are also accepted so real medical terms are never blocked. A rejected guess is announced in text and shown on screen. If the list fails to load, all guesses are accepted.
- The word bank has 1,003 terms: Student 374, Nursing 357, Advanced 272. The smallest pool is Advanced at 4 letters (about 14 terms). Words don't repeat until a pool is used up, and seen words are remembered in the browser.
- Definitions were drafted and then checked by a separate accuracy review, which corrected 12 entries, removed 2 duplicates, and moved 3 terms to a better-fitting level. Instructor review is still recommended before students use it.
- The skip link is an in-page fragment link, so it does not carry `target="_top"`; adding it would navigate the parent page when embedded. There are no other internal links.
- Stats, points, and seen words are saved in the browser's localStorage only. They hold no personal information and do not follow a student between devices.
- Usage is counted with GoatCounter (medmasterscollaborative account): page views plus anonymous events for rounds played (level, length, solved or missed) and shares. No cookies, no IP storage, no names or answers are sent.
- A live "rounds played worldwide" chip reads one row of totals from Supabase (Sandbox-Developer, table worddx_stats). Only a solved or missed flag is sent per round; no player data. White text on navy is 18:1, and the pulse dot is turned off under reduced motion. The chip stays hidden if the counter cannot be reached.
- Live screen reader testing is pending.

## 7. Reviewer

- Built and checked by Claude (automated checks: contrast math, layout at 360px and 900px, keyboard flow, live region text, and word bank format and duplicates).
- Final review: Dr. Sharilyn Rennie (pending).
