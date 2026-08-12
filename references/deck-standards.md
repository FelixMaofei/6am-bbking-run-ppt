# 6AM BBKING Run Deck Standards

## Authority

Use this order:

1. The user's latest explicit correction.
2. The current user-approved content truth.
3. The validator-passing `meeting.json`.
4. Explicitly supplied supporting assets.
5. Historical decks as structure or style evidence only.

If the first three conflict, update the meeting truth and revalidate. Never let an old deck silently change current facts.

## Identity And Language

- Show `6AM BBKING Advanced Toastmasters Club` clearly.
- Use `<html lang="en">` and English-first titles, role labels, controls, page status, timing, and section names.
- Preserve only supplied names and approved bilingual content.
- Convey an online morning meeting; do not imply a physical venue without a current explicit fact.
- Use a user-supplied authorized Toastmasters asset only. Keep it complete, undistorted, un-recolored, and local. Use text identity when no authorized asset is supplied.

## Format-Derived Sequence

There is no universal slide list. Convert only confirmed visible modules.

### Standard

Possible modules include cover, meeting rules, President opening, Toastmaster of the Meeting, functionary introductions, Table Topics, prepared speeches, evaluations, reports, current 6AM feature modules, and closing. Presence and order come from meeting truth.

### Speech Marathon

Use a compact opening, clear section progress, one legible speaker/title/timing page per speech, evaluator mapping when projected, and the confirmed closing. Do not add Table Topics, a break, or awards because another meeting used them.

### Workshop / Special / Contest

Give the confirmed block a clear entrance and exit. Within it, show only supplied content. Preserve its declared duration and exact return point.

## Live Slide Patterns

- **Cover:** club identity, topic, meeting label/date/time, and Word of the Day only when confirmed and useful.
- **Role transition:** segment, role taker, and one unambiguous time range.
- **Prepared speech:** exact title, speaker, project detail when confirmed, evaluator when operationally useful, and time range.
- **Workshop / supporting content:** clear ownership and stable parent-deck controls.
- **Timer rules / voting:** concise flat cards; use only current confirmed rules.
- **Closing:** a minimal club-specific finish.

Do not repeat the same time in several places on one slide. Split dense content instead of shrinking it until it is unreadable.

## Timing And Hidden Rows

- Display the current source range, such as `06:18–06:25 · 7 min`.
- Preserve operational order and speech/evaluation mapping.
- Keep `visible_on_poster: false` rows in timeline math but do not expose their text.
- If visible timing conflicts with `meeting.json`, stop and fix the fact source.

## Supporting Content

- Integrate only pages explicitly supplied for the current meeting.
- Keep them inside the scheduled segment and preserve source order.
- Let the parent deck own navigation, progress, fullscreen, storage, and stopwatch.
- If using an iframe, give it an English title and a relative local source.
- Count imported pages in the delivered slide total; report embedded pages separately when they cannot be counted directly.

## Contamination Checks

Reject any unsourced club identity, member, officer, venue, evening schedule, slogan, benefit claim, rule, QR code, meeting ID, or organization line. Reject inherited non-English navigation labels. Every visible operational fact must come from the current approved source.
