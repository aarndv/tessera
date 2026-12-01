# Product and requirements

## First users and problem

The first user is an organizer of a small conference, workshop day, or community event who must place sessions into limited rooms and time slots. They need to account for speaker collisions, room availability, capacity, and session restrictions. A spreadsheet can record these facts but makes it easy to miss a collision and hard to explain why a proposed change fails. Attendees and speakers receive the exported timetable; they do not edit it in the first release.

## First-release scope

- A single-user, local browser interface for one event at a time, with no account or server.
- Enter rooms, dated time slots, sessions, speakers, room availability, placement restrictions, and preferences. Import a saved Tessera JSON file to resume work.
- Generate and compare several valid proposals when possible. Show unscheduled sessions and concrete blockers when search stops without a complete schedule.
- Inspect a room-by-time grid and session list; move or lock a session, recheck the entire timetable, and regenerate around locks.
- Save an editable JSON file and export a selected, valid timetable as CSV.

The first release excludes multi-day travel time, recurring events, registration, ticketing, live collaboration, automatic publication, and calendar sync. A session occupies one room for a whole number of contiguous slots. All slots have the same duration and use the event's stated time zone. Capacity is a minimum requirement, not an attendance prediction.

## Workflow requirements

| Step | Required behavior |
| --- | --- |
| Set up | Enter event name, time zone, dated slots, and rooms with capacity. Mark room-slot unavailability. Show field-level errors for bad times, duplicate IDs, missing references, and invalid durations. |
| Add sessions | Enter title, duration in slots, expected audience size, and speakers. Optionally restrict allowed rooms or starts and mark session-slot unavailability. |
| Set preferences | Give optional preferred starts or rooms and weights. Label these as preferences, not validity rules. |
| Generate | Search for complete schedules satisfying all hard rules. Show distinct proposals, scores, score reasons, and whether a search limit was reached. |
| Inspect | Show each placement's room, start, and end. Name every detected violation in an imported or manually edited proposal; label that proposal invalid. |
| Adjust | Move or lock a placement and recheck the whole timetable. Never silently move a locked session. Allow a change to be undone or discarded before saving. |
| Finish | Save inputs and current placements to JSON. Export a complete valid timetable to CSV with session, speakers, room, start, and end. |

### Hard rules

Every session has exactly one placement in a complete schedule. Its duration spans consecutive event slots. A room holds at most one session per slot; a speaker appears in at most one session per slot. A room must be available for every occupied slot, meet capacity, and belong to the session's allowed-room set when specified. A placement must use an allowed start when specified, avoid the session's unavailable slots, and respect any lock. These rules cannot be traded for preference points.

### Preferences

Preferred room and preferred start are weighted, optional requests. Among valid schedules, a proposal earns the sum of satisfied weights. Show satisfied and missed requests so an organizer can accept a lower score knowingly. Save weights and the tie-breaking rule to support reproducible scoring. Add further preference types after observing real use.

## Observable success criteria

- An organizer can enter a small event (for example, 10–30 sessions, 3–8 rooms, up to 12 slots), save it, reopen it, and recover the same data and placements.
- Every proposal marked valid passes the same hard-rule checker used for imports and manual edits. A conflict names the sessions, room or speaker, slot, and rule involved.
- On a feasible fixture the baseline finds a complete valid schedule within a documented budget. On an infeasible fixture it either proves infeasibility after complete search or reports that its limit was reached; it never calls a timed-out search infeasible.
- A user can compare proposals, make an invalid move, understand the conflict, reverse it, and export a valid CSV.
- Core entry, inspection, adjustment, and export work with keyboard navigation and readable status text. A usability check with organizers verifies that they can identify and fix a conflict without interpreting an unexplained score.

These are release acceptance targets, not claims that the implementation exists today.
