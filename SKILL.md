---
name: 6am-bbking-run-ppt
description: Create English-first, fixed-stage HTML transition decks with a persistent live stopwatch for 6AM BBKING Advanced Toastmasters Club online meetings. Use for 6AM 串场 PPT, BBKING run decks, morning Toastmasters projection, Speech Marathon, Workshop or special-meeting slides, speaker mini-deck integration, and timer-enabled browser presentations.
---

# 6AM BBKING Run PPT

## Purpose

Turn a verified 6AM BBKING meeting agenda into a polished browser-based run deck for live online operation. Keep meeting facts authoritative, use an English-first interface, run offline from `file://`, preserve a fixed `1920x1080` stage, and include the persistent live stopwatch used by the meeting operator.

## Workflow

1. Resolve the Skill directory as the folder containing this `SKILL.md`; never hard-code an installation path.
2. Read `references/meeting-input-contract.md`. Normalize the supplied agenda, role relay, or run sheet into `meeting.json`.
3. Run `scripts/validate_meeting.py` before designing. If facts conflict or remain unresolved, correct the meeting truth and revalidate; do not repair facts only inside the HTML.
4. Read `references/deck-standards.md` before choosing slides and `references/visual-system.md` before styling.
5. Use `assets/run-deck-starter.html` as the tested implementation base for a new deck. Replace every sample fact and redesign it for the current topic; do not deliver the starter unchanged.
6. Build the smallest live-useful sequence from the verified meeting order. Integrate supplied speaker material only inside its confirmed segment.
7. Run `scripts/check_run_ppt.py`, then visually inspect representative slides and every supporting-deck boundary.

If another installed Skill can validate the agenda or create fixed-stage slides, use it as an optional enhancement. This Skill must still work independently.

## Input Gate

Do not build the final deck until the user has approved:

- the meeting format, label, ISO date, weekday, declared start and end;
- the topic and any Word of the Day intended for display;
- every visible activity, owner, duration, order, prepared speech, evaluation mapping, and special block;
- every intentional omission;
- any speaker mini-deck or image that will be projected.

Unknown facts are blockers or explicit omissions. Never infer a person, rename a role, compress the timeline silently, or print `TBD`, `TODO`, `Pending`, `待定`, or `待确认`.

## 6AM Boundaries

- Use `6AM BBKING Advanced Toastmasters Club` as the club identity.
- Treat the event as an online, morning-oriented, English-first meeting.
- Preserve an explicitly supplied Chinese nickname or approved bilingual speaker content, but keep navigation, controls, status, timing, and role labels in English.
- Use the current declared window. Do not force `06:00-07:00`; special meetings may end later.
- Keep Meeting Manager, Toastmaster of the Meeting, SAA, President, Table Topics Master, evaluators, and functionary roles distinct unless current facts assign one person to several roles.
- Do not import another club's people, venue, schedule, slogans, rules, folders, or operating defaults.
- Do not generate or redraw a Toastmasters logo. This package distributes no official logo binary. If the user supplies an authorized official asset, copy it into the output package and reference it locally; otherwise use a restrained text-only club identity.

## Fact-Driven Formats

- **Standard:** include only confirmed introductions, Table Topics, prepared speeches, evaluations, reports, feature modules, and closing, in the current order.
- **Speech Marathon:** prioritize exact speaker, title, timing, evaluator mapping, and section progress. Do not add Table Topics or awards unless present.
- **Workshop / Special / Contest:** make the owner, title, duration, internal sequence, and return to the meeting run explicit.
- **Other:** preserve the supplied label and operational sequence. Ask about unknown modules instead of guessing.

Rows with `visible_on_poster: false` remain part of timing truth but must not reveal their internal text on a slide.

## Slide Selection

Use only slides that support live operation:

- one clear cover;
- section and role transitions at real handoff points;
- one prepared-speech page per confirmed speech when useful;
- compact timer-rule, voting, or feature pages only when present;
- supplied speaker-support pages within their scheduled segment;
- one minimal closing page.

Do not add presenter scripts, generic overviews, recruitment copy, or brochure-like filler unless requested.

## Live Stopwatch Contract

Every delivered deck must include the live stopwatch:

- keep it visible and legible throughout the deck without covering slide content;
- use one click or tap to start and pause;
- use a deliberate double-click or double-tap to reset to `00:00`;
- keep elapsed time running while slides change;
- persist and restore the stopwatch with the same single `storageKey` used for deck state;
- show `MM:SS`, expanding to hours when needed;
- prevent timer interaction from advancing slides;
- support the keyboard shortcuts documented in the visible control title or help text;
- treat it as a stopwatch, not a countdown, unless the user explicitly requests an additional countdown.

Changing slides, entering fullscreen, resizing, or reloading the browser must not silently reset elapsed time.

## Implementation Contract

- Write one authoritative HTML file in the current meeting's `run-ppt/` folder and keep its local assets beneath that folder.
- Author one fixed `1920px x 1080px` stage and scale the stage uniformly to the viewport. Do not reflow slide geometry for smaller screens.
- Keep CSS and JavaScript inline. Use no build step and no remote runtime dependency.
- Prefer one data-driven `slides` array plus small render functions. Escape supplied text before inserting it into HTML.
- Support Previous/Next, Arrow keys, Page Up/Down, Space, Home/End, fullscreen, slide count, and visible progress.
- Keep click, touch, and wheel navigation predictable. Interactive controls must stop event propagation.
- Define exactly one `storageKey` containing `6am`, a date or unique meeting slug, and a version. Bump the version after every material HTML change.
- Use only relative assets contained inside the output package. Verify every reference exists and does not escape the package directory.
- Include visible focus states, semantic labels, `prefers-reduced-motion`, and print behavior.

## Supporting Mini-Decks

- Treat supplied speaker pages as supporting content, never as a competing meeting fact source.
- Preserve supplied order and wording; do not expand the speaker's argument.
- Prefer importing approved pages into the main `slides` sequence so the parent deck owns navigation, progress, fullscreen, storage, and stopwatch.
- If an iframe is necessary, keep its source local and relative, disable competing global controls, and test the first and last boundary.
- Return to the next meeting-run slide at the exact approved point.

## Verification

Run these from any installation location:

    python3 <skill-dir>/scripts/validate_meeting.py /absolute/path/to/meeting.json
    python3 <skill-dir>/scripts/check_run_ppt.py /absolute/path/to/run-ppt/<meeting>-run-deck.html

Then inspect at `1280x720` and one narrow viewport:

- cover;
- densest run slide;
- one speech, workshop, or feature slide;
- every mini-deck entrance and exit;
- closing;
- stopwatch paused, running, carried across a slide change, reloaded, and reset.

Confirm no clipping, overlap, blank stage, stale fact, missing asset, remote dependency, fake logo, or cross-club residue.

## Output

Keep the editable live-use HTML and its assets in the current meeting project. Report the HTML path, slide count, meeting-validation result, static-check result, visual-QA coverage, stopwatch checks, and any remaining live-use assumption.
