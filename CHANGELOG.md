# Changelog

All notable changes to the todo.txt.d specification are documented here.
This changelog is intended for frontend implementers and coding agents —
if you're updating a frontend to match a newer spec version, read the
relevant version section to understand exactly what changed.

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
