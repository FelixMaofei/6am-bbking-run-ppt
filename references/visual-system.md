# Visual System For 6AM BBKING Run Decks

## Character

Make the deck feel like an English-speaking online Toastmasters meeting at daybreak: fresh, focused, warm, international, and operationally calm. Avoid the mood of an evening banquet, physical conference room, commercial event, or generic technology conference.

## Palette

- Loyal Blue: `#004165`
- True Maroon: `#772432`
- Cool Gray: `#A9B2B1`
- Happy Yellow: `#F2DF74`
- Warm dawn paper: `#FFF8E8`
- Dawn orange accent: `#F6A04D`
- Deep ink: `#08283B`

Keep the official palette as the anchor. Use dawn orange or soft sky tones as support without reducing contrast.

## Brand Asset Boundary

This Skill carries no Toastmasters logo binary. Use an official asset only when the user supplies an authorized copy. Keep it local, preserve its clear space and aspect ratio, and never redraw, recolor, crop, distort, or add effects. If none is supplied, use a restrained text-only club identity.

## Fixed Stage

- Author every slide at exactly `1920px x 1080px` inside one `.deck-stage` or equivalent.
- Scale the entire stage to fit the viewport; never reflow internal slide geometry.
- Switch slides with `.active` or `.visible` using visibility, opacity, and pointer events.
- Keep safe margins of at least `80px`.
- Use one navigation shell, one counter, one fullscreen action, one live stopwatch, and one unique storage key.

## Typography

- Choose a distinctive, highly readable sans-serif stack that remains available offline.
- Keep titles short, large, and consistently cased.
- Do not use viewport-based slide font sizes, negative letter spacing, handwriting, retro script, or decorative display faces.
- Keep bilingual nicknames secondary.
- Split content rather than reducing body text below comfortable projection size.

## Slide Patterns

- **Cover:** one sunrise or global-online cue, club identity, topic, and restrained metadata.
- **Role transition:** strong segment title with clear speaker/owner and time token.
- **Speech:** title first, speaker second, project/timing third. Treat equal speakers fairly.
- **Workshop:** preserve the speaker's supplied visual language inside a clearly bounded segment.
- **Rules / voting:** use a small set of flat cards; avoid cards inside cards.
- **Closing:** minimal, confident, and specific to the current meeting.

## Stopwatch

- Keep the stopwatch in stable presentation chrome outside the authored slide geometry.
- Make `00:00` readable from the operator's screen without competing with the slide.
- Distinguish running and paused states through more than color.
- Label click/tap, double-click/double-tap, and keyboard behavior through title or accessible text.
- Prevent the control from triggering navigation.

## Online And Morning Cues

Prefer sunrise light, a horizon, microphones or headsets, clean dialogue shapes, or a subtle global connection motif. Do not imply a physical venue without current source evidence.

## Navigation And Accessibility

- Use English labels: `Previous`, `Next`, `Fullscreen`, `Timer`, and `Slide N of M`.
- Support keyboard navigation and visible focus states.
- Do not carry essential meaning only through color.
- Honor `prefers-reduced-motion`.
- Keep controls unobtrusive during projection and functional from `file://`.

## Visual QA

- Club identity is visible and correct.
- Every name, title, time, role, and sequence matches approved truth.
- The fixed stage remains 16:9 at `1280x720` and a narrow viewport.
- No clipping, collision, tiny text, blank stage, remote asset, or missing relative file appears.
- The stopwatch remains usable while paused, running, changing slides, entering fullscreen, reloading, and resetting.
- Supporting content returns cleanly to the main run.
