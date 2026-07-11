# Format Fixture Examples

This directory contains fixture files for testing todo.txt.d format implementations.

- **`valid/`** — Spec-compliant task files. A conforming parser must parse each file without errors and produce the field values documented below.
- **`edge-cases/`** — Valid inputs that commonly trip up implementations. A conforming parser must handle these correctly per FORMAT.md.
- **`invalid/`** — Inputs that trigger lenient parsing. A conforming parser must not throw or abort — it must apply lenient parsing and return a best-effort result per FORMAT.md "Lenient Parsing" and "Duplicate Keys" sections.

Both `valid/` and `edge-cases/` are spec-compliant directories: they contain only `.txt` files and a `done.txt.d/` subdirectory. `invalid/` contains files with malformed task content that triggers lenient parsing; the directory structure itself is not special.

~~~
examples/
├── valid/
│   ├── creation-date-no-priority.txt
│   ├── creation-date-with-time.txt
│   ├── done.txt.d/
│   │   ├── completed-basic.txt
│   │   ├── completed-with-both-dates.txt
│   │   └── completed-with-time.txt
│   ├── priority-creation-date-description.txt
│   ├── tag-due.txt
│   ├── tag-due-with-time.txt
│   ├── tag-scheduled.txt
│   ├── tag-scheduled-with-time.txt
│   ├── tag-starting.txt
│   ├── tag-updated.txt
│   ├── tag-updated-with-time.txt
│   └── ...
├── edge-cases/
│   ├── done.txt.d/
│   │   └── completed-with-metadata.txt
│   ├── duplicate-date-key.txt
│   ├── general-tag-with-colon-in-value.txt
│   └── ...
├── invalid/
│   ├── creation-date-malformed-time.txt
│   ├── due-key-malformed-time-hour.txt
│   ├── due-key-malformed-time-seconds.txt
│   ├── due-key-malformed-time-timezone.txt
│   └── ...
└── lists.d/
    ├── 1 Today.list
    ├── 2 Inbox.list
    ├── 3 Upcoming.list
    ├── 4 All.list
    ├── 5 High Priority This Week.list
    ├── 6 Work Calls.list
    ├── 7 Work Inbox.list
    ├── 8 This Week.list
    ├── 9 Year End.list
    ├── 10 Today Until Noon.list
    ├── 11 Evening Tasks.list
    ├── invalid/
    │   ├── dir-out-of-range.list
    │   ├── empty-body.list
    │   ├── missing-name.list
    │   ├── prefill-duplicate-scalar.list
    │   ├── prefill-malformed-date.list
    │   └── prefill-unknown-field.list
    └── ttd/
        ├── bugs.list
        ├── features.list
        └── new-bug.list
~~~

## File Index

