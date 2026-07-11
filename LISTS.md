# Smart Lists Specification

**Version:** 3.0.0

Smart lists are user-defined filter views stored as `.list` files in
the `lists.d/` subdirectory of a todo.txt.d task directory. Frontends
read these files to populate their sidebar with filtered task lists
that are consistent across all devices and implementations.

This spec is written for two audiences: **users** who want to create
or edit list files by hand, and **AI coding agents** implementing
frontends that need to parse this format. Every rule is explicit and
unambiguous — an agent should be able to produce a correct parser from
this document alone.

## Grammar

~~~ebnf
list-file       = frontmatter-block body ;

frontmatter-block = "---" LF { frontmatter-line } "---" LF ;
frontmatter-line  = key ":" SP value LF ;
key               = non-whitespace-non-colon+ ;
value             = (* any characters until LF *) ;

body            = [ { filter-block OR-separator } filter-block ] ;
OR-separator    = "OR" LF ;

filter-block    = { line } ;
line            = filter-line | directive-line | prefill-line | comment-line | blank-line ;

filter-line     = comparison | existence | time-existence | done-filter ;
comparison      = field SP comp-operator SP date-value
                | field SP priority-operator SP LETTER
                | field SP text-operator SP text-value ;
existence       = ( "has" | "no" ) SP field ;
time-existence  = ( "has time" | "no time" ) SP field ;
done-filter     = "done" | "not done" ;

comp-operator   = "=" | "<" | "<=" | ">" | ">=" ;
priority-operator = "=" | "above" | "below" ;
text-operator   = "includes" | "excludes" ;

date-value      = date-anchor [ SP? ( "+" | "-" ) SP? INTEGER ] [ SP? time ] ;
date-anchor     = "today" | DATE ;
DATE            = DIGIT DIGIT DIGIT DIGIT "-" DIGIT DIGIT "-" DIGIT DIGIT ;
time            = "T" DIGIT DIGIT ":" DIGIT DIGIT ;
text-value      = template-var
                | non-whitespace { SP | non-whitespace } ;
template-var    = "{{dir}}" | "{{dir:" INTEGER "}}" ;

directive-line  = sort-directive | group-directive ;
sort-directive  = "sort by" SP field [ SP direction ] ;
group-directive = "group by" SP field [ SP direction ] ;
direction       = "asc" | "desc" ;

prefill-line    = "prefill" SP prefill-field SP prefill-value LF ;
prefill-field   = "project" | "context" | "priority"
                | "due" | "scheduled" | "starting" ;
prefill-value   = text-value         (* when prefill-field = "project" or "context" *)
                | LETTER             (* when prefill-field = "priority" *)
                | date-value ;       (* when prefill-field = "due", "scheduled", or "starting" *)

comment-line    = "#" (* any characters until LF *) ;
blank-line      = LF ;

field           = "due" | "scheduled" | "starting" | "updated"
                | "creation_date" | "priority" | "project" | "context"
                | "description" | "done" ;

non-whitespace  = (* any character except SP, TAB, CR, LF *) ;

SP              = " " ;
LF              = "\n" ;
line-ending     = LF | CRLF ;
CRLF            = "\r\n" ;
INTEGER         = DIGIT+ ;
DIGIT           = "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9" ;
LETTER          = "A" | "B" | "C" | "D" | "E" | "F" | "G" | "H" | "I"
                | "J" | "K" | "L" | "M" | "N" | "O" | "P" | "Q" | "R"
                | "S" | "T" | "U" | "V" | "W" | "X" | "Y" | "Z" ;
~~~

The `prefill-value` alternative is determined by the preceding `prefill-field`.
The grammar is context-sensitive on that field: parsers must select
`text-value` for `project` and `context`, `LETTER` for `priority`, and
`date-value` for `due`, `scheduled`, and `starting`. Alternatives are not
ordered — a single uppercase letter matches both `text-value` and `LETTER`,
and the field value disambiguates which production applies.

Files must be UTF-8 encoded. Parsers must accept both LF and CRLF line
endings. The grammar uses `LF` for brevity; read it as `line-ending`
throughout.

## Frontmatter

The frontmatter block is delimited by `---` on its own line. It contains
simple `key: value` pairs, one per line. No nesting, no arrays, no
quoting rules.

| Key           | Type    | Required | Description |
|---------------|---------|----------|-------------|
| `name`        | string  | yes      | Display name shown in the frontend sidebar |
| `icon`        | string  | no       | Emoji or text label for the list |
| `description` | string  | no       | Human-readable summary of what this list filters for |

