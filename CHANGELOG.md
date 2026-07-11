# Changelog

All notable changes to the todo.txt.d specification are documented here.
This changelog is intended for frontend implementers and coding agents —
if you're updating a frontend to match a newer spec version, read the
relevant version section to understand exactly what changed.

## [3.0.0] — 2026-07-11

**Breaking change:** Date values now optionally include time (`THH:MM`).

### Added

- **Optional time on date values:** All date fields (`completion_date`,
  `creation_date`, `due`, `scheduled`, `starting`, `updated`) now accept
  an optional `THH:MM` time component separated by `T`. Uses 24-hour
  format, no seconds, no timezone. Time is always local time.
  Date-only values (`YYYY-MM-DD`) remain fully valid and unchanged.

- **Sorting rules for dates with time:** Date-only values sort as `T00:00`
  (start of day). Tasks with time sort after date-only tasks on the
  same day.

- **Time-refinement existence filters in smart lists:** New `has time <field>`
  and `no time <field>` filters for date fields. `has time due` matches
  tasks whose `due` tag includes a `THH:MM` component; `no time due`
  matches tasks whose `due` tag is date-only.

- **Time-aware date anchors in smart lists:** The `date-value` production
  accepts an optional `THH:MM` suffix on anchors (`todayT14:00`,
  `2024-01-15T09:00`, `today + 3 T10:00`). Date-only anchors (without
  `time`) compare only the date portion of the task value. Time-aware
  anchors compare the full date+time.

- **Grouping by date fields:** `group by <date-field>` groups by the date
  portion only (ignoring time). Tasks on the same day land in the same
  group regardless of time.

- **Local time declaration:** Spec now explicitly states that times are
  local wall-clock time without timezone. Implementations must not attach
  or infer a timezone.

- **ROADMAP.md:** New file tracking deferred items (seconds granularity,
  timezone support, recurring tasks with time).

### Changed

- **`date` grammar in FORMAT.md:** `date` is now `date-only [ time ]`
  with `date-only = YYYY-MM-DD` and `time = "T" HH ":" MM`.
- **`date-value` grammar in LISTS.md:** Now accepts optional `time` after
  the anchor and optional offset.
- **Lenient parsing table:** New rows for malformed time suffixes
  (`T2:30`, `T14:30:00`, `T14:30Z`).
- **Parsing algorithm in LISTS.md:** Step 6 gains `has time` / `no time`
  classifier. Step 7 gains comparison mode rules (date-only vs date+time).

### Fixed

- **`tag-value` grammar in FORMAT.md:** `tag-value` now allows colon
  characters (`non-whitespace+` instead of `non-whitespace-non-colon+`)
  so that time-bearing values like `due:2024-04-15T17:00` can be parsed
  as tags. Values containing `:` (e.g., `time:14:30`) are now valid
  general tags.
- **`date-value` grammar in LISTS.md:** Added `SP?` around `+`/`-` offset
  operators to match the prose description.
- **`updated` recommendation in FORMAT.md:** Updated to acknowledge the
  optional time component.
- **ROADMAP.md:** Removed "Prefill with time" entry — the `date-value`
  grammar already supports time in prefill values for date fields.
- **Directory trees:** Made tree diagrams consistent across FORMAT.md,
  README.md, and LISTS.md. Added directory tree to examples/README.md.
- **Missing fixtures:** Added `valid/tag-starting-with-time.txt`,
  `edge-cases/duplicate-date-key-with-time.txt`, and
  `edge-cases/malformed-first-key-blocks-valid-second-with-time.txt`.
  Renamed `edge-cases/time-with-two-colons-not-a-tag.txt` to
  `edge-cases/general-tag-with-colon-in-value.txt` to reflect the
  updated `tag-value` grammar.

### Migration guide for frontends

1. **Date parsing:** Accept `YYYY-MM-DD[THH:MM]` in all date positions.
   Reject malformed time suffixes per lenient parsing rules (hour not
   two digits, seconds present, timezone suffix present).