| File | Category | Spec Rule |
|------|----------|-----------|
| `valid/priority-only.txt` | valid | priority: uppercase letter in `(A)` format at start of line, e.g. `(A)` through `(Z)` |
| `valid/creation-date-no-priority.txt` | valid | creation_date: appears at start of line when no priority |
| `valid/priority-and-creation-date.txt` | valid | priority appears directly before creation_date |
| `valid/priority-creation-date-description.txt` | valid | full incomplete task with priority, creation_date, project, context |
| `valid/single-project.txt` | valid | projects: `+token` preceded by a space |
| `valid/single-context.txt` | valid | contexts: `@token` preceded by a space |
| `valid/multiple-projects-and-contexts.txt` | valid | multiple projects and contexts in one task |
| `valid/tag-due.txt` | valid | tags: `due:YYYY-MM-DD` |
| `valid/tag-scheduled.txt` | valid | tags: `scheduled:YYYY-MM-DD` (also contains `due:`) |
| `valid/tag-starting.txt` | valid | tags: `starting:YYYY-MM-DD` (also contains `due:`) |
| `valid/tag-updated.txt` | valid | tags: `updated:YYYY-MM-DD` (also contains `due:`) |
| `valid/tag-due-with-time.txt` | valid | tags: `due:YYYY-MM-DDTHH:MM` with optional time |
| `valid/tag-scheduled-with-time.txt` | valid | tags: `scheduled:YYYY-MM-DDTHH:MM` |
| `valid/tag-updated-with-time.txt` | valid | tags: `updated:YYYY-MM-DDTHH:MM` |
| `valid/tag-starting-with-time.txt` | valid | tags: `starting:YYYY-MM-DDTHH:MM` with optional time |
| `valid/creation-date-with-time.txt` | valid | creation_date: `YYYY-MM-DDTHH:MM` with time at start of line |
| `valid/done.txt.d/completed-with-time.txt` | valid | done: `x` prefix with completion date including time |
| `valid/multiple-tags.txt` | valid | multiple defined date tags in one task |
| `valid/no-metadata.txt` | valid | plain description with no structured fields |
| `valid/project-at-start-of-description.txt` | valid | projects: `+token` at the very start of description (no preceding space) |
| `valid/context-at-start-of-description.txt` | valid | contexts: `@token` at the very start of description (no preceding space) |
| `valid/done.txt.d/completed-basic.txt` | valid | done: `x` prefix with date sets `done: true`; no creation_date |
| `valid/done.txt.d/completed-with-both-dates.txt` | valid | done: `x` prefix sets `done: true`; both completion_date and creation_date present |
| `edge-cases/email-contains-at-sign.txt` | edge-case | contexts: `@` preceded by non-space is not a context |
| `edge-cases/plus-sign-in-math.txt` | edge-case | projects: `+` not preceded by space is not a project |
| `edge-cases/priority-z.txt` | edge-case | priority: `Z` is a valid priority (full A–Z range) |
| `edge-cases/description-starts-with-x-not-complete.txt` | edge-case | done: `x` not followed by a space is not a completion marker |
| `edge-cases/general-tag-with-colon-in-value.txt` | edge-case | tags: general tag (`time:HH:MM`) with colon in value is a valid tag since v3.0.0; not a defined date-value key |
| `edge-cases/duplicate-date-key.txt` | edge-case | duplicate keys: first valid occurrence is parsed; second stays in description |
| `edge-cases/malformed-first-key-blocks-valid-duplicate.txt` | edge-case | duplicate keys: malformed first occurrence consumes the key; subsequent valid-looking occurrence stays in description |
| `edge-cases/duplicate-date-key-with-time.txt` | edge-case | duplicate keys: first time-bearing `due:` is parsed; second time-bearing `due:` stays in description |
| `edge-cases/malformed-first-key-blocks-valid-second-with-time.txt` | edge-case | duplicate keys: malformed first time-bearing `due:` (hour not two digits) consumes the key; valid-looking second `due:` stays in description |
| `edge-cases/done.txt.d/completed-with-metadata.txt` | edge-case | done: completion_date, creation_date, project, context, and tag all present |
| `invalid/priority-lowercase.txt` | invalid | lenient parsing: lowercase `(b)` not parsed as priority; stays in description |
| `invalid/priority-not-at-start.txt` | invalid | lenient parsing: `(A)` not at start of line; not parsed as priority |
| `invalid/due-key-non-date-value.txt` | invalid | lenient parsing: `due` is a defined date-value key; `next-week` is not a valid date; token stays in description |
| `invalid/due-key-malformed-time-hour.txt` | invalid | lenient parsing: `due` is a defined date-value key; `T2:30` hour not two digits; token stays in description |
| `invalid/due-key-malformed-time-seconds.txt` | invalid | lenient parsing: `due` is a defined date-value key; `T14:30:00` seconds present; token stays in description |
| `invalid/due-key-malformed-time-timezone.txt` | invalid | lenient parsing: `due` is a defined date-value key; `T14:30Z` timezone suffix; token stays in description |
| `invalid/due-key-partial-date.txt` | invalid | lenient parsing: `due:2024-13` does not match `YYYY-MM-DD` pattern; token stays in description |
| `invalid/creation-date-malformed-time.txt` | invalid | lenient parsing: creation date `2024-01-15T2:30` hour not two digits; token stays in description |
| `invalid/completion-marker-uppercase.txt` | invalid | lenient parsing: uppercase `X` not a completion marker; parsed as incomplete task |
| `invalid/completion-date-missing.txt` | invalid | lenient parsing: `x` without a date; parsed as incomplete task |
| `invalid/creation-date-wrong-format.txt` | invalid | lenient parsing: `01-15-2024` is not `YYYY-MM-DD` format (year must come first); token stays in description |
| `invalid/malformed-first-due-key-blocks-valid-second.txt` | invalid | lenient parsing + duplicate keys: malformed first `due:` consumes the key; valid-looking second `due:` stays in description |

## Smart List Fixtures

The `lists.d/` directory contains fixture files for testing smart list
(`.list` format) implementations. See `LISTS.md` for the full specification.

- **`lists.d/`** — Spec-compliant list definitions. A conforming parser must parse each file without errors and produce the filter/directive structures documented below.
- **`lists.d/ttd/`** — A grouped list subdirectory. Files here are rendered as a collapsible group named after the directory (`ttd`). They demonstrate the `{{dir}}` template variable.
- **`lists.d/invalid/`** — Inputs that trigger lenient parsing. A conforming parser must not throw or abort.