Frontends decide how to order lists within the sidebar. One approach is
to rely on alphabetical filename ordering, which lets users control
display order with numeric prefixes (e.g. `1 Inbox.list`, `2 Today.list`,
`3 Upcoming.list`).

The `description` should summarize the list's filtering behavior in plain
language. When filter conditions change, the description should be updated
to match. Frontends may display the description however they choose
(subtitle, tooltip, help text) or ignore it entirely.

Unknown frontmatter keys are ignored.

## Boolean Logic

Filter conditions use Disjunctive Normal Form (DNF):

- Consecutive filter lines within a block are **AND**'d — a task must
  match all conditions in the block.
- Blocks separated by a line containing only `OR` are **OR**'d — a task
  must match at least one block.

A task matches the list if **any block** has **all its conditions**
evaluate to true.

~~~
due <= today
OR
scheduled <= today
~~~

Means: `(due <= today) OR (scheduled <= today)`.

~~~
no due
no scheduled
no starting
~~~

Means: `(no due) AND (no scheduled) AND (no starting)`.

## Filter Conditions

### Date fields

| Field           | Comparison operators     | Existence forms                           | Time-refinement forms                     |
|-----------------|--------------------------|-------------------------------------------|-------------------------------------------|
| `due`           | `=` `<` `<=` `>` `>=`   | `has due`, `no due`                       | `has time due`, `no time due`             |
| `scheduled`     | `=` `<` `<=` `>` `>=`   | `has scheduled`, `no scheduled`           | `has time scheduled`, `no time scheduled` |
| `starting`      | `=` `<` `<=` `>` `>=`   | `has starting`, `no starting`             | `has time starting`, `no time starting`   |
| `updated`       | `=` `<` `<=` `>` `>=`   | `has updated`, `no updated`               | `has time updated`, `no time updated`     |
| `creation_date` | `=` `<` `<=` `>` `>=`   | `has creation_date`, `no creation_date`   | `has time creation_date`, `no time creation_date` |

Date values use the grammar:

~~~
date_value  = date_anchor [ ( "+" | "-" ) INTEGER ] [ time ]
date_anchor = "today" | YYYY-MM-DD
time        = "T" HH ":" MM
~~~

- `today` — the current date at evaluation time.
- `YYYY-MM-DD` — a literal calendar date anchor (e.g. `2026-12-31`).
- `today + 7` — 7 days from now.
- `today - 14` — 14 days ago.
- `2026-12-31 - 3` — 3 days before 2026-12-31.
- `todayT09:00` — today at 9:00 AM (time-aware anchor).
- `today - 1 T09:00` — yesterday at 9:00 AM.
- `2026-12-31T18:00` — December 31, 2026 at 6:00 PM.

Spaces around `+` and `-` are optional: `today+7`, `today + 7`, and
`2026-12-31-3` are all valid. Spaces before `T` are optional: `todayT09:00`
and `today T09:00` are both valid.

### Anchor resolution and comparison mode

An anchor without a `time` component is **date-only**. Comparisons
against a date-only anchor compare only the date portion (`YYYY-MM-DD`)
of the task's date value. The time component on the task value, if
present, is ignored.

An anchor with a `time` component is **time-aware**. Comparisons
against a time-aware anchor compare the full date+time of the task's
date value. A task value without time is treated as `T00:00` (start of
day) for comparison.

| Filter                    | Resolves to            | Comparison mode |
|---------------------------|------------------------|-----------------|
| `due = today`             | date `2026-07-11`      | Date-only       |
| `due <= today`            | date `2026-07-11`      | Date-only       |
| `due <= today + 7`        | date `2026-07-18`      | Date-only       |
| `due < today - 1`         | date `2026-07-10`      | Date-only       |
| `due <= todayT14:00`      | datetime `2026-07-11T14:00` | Date+time  |
| `due > todayT09:00`       | datetime `2026-07-11T09:00` | Date+time  |
| `due = 2024-01-15`        | date `2024-01-15`      | Date-only       |
| `scheduled = 2024-01-15T09:00` | datetime `2024-01-15T09:00` | Date+time |
| `due > today + 7 T12:00`  | datetime `2026-07-18T12:00` | Date+time  |

**Date-only comparison examples:**

- `due <= today` — matches all tasks due today regardless of time,
  plus all overdue tasks. A task `due:2024-01-15T10:00` matches on
  2024-01-15 because only the date portion (`2024-01-15`) is compared.
- `due < today` — matches tasks due yesterday or earlier. Does NOT
  match tasks due today (any time).
- `due = 2024-01-15` — matches both `due:2024-01-15` and
  `due:2024-01-15T10:00` (date portion equality).

**Time-aware comparison examples:**

