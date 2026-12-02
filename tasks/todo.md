# Todo: Bring index.html in line with claude.md rules

Scope: small CSS-only edits in `index.html`. No layout or content rewrites.

## Findings (measured)
- `.btn.sm` (header CTA) was 40px tall. Rule: buttons 48px.
- `--ink-3` (#6B7C88) was 4.12:1 on paper and 3.65:1 on the fog band. WCAG AA needs 4.5:1 for small text. The CSS comment claiming 4.6:1 was wrong.
- 12px paddings are on the 4px grid (3 x 4), so they are allowed. Left unchanged.
- Already fine: focus ring, skip link, reduced-motion, `.btn` 48px, link colors, `lang`, landmarks.

## Plan
- [x] 1. Make `.btn.sm` 48px (`min-height:48px`), keep its smaller horizontal padding and font.
- [x] 2. Darken `--ink-3` to #5A6B77 and fix the comment.
- [x] 3. Re-measure contrast and screenshot desktop and mobile to check the header still fits at 48px.
- [~] 4. Skipped by choice: 12px paddings are already on the 4px grid.
- [x] 5. Fill in the Review section below.

## Review
- `.btn.sm`: `min-height` 40px -> 48px. Header looks right at 1280px and 390px wide.
- `--ink-3`: #6B7C88 -> #5A6B77. New contrast: 5.27:1 on paper, 4.66:1 on the fog band (both pass AA 4.5:1). Comment corrected.
- Same color swapped in three hard-coded spots in the inline SVG mockups (two small text labels, one outline) so they match.
- Not changed: 12px paddings, font sizes, layout, content.
- Only console message while testing was a missing favicon (harmless). Test server stopped and screenshots deleted.

---

# Todo: Deploy to GitHub Pages

Account: `roy-torres` (gh CLI logged in, `repo` scope). Free Pages needs a **public** repo, so the page and repo contents become public.

- [x] 1. Add `.gitignore` (`.env`, `.env.*`, `!.env.example`, `.claude/settings.local.json`, `.claude/logs/`, `.playwright-mcp/`, plus the three `preview-*.png` files, which the site doesn't use).
- [x] 2. `git init`, commit `index.html`, `claude.md`, `tasks/`, `.gitignore` (branch `main`).
- [x] 3. Scan staged files with `git diff --cached` for secret patterns. Stop if anything shows. (Pre-check on current files: clean.)
- [x] 4. `gh repo create roy-torres/miora-learn --public --source=. --push`.
- [x] 5. Enable Pages from `main` branch, `/` root, via `gh api`.
- [x] 6. Wait for the build, then check the URL loads (expected `https://roy-torres.github.io/miora-learn/`).
- [x] 7. Add a Review section here.

## Review
- `.gitignore` added (secrets, `.playwright-mcp/`, `preview-*.png`). Staged-diff secret scan was clean.
- Committed `index.html`, `claude.md`, `tasks/`, `.gitignore` to `main` and pushed to a new public repo: https://github.com/roy-torres/miora-learn
- GitHub Pages enabled from `main` `/`. Build finished and the site returns HTTP 200.
- Live: https://roy-torres.github.io/miora-learn/
- To update: edit, `git commit`, `git push`; Pages rebuilds in about a minute.

---

# Todo: Fix heading tracking and kerning

- [x] Change `h1,h2,h3` letter-spacing `-.015em` -> `-.005em`, add `font-kerning:normal`.
- [x] Re-screenshot `h1` (1280px) and an `h2`; check mobile (390px) for overflow.
- [x] Commit and push so the live page updates.

## Review
- Cause: uniform -1.19px tracking on the 79px `h1` stacked on Newsreader's tight display cut, so straight-stem pairs ("rn" in "Learn", "kn", "ow") nearly touched.
- Fix: one rule in `index.html`. Tracking is now -.005em (about -0.4px at 79px), kerning explicitly on. Applies to `h1`, `h2`, `h3`.
- Checked: "Learn" letters separate, `h2` even, no horizontal overflow at 390px. If still too tight, try `0`.
- Follow-up: "rn" in "Learn" still looked close, so tracking set to `0` (kerning stays on). Previewed locally, then approved.

---

# Audit: index.html vs. "UX for AI" (Nudelman)

Read-only. Page is a static education page about AI, not an AI product. Copilot, restating, autocomplete, regen and similar patterns (ch. 7-9) don't apply. Page refs are the PDF's page numbers.

## Passes
- **Right use case / augmented intelligence** (ch. 2 p43, ch. 23 p462): The "AI reads the pattern, people make the decision" section keeps AI from presuming to tell experts their job.
- **Human confirms before acting** (ch. 5 value matrix, ch. 9 p183): Flags say "worth a conversation," not a verdict. Cost of a false flag is low.
- **Emotional safety** (p438): Amber, not red, for flags. Calm wording.
- **Honest limits** (p436-437): Evidence section labels the Metabolic Code "Emerging or unproven" and says no independent validation was found.
- **Breaking literacy barriers** (p437): Plain language, glossary, short lessons.
- **User autonomy** (p435): "Questions to ask before you book" gives users control.

## Gaps (most important first)
- [x] A. **No data/consent info** (p435-436, 438): The page is about reading 70+ personal health markers with AI, but says nothing on who sees results, retention, deletion, or opting out of AI analysis.
- [x] B. **No "what if the AI is wrong"** (p46, p436 "Ownership of mistakes"): AI section never says AI can be wrong, or how a provider catches it or how a patient disagrees. The book says plan for "when (not if)" the AI makes mistakes.
- [x] C. **Capability claims vs. evidence** (p436 reliability/explainability): "What AI does" states abilities as fact (compares 70+ markers, spots hidden combinations) while Evidence says it's unvalidated. Reader may overtrust.
- [x] D. **Mockups not labeled as sample data** (p436 transparency): The lab-report and phone mockups show "Vitamin D below your optimal zone" and a ring with an amber flag; only the footer says "illustrative."
- [x] E. **Bias/representation not mentioned** (p437): "Optimal range" isn't qualified by age, sex, or background, and the page doesn't ask who the model/ranges were built on.
- [x] F. **No path to raise a concern** (p437 accountability): Only a booking phone number.

## Proposed fixes (small, text-only, no layout change; need your OK)
- [x] A+E+F: Add 3 questions to the existing "Questions to ask before you book" list: who sees my results and how long they're kept, can I opt out of AI analysis or delete my data, and were the ranges built from people like me (age, sex, ethnicity). Plus one for "who do I contact if I disagree with a result?"
- [x] B: Add a third short list under "AI reads the pattern..." titled "When AI gets it wrong" (2-3 bullets: it can miss or over-flag; your provider checks every flag against how you feel; you can ask for a second look).
- [x] C: Add "according to MIORA's own description; see Evidence" to the "What AI does" heading or a one-line note.
- [x] D: Add a "Sample data, not a real result" caption under both mockups (14px+, AA contrast).
- [x] Re-check contrast, 4px grid, and mobile; screenshot; update Review; commit and push.

## Review
- Questions list: added 4 (who sees results and retention; opt out or delete; ranges built from people like me; who to contact if I disagree). Covers gaps A, E, F.
- AI section: added a "When AI gets it wrong" list (3 bullets, amber markers, full width via `.limits.solo`) for gap B, and a one-line note that the AI claims are in MIORA's own words, linking to the Evidence section, for gap C.
- Mockups: wrapped in `<figure>` with 14px captions "Sample data, not a real result." and "Sample plan, not a real patient." for gap D. Contrast of the grey caption text is 4.66:1+ on both backgrounds.
- CSS added: `.limits.solo` and `figcaption` (2 lines). No other styling changed.
- Checked at 1280px and 390px: layouts clean, no horizontal overflow.
- Not done: guardrails/restating etc. (no AI input on the page). If a chat or search is ever added, define denied requests first (ch. 9).
- The page makes no claims about MIORA's data practices; it only asks the questions.

---

# Revise UI from Wellness Coordinator interview (MIORA Evanston)

Source: interview notes. Page stays an independent concept, so interview facts are worded as "what members are told," not official MIORA claims. Text-first edits; small CSS only for the CTA change. Needs your OK before work starts.

## What the Wellness Coordinator said -> what it means for the page
| Note | Current page | Gap |
|---|---|---|
| Members think MIORA is "the food pyramid"; dietitian looks at lifestyle ("pick two things a week", "are you the meal planner for your family?") | `#how` is clinical: blood draw, plan, support | Lifestyle-fit side is missing |
| Members fear the dietitian will reprimand them | Nothing on tone of visit | Fear isn't addressed |
| Elective questionnaire, 50-page report, 5 sections, each with its own triad | Hero says "five triads"; no report or questionnaire | Report and questionnaire not shown |
| "Normal range" people feel up-sold when told to go further | `Normal versus optimal` lesson, Evidence section | Skepticism not named; no "why go further" answer |
| Proactive, not reactive; not one-size-fits-all | Hero lede is neutral | Core message not stated |
| Function Health: blood draw at facility, then 1-hour specialist review | No comparison | Differentiator unclear (see question 2) |
| Two CTAs: "Get Started" (already purchased) and "Book a Consultation" (sit-and-talk). Need more prominence | Header has small "Book a consultation"; hero has "Start learning" and "Visit Evanston"; no "Get Started" | Two audiences, weak CTAs |

## Plan
- [ ] 1. **CTAs (the Wellness Coordinator's main ask).** Hero: replace "Start learning" / "Visit Evanston" with a primary "Book a consultation" and a second solid "Get Started" (for people who've already purchased), each with a one-line helper under it saying who it's for. Keep "Start learning" as a text link. Header: keep one 48px "Book a consultation" and add "Get Started". Both 48px+, AA contrast, visibly different from each other.
- [ ] 2. **Proactive, personal line.** Add one sentence to the hero lede: care that starts before something is wrong and is built around you, not a standard plan.
- [ ] 3. **Lifestyle section** (new, short, in `#how` or just after): "It's about your life, not a food pyramid." Two example questions in the Wellness Coordinator's words, plus "Pick two things a week you can change." Tone: no judgment.
- [ ] 4. **Fear of being reprimanded.** One line under that section: the dietitian's job is to fit changes into your week, not to grade your food choices.
- [ ] 5. **What you get.** Add to `#how`: a short questionnaire (elective), a roughly 50-page report, five sections each with its own triad. Link the existing triad ring to this.
- [ ] 6. **"Isn't normal good enough?"** Add a short answer near the "Normal versus optimal" lesson and in the Questions list: why a provider might suggest going further, and how to ask "what would change if I did this?" This stays consistent with the Evidence section's honesty about limits.
- [ ] 7. **Function Health.** Hold until you answer question 2.
- [ ] 8. Check contrast (AA), 4px grid, 48px buttons, mobile (390px) and desktop; screenshot; fill in Review; commit and push.

## Questions for you
1. **"Get Started" destination:** where should it go? Options: a login or onboarding link (give me the URL), `tel:` like the call button, or a placeholder `#` that I flag as unfinished.
2. **Function Health:** do you want a comparison on the page (naming a competitor on a page that says it's independent), or just a general line like "some services draw blood and hand you a report; MIORA adds a conversation with a specialist"? Also, do the notes mean MIORA does the one-hour specialist review, or that Function Health does? I read it as MIORA's contrast, but I'm unsure.
3. **"Book a Consultation"** currently calls a phone number. Keep that, or is there a booking page?
4. **Quotes:** OK to use the Wellness Coordinator's phrases verbatim as sample prompts (unattributed), or should I reword them?

## Decisions (after your answers)
- "Get Started" -> https://miora.lifetime.life/location/illinois.html (MIORA's own Get Started and Book buttons there are `#` placeholders; no real purchase URL exists). Flag as stand-in in Review.
- "Book a consultation" keeps `tel:8474489724`. Ask the Wellness Coordinator if a booking page exists.
- Function Health: no competitor named. General line plus the one-hour review with Krupesh Patel, FNP-BC, nurse practitioner (title as on MIORA's public page; interview-only titles not used).
- One-hour review, questionnaire, 50-page report come from the interview only, not MIORA's site. Word as "your visit includes" and note the source.
- The Wellness Coordinator's phrases may be used verbatim, unattributed.

## Progress (edits made in index.html, NOT yet committed or pushed)
- [x] 1. CTAs: hero now has "Book a consultation" (tel) and "Get Started" (MIORA Illinois page), both 56px with a one-line helper; "Start learning" became a text link. Header has both at 48px; "Get Started" hides on mobile to avoid crowding.
- [x] 2. Hero lede opens with the proactive, personal line.
- [x] 3+4. New "Built around your week, not a food pyramid" section with the Wellness Coordinator's two phrases and a no-grading line.
- [x] 5+7. "What your visit includes" list in `#how` (optional questionnaire, ~50-page report in five sections, about an hour with Krupesh Patel, FNP-BC), a general line instead of naming Function Health, and a source note that these details come from the interview.
- [x] 6. Glossary entry "Taking it to the next level" and two new questions about the normal range.
- [x] 8a. Static checks: white on Get Started 4.79:1, white on Book 16.26:1, helper text 7.83:1, source note 4.66:1 (all AA); tags balanced; spacing uses the 4px scale.
- [x] 8b. Browser check at 1280px and 390px via a local server you started: no horizontal overflow; hero buttons 56px, header buttons 48px; mobile header shows only Book; new sections render cleanly. Widened CTA helper text (240px -> 280px) to stop one-word wraps.
- [x] 8c. Commit and push, then Review.

## Review
- CTAs are now the most prominent thing in the hero: "Book a consultation" (tel, for people who want to talk) and "Get Started" (for people who already purchased), 56px, with helper text. Header has both at 48px.
- Added the messages from the interview: proactive and personal care, lifestyle-first dietitian visits (the Wellness Coordinator's two phrases), no-judgment tone, what the visit includes, and an honest answer to the "is this an upsell?" worry.
- Function Health is not named; one general contrast line is used instead.
- Interview-only facts (questionnaire, ~50-page report, one-hour review) are labeled as such on the page.
- Open items: "Get Started" points to MIORA's Illinois page because MIORA's own buttons there are `#` placeholders; swap in a real onboarding URL when you have one. Ask the Wellness Coordinator whether a booking page exists, and whether Krupesh Patel can be named publicly.

## Follow-up: duplicate "Book a consultation" on mobile
- Laws of UX has no rule on repeated buttons. Closest: Von Restorff (key actions distinct, emphasis shouldn't compete), Hick's Law (fewer choices), Cognitive Load (unnecessary elements).
- Change: on screens 860px and narrower, both header buttons are hidden (one CSS line). Mobile keeps the hero buttons and the bottom "Call to book a consultation". Desktop header unchanged.
- The header is not sticky, so no persistent mobile CTA is lost.

---

# Security hardening (from audit)

Kept as is by choice: local paths in `claude.md`. (The interviewee's name was first kept here, then removed on request; this file now uses her title only.)

- [x] 1. Self-host Instrument Sans and Newsreader (latin subset, woff2) in `fonts/`, replace the Google Fonts links with local `@font-face`, remove the Google preconnects. Visitor IPs no longer go to Google.
- [x] 2. Add a `<meta>` Content-Security-Policy that allows only same-origin resources (inline script and styles still need `'unsafe-inline'`).
- [x] 3. Replace `innerHTML` in the triad buttons with `textContent` plus a created `<small>`.
- [x] 4. Check desktop and mobile on a local server (fonts load, no console errors, no layout shift), then commit, push, and verify live.
- Note: the CSP pins the script by SHA-256 hash. If the inline script in `index.html` is edited, recompute the hash and update the `<meta>` tag, or the ring will stop working.

## Review
- Fonts are self-hosted in `fonts/` (3 WOFF2 files, OFL). No requests go to Google; the only network requests are the two local font files.
- Added a Content-Security-Policy `<meta>`: `default-src 'none'`, script pinned by SHA-256 hash, same-origin fonts, no network calls, forms, plugins or `<base>`. Tested: an injected script did not run and an outside `fetch` was blocked.
- Triad buttons are built with `textContent`; no `innerHTML` remains.
- Tested at 1280px and 390px: 0 console errors, ring renders 70 dots, triad click works, no horizontal overflow, layout unchanged.
- Limits: a `<meta>` CSP can't set `frame-ancestors`, so the page can still be framed by another site; GitHub Pages doesn't allow custom headers.

---

# README and security rule
- [x] Added `README.md` telling the design process for recruiters and UX directors (interview named by role only; no claims beyond what was done and measured).
- [x] Added rules 11 and 12 to `claude.md`: run `/security-review` before any code push; recompute the CSP script hash when the inline script changes.

---

# PAUSED (2026-11-25): contract assignment came up

Work is parked on branch `wip/mobile-menu`. Nothing from it is pushed or live. `main` and the live site are unchanged.

## State of the uncommitted work (now committed to the WIP branch)
- Added a mobile "Menu" (`<details class="menu">`) so nav links aren't lost on screens 860px and narrower. Desktop nav is unchanged. **Not yet browser-tested** at 390px (tap target 48px, menu opens and closes, no overflow, focus order, AA contrast).
- Removed the nurse practitioner's name from "What your visit includes" (the page now says "a nurse practitioner"). This matches the open question about whether the name can be public.
- Inline script is unchanged, so the CSP hash does not need recomputing.

## To resume
- [x] 1. Test the mobile menu at 390px and 1280px (Playwright or a local server). Check keyboard use, 48px targets, contrast, and that the menu closes after a link is tapped.
  - Passed at 390px: Menu button and all 5 links are 48px, panel fits (24px side margins), no horizontal overflow, link contrast 15.5:1, tab order is skip link, logo, Menu, links, and Enter opens it.
  - Passed at 1280px: mobile menu hidden, desktop nav shown, no overflow.
  - Found: the menu stayed open after tapping a link. Fixed with one line in the inline script (closes the `<details>` on link click).
  - Because the inline script changed, the CSP hash was recomputed (rule 12) and updated in the `<meta>` tag. Verified: ring still draws 70 dots, 0 console errors.
- [x] 2. If it works, merge `wip/mobile-menu` into `main`. If not, simplify or drop it.
- [x] 3. Run `/security-review` before pushing (rule 11), then push and verify live.
- [ ] 4. Still open from earlier: a real "Get Started" URL; whether a booking page exists; whether the nurse practitioner can be named publicly.

---

# Booking calendar for the page (PLAN, awaiting your OK)

Goal: let a visitor pick a preferred day and time for a consultation. Nothing is built yet.

## Constraints found in the code
- Static GitHub Pages site: no backend, no database. The CSP blocks network calls (`connect-src 'none'`) and forms (`form-action 'none'`), so the calendar **cannot send or save a booking**.
- Real booking goes through the clinic's phone (`tel:8474489724`, Mon-Fri 8 AM to 5 PM). No booking page is known (step 4 above is still open).
- The page is an independent concept, not MIORA. It must not look like it books real appointments.
- Rules: 4px grid, 48px targets, WCAG AA, keyboard and screen-reader use, no new external scripts (any inline script change means recomputing the CSP hash).

## Proposed design (you chose: look like a real booking flow, labeled as a mockup)
A 4-step booking flow in `#visit`, with a step indicator ("Step 2 of 4") and Back / Continue buttons:
1. **Visit type:** In person at Life Time Evanston, or Virtual (Illinois). Two large radio cards.
2. **Date:** month grid (Mon-Fri only; weekends and past days disabled).
3. **Time:** hourly slots, 8 AM to 4 PM (a one-hour visit ends by 5 PM, matching the clinic hours). Some slots are shown as taken, using a fixed sample pattern so the flow feels real.
4. **Review:** summary of visit type, date, time and address. The final button is "Confirm (demo)".
5. **Done screen:** "This was a demo. No appointment was made." plus the real path: "To book, call 847-448-9724". It never says "confirmed" or "booked".

Honesty guardrails (kept even though it looks real):
- A persistent label on every step: "Design mockup. Not connected to MIORA or Life Time. No appointment is made."
- No name, email, phone or health fields. A realistic form would invite real personal data into a page that sends it nowhere.
- Nothing is stored or sent. No cookies, no storage, no network (the CSP blocks them anyway).
- Taken slots are a fixed sample pattern, not claims about real availability.

## Decision (you chose this): reuse parts of the Calendar-app-Demo
Source: `/Users/roy/Calendar-app-Demo/` (tested standalone). Copy the logic, not the files, because this page's CSP only allows one inline script pinned by hash (`script-src 'sha256-...'`, no `'self'`). An external `app.js` would be blocked.

| Reuse from the demo | Leave out |
|---|---|
| 6-row month builder and the `iso` / `parseIso` / `el` helpers | Events, localStorage, JSON load/save (the page stores nothing; README says so) |
| Prev / Next / Today with 48px buttons | The add/edit `<dialog>`, form validation, delete |
| Roving tabindex and arrow-key movement across days and months | "+N more" chips and count badges |
| `aria-label` per day, `aria-current="date"` for today, `[hidden]{display:none!important}` lesson | The demo's blue palette: use this page's own colors and `--s1..--s6` tokens |

New for the booking prompt: weekends and past days disabled (not focusable, announced as unavailable), then picking a day shows time slots (buttons with `aria-pressed`), then a summary and the call button.

## Plan
- [x] 1. Get your answers to the questions below.
- [x] 2. Create branch `feature/booking-calendar` from `main`. Live site stays unchanged until you approve.
- [x] 3. Markup in `#visit`: step indicator, the four step panels, mockup label, Back / Continue, done screen, and the existing call button.
- [x] 4. CSS inside the existing `<style>`: about 40 lines on the 4px grid using the page's tokens; AA contrast for selected, disabled, taken and focus states; works at 390px.
- [x] 5. Script: port the month builder and keyboard movement, add step navigation (about 100 lines in the existing inline script). `textContent` only, no `innerHTML`, no storage, no network. Move focus to each step's heading and announce step changes (`aria-live`).
- [x] 6. Recompute the CSP script hash and update the `<meta>` tag (rule 12). Confirm the ring still draws and the menu still closes.
- [x] 7. Test at 390px and 1280px: keyboard, 48px targets, weekend and past days unreachable, slot choice and summary correct, contrast measured, no overflow, 0 console errors.
- [x] 8. Update README (process table row; "What this is not": the scheduler books nothing) and add a Review section here.
- [ ] 9. Run `/security-review`, report findings, then merge and push only on your OK.

## Answers so far
1. Style: **looks like a real booking flow**, labeled as a mockup (answered).
2. Slots: hourly, 8 AM to 4 PM, to match the "about an hour" visit (my default; say if you want half-hourly).
3. Branch: `feature/booking-calendar` (my default; nothing touches `main` or the live site until you approve).
4. Placement (answered): a **full-width card at the bottom of `#visit`**, below the address / hours / call button row and the phone mockup (both kept). The real "Call to book a consultation" button stays above it as the actual way to book. No new nav item: the existing "Illinois" link already goes to `#visit`. On mobile the card stacks under the call button. README text about the two mockups stays true; add the booking flow as a third, labeled mockup.

## Progress (built on branch `feature/booking-calendar`, NOT committed or pushed)
- Card added at the bottom of `#visit`: "Design mockup" label, 4 steps (visit type, date, time, review) plus a "This was a demo" screen. Real "Call to book a consultation" button and phone mockup are unchanged.
- Reused from the Calendar demo: 6-row month builder, roving tab stop, arrow / Home / End / PageUp / PageDown keys, per-day labels, the `[hidden]` display fix. Left out: events, storage, dialog, validation.
- CSP hash recomputed twice (script changed twice): now `sha256-8rYQfwm3wS/iK/iKlsw21CcTGZcJGIx+yFXouWJ7c5g=`.

## Review
- Flow: visit type (radio cards), date (Mon-Fri, tomorrow through 3 months), time (hourly 8 AM to 4 PM, sample "taken" pattern), review, "Confirm (demo)", then a demo-complete screen with the real phone number and Start over. Back keeps earlier choices.
- Honesty guardrails: label on every step; the done screen never says "booked" or "confirmed"; no name, email, phone or health fields; nothing stored (localStorage, sessionStorage and cookies all empty after a full run).
- Tested at 1280px and 390px: validation messages for each step, disabled weekend and taken times ignored by click and keyboard, arrow/Home/End movement, date and time selection, review and done summaries, Start over, no horizontal overflow, buttons 48px and slots 64px, ring still draws 70 dots, mobile menu still closes, 0 console errors (favicon 404 only).
- Contrast (AA 4.5:1): available days 16.26, unavailable days 5.52, notes and captions 5.52, selected (white on teal) 4.79, Continue button 4.79.
- Bug found while testing: the grid opened on the current month, where every day was unavailable (today is Nov 30). Fixed so it opens on the month of the first bookable day.
- Not tested: a real screen reader, forced-colors mode (CSS added, not rendered), Safari and Firefox. The card uses `:has()`, which older browsers ignore (the radio still shows its checked state).
- Known limits: availability is invented; the date range is relative to the visitor's clock.
- Still to do: step 9, run `/security-review`, then merge and push only on your OK.


---

# Polish: remaining a11y patches + booking flow ending (branch `polish/a11y-booking-end`)

Source: the accessibility review and the Laws of UX review of the MIORA page. Approved by you ("start on steps 1 and 2").

## Plan
- [x] 1a. Smooth scrolling only when the visitor has not asked for reduced motion. AC: `scroll-behavior:smooth` sits inside `@media (prefers-reduced-motion:no-preference)`.
- [x] 1b. Desktop header links and logo 48px tall. AC: measured at 1280px; header still aligned; mobile menu unchanged.
- [x] 1c. `<main id="main" tabindex="-1">` plus no outline on `main:focus`. AC: skip link moves focus into main; Tab after it reaches "Book a consultation".
- [x] 2a. "Start over" becomes an outline button on the last screen. AC: one solid dark button (Call) on that screen; Continue and Confirm stay solid.
- [x] 2b. Thin progress bar under "Step N of 4". AC: 25%, 50%, 75%, 100% across steps and 100% on the done screen; hidden from screen readers (text already says the step).
- [x] 2c. "In person" pre-selected. AC: Continue works on first click; Start over restores the default.
- [x] 3. Script changed, so recompute the CSP hash (rule 12).
- [x] 4. Test at 1280px, 390px and 320px: full flow, keyboard, contrast, no overflow, 0 console errors; ring and mobile menu still work.
- [x] 5. README: booking flow row mentions the progress bar and default. Review section here.
- [ ] 6. Run `/security-review`, then commit, merge and push only on your OK.

## Review
- **Step 1 (a11y):** `scroll-behavior:smooth` now sits inside `prefers-reduced-motion:no-preference`. Header nav links and the logo are 48px tall (header height unchanged at 96px). `<main id="main" tabindex="-1">` with no focus outline: the skip link now moves focus into `main`, and the next Tab lands on "Book a consultation".
- **Step 2 (booking flow):** a thin progress bar under "Step N of 4" (25%, 50%, 75%, 100%; 100% on the done screen; `aria-hidden`, the text already says the step; fill vs track 3.43:1). "In person" is pre-selected (Continue works on the first click; Start over restores it). "Start over" is an outline button on the last screen, so "Call 847-448-9724" is the only solid button there.
- **Script changed:** CSP hash recomputed (now `sha256-3HK9iYhJJ6My4an48N7zl8hb/FTa9JVqzw+SQ3Crw20=`) and checked against the script. The page runs with 0 console errors (favicon 404 only).
- **Tested at 1280px, 390px, 320px:** full flow with bar widths at every step, no overflow, mobile menu still closes after a tap, ring still draws 70 dots, nothing stored (localStorage, sessionStorage, cookies all empty).
- **Not tested:** the reduced-motion rule is checked in the CSS but was not rendered with the setting turned on; no real screen reader; Safari and Firefox.
- **Still open (needs real answers):** a real "Get Started" URL, whether a booking page exists, whether the nurse practitioner can be named publicly.
- **Still to do:** `/security-review`, then commit, merge and push only on your OK.