### Filename-Based Ordering

Root-level `.list` files use numeric prefixes to control their display order in the sidebar:

```
1 Today.list
2 Inbox.list
3 Upcoming.list
...
```

Frontends sort lists alphabetically by filename, so the numeric prefix determines display order without requiring an `order` frontmatter key. This is a convention, not a spec requirement — any filename is valid.

### Grouped Lists and `{{dir}}`

Subdirectories of `lists.d/` define list groups. The directory name becomes the group's display name. `.list` files inside are rendered as children of that group.

The `{{dir}}` template variable resolves to the name of the immediate parent directory at evaluation time. This lets a single list definition be reused across groups:

```
project includes {{dir}}
```

In `lists.d/ttd/bugs.list`, `{{dir}}` resolves to `ttd`, so this becomes `project includes ttd`. The same file placed in `lists.d/work/` would match `project includes work` instead.

See `LISTS.md` § "Template Variables" for the full `{{dir:N}}` syntax.

### Prefill

Prefill declarations (`prefill FIELD VALUE`) specify defaults for new
tasks created from a list's context. See `LISTS.md` § "Prefill" for
the full specification. Prefill has no effect on filter matching —
it's a frontend UX hint.

Fixtures exercise:

- Multiple list-valued declarations (`prefill project`, `prefill context`).
- Scalar fields with first-wins semantics (`prefill priority`,
  `prefill due`, etc.).
- Template variables in prefill values (`prefill project {{dir}}`).
- Absolute `YYYY-MM-DD` date anchors with offsets.
- Lenient parsing: unknown fields, malformed values, duplicate scalars.

| File | Category | Spec Rule |
|------|----------|-----------|
| `lists.d/1 Today.list` | valid | DNF with OR: two blocks, date comparison `due <= today` and `scheduled <= today`, sort directives |
| `lists.d/2 Inbox.list` | valid | AND block: three existence filters `no due`, `no scheduled`, `no starting`, sort directives |
| `lists.d/3 Upcoming.list` | valid | DNF with OR: three blocks, date comparison `> today`, sort and group directives |
| `lists.d/4 All.list` | valid | done filter: `not done`, sort directives (`updated` primary, `creation_date` fallback) |
| `lists.d/5 High Priority This Week.list` | valid | AND block: date offset `today + 7` with priority operator `above`, sort and group directives |
| `lists.d/6 Work Calls.list` | valid | AND block: text operators `includes` on project and context fields, sort directive |
| `lists.d/ttd/bugs.list` | valid | grouped list: `project includes {{dir}}` resolves to `project includes ttd`; `context includes bug` |
| `lists.d/ttd/features.list` | valid | grouped list: `project includes {{dir}}` resolves to `project includes ttd`; `context includes feat` |
| `lists.d/invalid/missing-name.list` | invalid | lenient parsing: no `name` in frontmatter; frontend falls back to filename |
| `lists.d/invalid/unknown-filter.list` | invalid | lenient parsing: unrecognized filter line skipped; valid filters still apply |
| `lists.d/invalid/dir-out-of-range.list` | invalid | template variables: `{{dir:2}}` from within `lists.d/invalid/` exceeds `lists.d/` boundary; list is silently ignored |
| `lists.d/invalid/empty-body.list` | invalid | lenient parsing: no filter conditions; matches no tasks |
| `lists.d/7 Work Inbox.list` | valid | prefill: multiple project/context declarations |
| `lists.d/8 This Week.list` | valid | prefill: scalar priority and date-value prefill |
| `lists.d/9 Year End.list` | valid | prefill: absolute `YYYY-MM-DD` anchor with negative offset (filter + prefill) |
| `lists.d/ttd/new-bug.list` | valid | prefill: `{{dir}}` template variable in prefill value |
| `lists.d/10 Today Until Noon.list` | valid | time-aware: `due <= todayT12:00` and `scheduled <= todayT12:00` with OR, sort directive |
| `lists.d/11 Evening Tasks.list` | valid | time-refinement: `has time due` and `has time scheduled` with OR, sort and group directives |
| `lists.d/invalid/prefill-unknown-field.list` | invalid | lenient parsing: unknown `prefill` field ignored; valid prefill still applies |
| `lists.d/invalid/prefill-malformed-date.list` | invalid | lenient parsing: malformed prefill `date-value` discarded; does NOT consume first-wins slot |
| `lists.d/invalid/prefill-duplicate-scalar.list` | invalid | lenient parsing: duplicate valid scalar prefill — first wins, second ignored |