- `due <= todayT14:00` — matches tasks due today at or before 2:00 PM.
  A task `due:2024-01-15` (date-only) is treated as `T00:00` and matches
  (`00:00 <= 14:00`).
- `due > todayT09:00` — matches tasks due today after 9:00 AM. A task
  `due:2024-01-15` (date-only, `T00:00`) does NOT match
  (`00:00 > 09:00` is false).

### Time-refinement existence filters

Date fields support two additional existence forms:

- `has time <field>` — the date field exists and includes a `THH:MM`
  component. Implies `has <field>`.
- `no time <field>` — the date field exists but is date-only (no
  `THH:MM`). Implies `has <field>`.

`has time` and `no time` only apply to date fields (`due`, `scheduled`,
`starting`, `updated`, `creation_date`). When applied to non-date fields
(e.g., `has time project`), implementations ignore the line per lenient
parsing.

~~~
has time due
no time starting
# Means: task has a due date with time, AND a starting date without time.
~~~

### Priority field

| Field      | Operators            | Value | Existence forms                |
|------------|----------------------|-------|--------------------------------|
| `priority` | `=` `above` `below`  | A–Z   | `has priority`, `no priority`  |

- `priority = A` — exactly priority A.
- `priority above C` — priority A or B (letters before C).
- `priority below C` — priority D through Z (letters after C).

### Text fields

| Field         | Operators              | Value              | Existence forms              |
|---------------|------------------------|--------------------|------------------------------|
| `project`     | `includes` `excludes`  | text (without `+`) | `has project`, `no project`  |
| `context`     | `includes` `excludes`  | text (without `@`) | `has context`, `no context`  |
| `description` | `includes` `excludes`  | text               | —                            |

Text matching is case-insensitive.

### Done field

- `done` — matches completed tasks.
- `not done` — matches incomplete tasks.

If no `done` / `not done` filter is specified, the list defaults to
showing only incomplete tasks (`not done` is implied). Frontends only
scan `todo.txt.d/` (not `done.txt.d/`) unless a `done` condition is
present. When `done` is present, frontends must also scan `done.txt.d/`.

## Template Variables

Filter values can reference ancestor directory names using the `{{dir}}`
template variable. Variables are resolved **before** filter evaluation.

### Syntax

- `{{dir}}` — name of the immediate parent directory (equivalent to
  `{{dir:0}}`).
- `{{dir:0}}` — same as `{{dir}}`.
- `{{dir:N}}` — name of the ancestor N levels up from the immediate
  parent, where N is a non-negative integer.

### Resolution

For a file at `lists.d/work/ttd/v2/bugs.list`:

| Variable               | Resolves to |
|------------------------|-------------|
| `{{dir}}` / `{{dir:0}}` | `v2`       |
| `{{dir:1}}`            | `ttd`       |
| `{{dir:2}}`            | `work`      |
| `{{dir:3}}`            | invalid — exceeds `lists.d/` boundary |

### Where variables can appear

In filter value positions — the right-hand side of filter conditions —
and in `prefill project` / `prefill context` values:

~~~
project includes {{dir:1}}
context includes {{dir}}
prefill project {{dir}}
~~~

Variables must not appear in frontmatter, sort/group directives, field
names, operators, or in `prefill priority` / `prefill due` /
`prefill scheduled` / `prefill starting` values.

### Error handling

Resolution must not escape beyond `lists.d/`. If `{{dir:N}}` references
a level beyond the `lists.d/` boundary, the list is invalid. Frontends
must not crash and must not infer or substitute a value — they simply
ignore the entire list silently.

## Directives

Directives control presentation of matched tasks. They are not filter
conditions and do not participate in boolean logic.

### sort by

~~~
sort by field [asc | desc]
~~~

Sorts the result set by the given field. Default direction is `asc`.
Multiple `sort by` lines are allowed; the first has highest precedence.

### group by

~~~
group by field [asc | desc]
~~~

Groups the result set by the given field. Default direction is `asc`.
Multiple `group by` lines are allowed; the first is the primary grouping.

### Sortable and groupable fields

All fields: `due`, `scheduled`, `starting`, `updated`, `creation_date`,
`priority`, `project`, `context`, `description`, `done`.

When grouping by a date field (`due`, `scheduled`, `starting`, `updated`,
`creation_date`), tasks are grouped by the date portion only
(`YYYY-MM-DD`). The time component is ignored for group boundaries.
Tasks on the same calendar day land in the same group regardless of
their time values.

Within each group, task sort order respects the time component as
described in FORMAT.md § "Sorting date values."

Directives are global — they apply to the final result set regardless of
which OR block they appear in. By convention, place directives after all
filter conditions.

