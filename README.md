# Tessera

Tessera is a planned local browser tool for small event organizers assigning sessions to rooms and times. It will help an organizer enter the event, find a valid timetable, see why placements conflict, adjust the result, and export it. Hard rules determine validity; preferences help compare valid schedules.

There is no application code yet. The first release targets one organizer and one event at a time. Schedules are saved in a versioned JSON file, with no account or hosted service required.

## Plan

- [Product and requirements](docs/product.md): users, scope, workflows, rules, and success criteria.
- [Data, technical, quality, and delivery plan](docs/implementation.md): file format, scheduling approaches, evaluation, tests, and milestones.

## Next implementation task

Implement the versioned file parser and validator, the pure hard-constraint checker, and focused tests using the format in the implementation plan. Keep this first code change independent of the browser interface and schedule search.
