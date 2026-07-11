# Roadmap

Future features under consideration for the todo.txt.d specification.
Items are listed in no particular order; inclusion does not guarantee
implementation.

## Proposed

### Seconds granularity

Add `THH:MM:SS` as an optional extension to the time format. Rejected
for 3.0.0 as overkill for a todo list, but may be revisited if use
cases emerge.

### Timezone support

Add an optional timezone offset suffix (e.g., `T14:30+05:30` or
`T14:30Z`). Rejected for 3.0.0 — times are local wall-clock time only.
May be revisited if cross-timezone collaboration workflows demand it.

### Recurring tasks

Support for recurring/repeating tasks (e.g., `recur:weekly`).
Would interact with time support if recurring at specific times.

### Time-only keys

Standalone `time:HH:MM` tag for associating a time with the nearest
date tag on the same line. Rejected in 3.0.0 design phase due to
ambiguity (which date does the time apply to?). The chosen approach
bakes time into the date value itself.

## Not Planned

### Relative date values

Human-readable date values like `today`, `tomorrow`, `next week` in
task bodies. These remain invalid — dates must use `YYYY-MM-DD` format.
Smart list filters are where relative dates (`today + 7`) live.