2. **Date comparison:** When comparing dates, treat missing time as
   `T00:00` for sorting. For smart list comparisons, check whether the
   anchor is date-only or time-aware; compare accordingly.

3. **Smart list date-value:** Parse optional `THH:MM` after the anchor
   and optional offset. Determine comparison mode from the presence of
   `time` in the anchor.

4. **Existence filters:** Add `has time <field>` / `no time <field>`
   classifiers for date fields only. Ignore when applied to non-date
   fields per lenient parsing.

5. **Grouping:** Group by date portion only; ignore time component.

6. **Display:** Format dates with time as `YYYY-MM-DD HH:MM` (or
   locale-appropriate) in UI. The raw format in files is
   `YYYY-MM-DDTHH:MM`.

7. **Notifications/reminders:** Frontends that support
   notifications/reminders SHOULD use the time component when present
   to schedule alerts at the specified local time.

---

## [2.2.1] — 2026-05-29

### Added

- **Cumulative directory view (optional):** Frontends **MAY** treat
  directory nodes in the smart list sidebar as cumulative views,
  displaying the union of tasks from all `.list` files recursively
  contained within that directory, without duplicates. This is a
  non-normative recommendation; directory nodes remain
  organizational units with no filter logic of their own.

---

## [2.2.0] — 2026-04-20

### Added

- **Prefill directive for smart lists:** New `prefill FIELD VALUE` line
  form in `.list` files. Supported fields: `project`, `context`,
  `priority`, `due`, `scheduled`, `starting`. Projects and contexts
  accumulate across multiple declarations; other fields are scalar
  with first-wins semantics. Prefill is a frontend UX hint for
  populating defaults when creating a new task from the list's
  context — it has no effect on filter matching.

- **Absolute-date anchor in `date-value`:** The `date-value` production
  now accepts a literal `YYYY-MM-DD` anchor in addition to `today`, with
  the existing optional signed offset (e.g. `2026-12-31-3` = 3 days
  before 2026-12-31). Applies everywhere `date-value` appears — filter
  conditions and prefill declarations alike.

- **Template variables in prefill:** `prefill project` and
  `prefill context` values accept `{{dir}}` / `{{dir:N}}`, resolved the
  same way as filter values. Escape beyond `lists.d/` invalidates the
  whole list silently, matching existing behavior.

- **Parsing algorithm update:** Step 6 of LISTS.md's parsing algorithm
  gains a `prefill` classifier. New step 8 collects prefill
  declarations globally across OR blocks (first-wins for scalars;
  accumulate for lists).

- **Fixtures:** New valid fixtures `7 Work Inbox.list`, `8 This Week.list`,
  `9 Year End.list`, `ttd/new-bug.list`, and new invalid fixtures
  `invalid/prefill-unknown-field.list`,
  `invalid/prefill-malformed-date.list`,
  `invalid/prefill-duplicate-scalar.list`.

### Migration guide for frontends

1. **Parsers:** add a `prefill` branch to the line-classification step.
   Parsers that don't implement prefill may continue to ignore such
   lines (existing lenient-parsing behavior already tolerates unknown
   lines) — backward compatible.

2. **Date parsing:** accept `YYYY-MM-DD` as a `date-value` anchor in
   filter conditions. Strictly additive; no existing valid filter
   changes meaning.

3. **UIs with in-list task creation:** apply prefill on form
   initialization. Emit the declared `project`/`context` values as
   `+X` / `@X` tokens, `priority` as `(X) ` prefix, and date prefills
   as resolved `due|scheduled|starting:YYYY-MM-DD` tags. Prefill
   values are defaults — user edits freely before save.

4. **Frontends without in-list creation:** nothing to implement.

---

## [2.1.0] — 2026-04-16

### Added

- **`updated` date key:** New defined tag key `updated:YYYY-MM-DD` for
  tracking when a task was last modified or reviewed. Same value format
  and parsing rules as `due`, `scheduled`, and `starting`.

- **`updated` in smart lists:** `updated` is now a filterable and
  sortable field in LISTS.md — supports date comparison operators,
  existence filters (`has updated` / `no updated`), and `sort by` /
  `group by` directives.

