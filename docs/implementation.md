# Data, technical, quality, and delivery plan

## Portable data format

Use one UTF-8 JSON file per event with required integer `schemaVersion: 1`. IDs are stable strings. Slots have ordered, dated ISO 8601 start and end times with explicit offsets; the event records an IANA time zone for display. Slots have equal duration and do not overlap. A multi-slot session may start only where its occupied slots are contiguous in time. No database or service is needed for the first release.

Illustrative v1 file (milestone 1 will formalize the schema):

```json
{
  "schemaVersion": 1,
  "event": {"name": "Community Day", "timeZone": "Asia/Manila"},
  "slots": [
    {"id": "s1", "start": "2027-03-06T09:00:00+08:00", "end": "2027-03-06T10:00:00+08:00"},
    {"id": "s2", "start": "2027-03-06T10:00:00+08:00", "end": "2027-03-06T11:00:00+08:00"}
  ],
  "rooms": [{"id": "hall", "name": "Hall", "capacity": 60, "unavailableSlotIds": []}],
  "speakers": [{"id": "speaker-a", "name": "Alex"}],
  "sessions": [{
    "id": "talk", "title": "Welcome", "durationSlots": 1,
    "expectedAudience": 40, "speakerIds": ["speaker-a"],
    "allowedRoomIds": [], "allowedStartSlotIds": [], "unavailableSlotIds": [],
    "preferences": [{"kind": "start", "slotId": "s1", "weight": 2}]
  }],
  "placements": [{"sessionId": "talk", "roomId": "hall", "startSlotId": "s1", "locked": false}]
}
```

An empty allowed list means unrestricted. `placements` may be partial while editing; a complete valid schedule requires one placement per session. Saving an invalid draft is allowed, but final CSV export requires a complete valid schedule. Reject malformed JSON, unsupported versions, invalid times or time zones, duplicate IDs, missing references, nonpositive capacity or duration, negative weights, and unknown preference types with actionable file paths. Do not silently coerce values. Include a session's locked placement in the file; reject a lock without a placement.

On import, validate structure and references first, then check placements. A structurally sound file with conflicting placements remains openable for correction: report room and speaker overlaps, unavailable slots, capacity and allowed-set failures, and missing placements. Each overlap names both sessions and the affected slot. A case with no valid schedule is a search result, not an invalid file. Preserve drafts, locks, and preferences across save/reopen. CSV is an output view, not the editable source.

## Application boundaries and search

1. **File boundary:** parse, validate, and serialize the versioned format without making scheduling decisions.
2. **Domain core:** derive occupied slots, enumerate legal placements, check every hard rule, and score preferences. Share these pure functions across import validation, manual edits, export gating, and search.
3. **Search:** accept validated data, locks, a seed, and a node budget; return proposals, an exhaustiveness status, and concrete candidate blockers.
4. **Browser interface:** edit inputs and proposals, show conflicts and scores, save locally, and create CSV. Keep the core independent of DOM APIs.

The baseline is bounded backtracking. Choose the unplaced session with the fewest currently legal placements; try placements in stable order, using a seed to vary order when requesting alternative proposals; prune on any hard-rule failure. Keep the best distinct complete schedules by preference score, with stable tie-breaking. Exhausting the finite tree with no solution proves infeasibility for the supplied input. Reaching the node limit means search is incomplete, even if it found some valid proposals. Show concrete blockers for candidate placements but do not call them a minimal explanation. A node budget makes fixed-seed results reproducible; record elapsed time separately.

An evolutionary search is an optional later experiment. It may explore preference tradeoffs and offer varied proposals on larger instances, but needs repair or penalty handling for hard constraints, adds tuning, and cannot prove infeasibility. Compare it only after the baseline works: use the same fixtures, hard-rule checker, preference score, machine, time budget, and seed set. Report the fraction of runs yielding a complete valid schedule, best and median score among valid schedules, elapsed time, and variability. Never compare an invalid high-scoring schedule with a valid one or claim global optimality from either method. Keep the evolutionary method only if results justify its complexity.

## Quality and evaluation

- Table-driven tests cover each hard rule, pairwise room and speaker collisions, boundary slots, multi-slot durations, locks, and a move that invalidates a previously valid schedule. Generated small cases can check that every result marked valid passes the shared checker.
- File tests cover round trips, Unicode names, unknown versions, duplicate IDs, bad references and times, malformed JSON, and a structurally valid draft with conflicting placements.
- Search tests use tiny cases with known complete enumeration: feasible, preference ties, no legal room, and a combined infeasible case. Assert deterministic output for a fixed seed and node budget, and that a stopped search reports an incomplete search rather than proven infeasibility.
- Accessibility checks cover labelled fields, keyboard-only entry and adjustment, visible focus, contrast, screen-reader conflict text, and status updates that do not rely on color or position alone. Use automated checks plus a manual keyboard and screen-reader pass through the main workflow.
- Evaluate with a small published fixture set and realistic organizer examples. Record instance size, seed, budget, validity, score, and runtime. Scores rank schedules only under the stated weights; an observed best score is not proof of global optimality.

## Ordered milestones

| Milestone | Acceptance criteria |
| --- | --- |
| 1. Format and rule core | Document a precise v1 schema; implement parser, serializer, legal-placement enumeration, hard-rule checker, and preference scorer. Tests cover invalid files, round trips, and every hard rule. |
| 2. Baseline search | Seeded bounded backtracking returns valid proposals with scores and reports exhaustive search, proven infeasibility, or limit reached accurately. Known small fixtures pass. |
| 3. Local editor | An organizer can create rooms, slots, speakers, and sessions; save and reopen a draft; inspect a grid and conflict list; and adjust or lock a placement with keyboard support. |
| 4. Proposals and export | The interface compares distinct proposals and preference reasons, regenerates around locks, and exports only a complete valid timetable to CSV. |
| 5. Release check | End-to-end fixtures, accessibility pass, and a short organizer usability check satisfy the [product success criteria](product.md). Document actual search limits and known constraints in the README. |

Each milestone is done when its acceptance criteria pass in automated checks where applicable, its user-facing workflow has been exercised manually, and the README or schema documentation reflects actual behavior. Add an evolutionary method only after baseline measurements show a concrete need.