## Prefill

Prefill declarations specify defaults that a frontend applies when a user
creates a new task from within this list's view context. Prefill is a
UX hint only — it has no effect on filter matching.

### Line syntax

~~~
prefill FIELD VALUE
~~~

One declaration per line. The keyword is literal `prefill`, lowercase.

### Supported fields and values

| Field       | Value grammar            | Multiplicity            |
|-------------|--------------------------|-------------------------|
| `project`   | `text-value` (no `+`)    | multiple allowed        |
| `context`   | `text-value` (no `@`)    | multiple allowed        |
| `priority`  | `LETTER` (`A`–`Z`)       | scalar (first wins)     |
| `due`       | `date-value`             | scalar (first wins)     |
| `scheduled` | `date-value`             | scalar (first wins)     |
| `starting`  | `date-value`             | scalar (first wins)     |

For list-valued fields (`project`, `context`), each `prefill` line adds
one value. Multiple declarations accumulate.

For scalar fields, the first valid declaration anywhere in the file wins;
subsequent declarations of the same scalar field are silently ignored.

### Examples

~~~
prefill project work
prefill project urgent
prefill context office
prefill priority A
prefill due today+3
prefill scheduled today + 7
prefill starting 2026-06-01-3
~~~

In `2026-06-01-3`, the trailing `-3` is the signed integer offset —
three days before 2026-06-01. It is not part of the date literal.
Spaces around `+` and `-` are optional; `2026-06-01 - 3` is equivalent.

### Template variables

`prefill project` and `prefill context` values accept `{{dir}}` and
`{{dir:N}}` the same way filter values do (see §Template Variables).
Invalid resolution (escape beyond `lists.d/`) invalidates the whole
list silently — same rule as filter values.

`prefill priority` takes a bare `LETTER`; template variables do not
apply. `prefill due|scheduled|starting` take a `date-value`; template
variables do not apply (values are date expressions, not text).

### Scope relative to OR blocks

Prefill lines are **global**. They apply to the list as a whole
regardless of which OR block they appear in. Same semantic as
`sort by` and `group by`. By convention, place prefill lines after
filter conditions and directives.

### Relationship to filter conditions

Prefill values need not match filter conditions. A list with
`project excludes work` combined with `prefill project work` is valid;
the frontend prefills `+work` on new-task creation, and the resulting
task will not match this list after save. This is intentional — it
supports workflows where creating a task from one list routes it
elsewhere.

### Frontend behavior

Frontends that expose a "new task from list" action SHOULD apply
prefill on form initialization. Frontends without such an affordance
may ignore prefill entirely.

When applying prefill, the frontend builds the initial task from the
declared values:

| Prefill                 | Initial task contribution                        |
|-------------------------|--------------------------------------------------|
| `prefill project X`     | `+X` token in description                        |
| `prefill context X`     | `@X` token in description                        |
| `prefill priority X`    | `(X) ` prefix                                    |
| `prefill due V`         | `due:YYYY-MM-DD[THH:MM]` tag after resolving V           |
| `prefill scheduled V`   | `scheduled:YYYY-MM-DD[THH:MM]` tag after resolving V     |
| `prefill starting V`    | `starting:YYYY-MM-DD[THH:MM]` tag after resolving V      |

Date-value resolution: evaluate `today` (or the literal `YYYY-MM-DD`
anchor) against the current date, then apply the signed integer offset
if present. If a `THH:MM` time component is included in the prefill value,
it is preserved in the resolved tag.

Frontends MAY present prefilled values in pre-populated form fields
rather than as raw todo.txt tokens. On save, the task is serialized
using the ordinary task grammar (FORMAT.md).

Prefill values are defaults — the user edits them freely before save.

## Parsing Algorithm

1. Read the file as UTF-8 text.
2. Split at `---` lines — extract frontmatter block and filter body.
3. Resolve template variables — scan the filter body for `{{dir}}`
   and `{{dir:N}}` patterns. For each occurrence, replace it with the
   ancestor directory name relative to `lists.d/`. If any variable
   references beyond `lists.d/`, the list is invalid — stop processing
   and ignore the list silently.
4. Parse frontmatter — split each line at the first `:` for key-value pairs.
5. Split the filter body by `OR` lines — produces an array of blocks.
6. Within each block, classify each non-blank, non-comment line:
   - `sort by` or `group by` prefix → directive.
   - `prefill` prefix → prefill declaration.
   - `done` or `not done` → done filter (check before `no` prefix).
   - `has time` or `no time` prefix → time-refinement existence filter (only valid for date fields; others are ignored per lenient parsing).
   - `has` or `no` prefix → existence filter.
   - Otherwise → comparison filter (split into field, operator, value).
