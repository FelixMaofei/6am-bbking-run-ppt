# Meeting Input Contract

Use one UTF-8 JSON object as the operational truth. See `examples/meeting.example.json` for a complete anonymous example.

## Required Top-Level Fields

- `club_name`: exactly `6AM BBKING Advanced Toastmasters Club`
- `meeting_label`: current meeting number or label
- `meeting_format`: `Standard`, `Speech Marathon`, `Workshop`, `Contest`, or another explicit label
- `date`: ISO `YYYY-MM-DD`
- `weekday`: weekday agreeing with the ISO date
- `meeting_time`: same-day `HH:MM-HH:MM` window
- `topic`
- `meeting_manager`
- `sections`: non-empty ordered array

Optional display fields include `word_of_day`, `timezone`, `quote`, `meeting_id`, timer rules, and user-approved club details. Omit an optional module cleanly rather than inserting a placeholder.

## Section And Row Shape

Each section contains:

    {
      "title": "Prepared Speeches",
      "rows": []
    }

Each row requires:

- `start`: `HH:MM`, continuous with the prior row
- `activity`: exact visible or operational label
- `duration`: positive integer minutes
- `role_taker`: required unless `owner_required` is `false`

Optional row fields:

- `role_key`: stable role identity used to detect conflicting owners
- `kind`: `prepared_speech`, `prepared_speech_evaluation`, `internal_handoff`, or another explicit module
- `speech_index`: positive integer linking a speech and its evaluation
- `requires_evaluation`: defaults to `true` for prepared speeches
- `visible_on_poster`: defaults to `true`
- `owner_required`: defaults to `true`
- `details`: supplied title, project, timing, interviewer, evaluator, or other approved content

An `internal_handoff` must set both `visible_on_poster: false` and `owner_required: false`. It affects timing but must not become a slide.

## Validation

Run:

    python3 <skill-dir>/scripts/validate_meeting.py /absolute/path/to/meeting.json

The validator checks required fields, unresolved markers, ISO date and weekday, row continuity, declared end, role-owner consistency, hidden handoffs, and speech/evaluation mapping.

After any factual correction, update the JSON, regenerate the user-readable content truth, receive user approval, and rerun validation before editing the final deck.