- **Recommended frontend behavior:** New non-normative section in
  FORMAT.md recommending that frontends auto-set `updated` on task
  modification and provide a quick action for manual review bumps.

---

## [2.0.0] — 2026-04-13

**Breaking change:** The `order` frontmatter key has been removed from
smart lists.

### Added

- **Nested directory groups:** Subdirectories within `lists.d/` now
  define hierarchical groups for organizing smart lists. Groups can nest
  arbitrarily (e.g. `lists.d/work/ttd/v2/`). The directory name is used
  as the group's display name. `.list` files at the root of `lists.d/`
  remain ungrouped (top-level).

- **`{{dir}}` template variable:** Filter values can reference ancestor
  directory names using `{{dir}}` (immediate parent, same as `{{dir:0}}`)
  or `{{dir:N}}` (N levels up). Variables are resolved before filter
  evaluation. Resolution must not escape beyond `lists.d/` — if it does,
  the list is silently ignored. Variables may only appear in filter value
  positions (right-hand side of conditions).

- **Sidebar rendering recommendation:** New non-normative section
  suggesting a sidebar layout with pinned root-level lists, collapsible
  nested groups, and auto-generated project/context sections. Frontends
  may render however they choose.

- **EBNF grammar:** New `template-var` production added to `text-value`
  rule.

- **Parsing algorithm:** New step 3 for template variable resolution
  (subsequent steps renumbered 4–8).

### Removed

- **`order` frontmatter key:** Removed from the specification. Frontends
  decide how to order lists. Alphabetical filename ordering is suggested
  as a convention — users can control order with numeric filename prefixes
  (e.g. `1 Inbox.list`, `2 Today.list`). Existing `.list` files with
  `order` will parse without error (unknown keys are ignored), but the
  key has no defined meaning.

### Migration guide for frontends

1. **Stop reading `order`:** Remove any logic that sorts lists by the
   `order` frontmatter value. Replace with alphabetical filename sorting
   or your own ordering strategy.

2. **Support nested directories:** Scan `lists.d/` recursively for
   `.list` files. Subdirectories define groups — render them as
   collapsible sections in your sidebar.

3. **Resolve `{{dir}}` variables:** Before evaluating filters, scan the
   filter body for `{{dir}}` and `{{dir:N}}` patterns. Replace each with
   the ancestor directory name relative to `lists.d/`. If any variable
   would escape beyond `lists.d/`, skip the entire list silently.

4. **Root-level lists as pinned:** Consider rendering `.list` files
   directly in `lists.d/` (not in subdirectories) as pinned/primary
   lists at the top of the sidebar.

---

## [1.2.0] — 2026-04-13

### Added

- **`description` frontmatter key:** Optional human-readable summary of
  what a smart list filters for. Frontends may display it as a subtitle,
  tooltip, help text, or ignore it entirely. Fully backwards compatible —
  unknown frontmatter keys are already ignored by existing parsers.

---

## [1.1.0] — 2024

### Added

- **Smart lists specification (LISTS.md):** User-defined filter views
  stored as `.list` files in `lists.d/`. Supports date, priority, text,
  and done filters with DNF boolean logic (AND within blocks, OR between
  blocks). Includes `sort by` and `group by` directives.

- **Frontmatter:** `name` (required), `icon`, `order` keys for list
  metadata.

- **Date keys:** `due`, `scheduled`, `starting` key:value tags defined
  for tasks.

- **Migration script:** `migrate.py` for converting between `todo.txt`
  and `todo.txt.d` formats.

---

## [1.0.0] — 2024

### Added

- **Initial todo.txt.d specification:** Fork of todo.txt with
  directory-based storage model. Each task stored as an individual `.txt`
  file in `todo.txt.d/` for Syncthing-friendly sync.

- **Task format (FORMAT.md):** Identical to original todo.txt — priority,
  creation date, completion marker, projects (`+`), contexts (`@`),
  key:value tags.

- **`done.txt.d/` subdirectory:** Completed tasks moved here from the
  main directory.