7. Evaluate: a task matches if any block has all its conditions true.
   - For date comparisons: if the anchor is date-only (no `time` component),
     compare only the date portion of the task value. If the anchor has a
     `time` component, compare the full date+time (treating a missing time
     on the task value as `T00:00`).
8. Collect prefill declarations globally across all OR blocks. For
   scalar fields (`priority`, `due`, `scheduled`, `starting`), keep
   the first valid declaration and discard later ones. For list fields
   (`project`, `context`), accumulate all valid declarations in order
   of appearance. Prefill has no effect on the matched task set; it is
   exposed to the frontend for use when creating new tasks from the
   list's context.
9. Apply directives: sort and group the matched tasks.

## Storage

List definitions are stored in `todo.txt.d/lists.d/`. Subdirectories
within `lists.d/` define **groups** — purely organizational units that
create visual hierarchy in frontends but have no effect on filter logic.

- Any subdirectory of `lists.d/` is a group.
- Groups can nest arbitrarily (e.g. `lists.d/work/ttd/v2/`).
- The directory name is the group's display name.
- `.list` files at the root of `lists.d/` are ungrouped (top-level).

~~~
todo.txt.d/
├── call-mom.txt
├── buy-groceries.txt
├── lists.d/
│   ├── 1 Today.list
│   ├── 2 Inbox.list
│   ├── 3 Upcoming.list
│   ├── ttd/
│   │   ├── bugs.list
│   │   └── features.list
│   └── work/
│       └── client-a/
│           └── review.list
└── done.txt.d/
    └── fix-bike.txt
~~~

- Files use the `.list` extension.
- Any unique filename with a `.list` extension is valid.
- The filename carries no semantic meaning; however, alphabetical
  filename sorting can be used for display ordering
  (see [Frontmatter](#frontmatter)).

## Sidebar Rendering Recommendation

This section is a recommendation, not a requirement. Frontends may
render lists however they choose, but the following model is suggested:

~~~
--- Pinned (root-level lists) ---
  Inbox
  Today
  Upcoming
--- Lists (recursive groups) -----
  > ttd
      Bugs
      Features
  > work
      > client-a
          Bugs
          Review
--- Projects (auto-generated) ----
  + ttd
  + work
  + personal
--- Contexts (auto-generated) ----
  @ phone
  @ email
  @ home
~~~

- **Pinned lists:** `.list` files directly in `lists.d/` (root level,
  ungrouped).
- **Grouped lists:** `.list` files in subdirectories, rendered as a
  collapsible tree mirroring the directory structure.
- **Projects / Contexts:** Auto-generated from scanning all tasks —
  these are not part of the smart lists spec but are a common frontend
  pattern.
- **Ordering:** Frontends decide how to order lists. Alphabetical
  filename ordering is one approach, allowing users to control order
  via numeric filename prefixes.
- **Cumulative directory view (optional):** Frontends **MAY** treat
  directory nodes in the sidebar as cumulative views. Selecting a
  directory displays the union of tasks from every `.list` file
  contained within that directory and any of its nested subdirectories.
  Duplicate tasks (matching more than one child list) **MUST** appear
  only once. This is purely a frontend behavior — directory nodes
  remain organizational units with no filter logic of their own.

## Lenient Parsing

Consistent with todo.txt.d's lenient parsing philosophy:

- Unknown frontmatter keys are ignored.
- Unrecognized filter lines are ignored (skipped; parsing continues).
- A `.list` file with no valid filter conditions matches no tasks.
- A `.list` file with no frontmatter `name` may use the filename
  (without extension) as the display name.
- Unknown prefill field (e.g. `prefill foo bar`) — the line is ignored;
  parsing continues.
- Invalid prefill value — a `prefill` line whose value does not match the
  declared grammar for its field (non-`YYYY-MM-DD` date for a date field,
  non-`LETTER` value for priority (for example, a lowercase letter, digit, or multi-character string), empty value) is
  discarded. Other `prefill` lines remain in effect.
- A discarded invalid scalar prefill does **not** consume the
  first-wins slot. A subsequent valid declaration of the same scalar
  field is accepted. This differs from FORMAT.md's tag duplicate rule —
  list-file prefills are configuration-style declarations where typos
  should not silently suppress valid later lines.
- A `prefill project` or `prefill context` value that contains `{{dir}}`
  / `{{dir:N}}` invalid resolution (escape beyond `lists.d/`)
  invalidates the whole list silently, same as filter values.

Implementations must not throw, return an error, or abort when
encountering malformed input in a `.list` file.
