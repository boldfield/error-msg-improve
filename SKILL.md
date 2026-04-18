---
name: error-msg-improve
description: Scan a codebase for user-facing error strings, grade them against a 7-point rubric, and produce suggested rewrites. Read-only report by default; `--apply` writes accepted rewrites back to disk.
---

# /error-msg-improve — Error-Message Improver

A Claude Code skill that audits error messages for clarity, context, and safety.
It does not run a binary — the agent itself does the scanning via `Grep`/`Read`,
applies the rubric in `RUBRIC.md`, and (optionally) writes rewrites via `Edit`.

## Invocation

| Form | Behaviour |
|------|-----------|
| `/error-msg-improve` | Scan the current working directory, emit a read-only report. |
| `/error-msg-improve <path>` | Scan only the given subtree. |
| `/error-msg-improve --apply` | Walk the report interactively and write accepted rewrites. |
| `/error-msg-improve --lang <go\|python\|ts\|rust>` | Restrict to one language. |
| `/error-msg-improve --min <red\|yellow\|green>` | Filter the report by minimum severity. |

Flags can be combined (e.g. `/error-msg-improve --lang go --min red`).

Per-repo configuration comes from `.error-msg-improve.yaml` in the target repo
root (see `.error-msg-improve.example.yaml`). CLI flags override config.

## Algorithm (the agent follows this exactly)

1. **Load companion docs.** Read `PATTERNS.md` (detection patterns, exclusion
   shapes, test-file globs) and `RUBRIC.md` (grading rules). These live next to
   `SKILL.md` inside the skill's directory.
2. **Discover config.** If `.error-msg-improve.yaml` exists at the repo root,
   read it and apply `languages.only`, `severity.min`, `skip.paths`,
   `skip.messages`, and `style` overrides. CLI flags take precedence.
3. **Detect.** For each language in scope, run the `PATTERNS.md` greps via
   `Grep` against the tree, honouring test-file exclusions and
   `skip.paths`. Collect file paths, line numbers, and the matched literal.
4. **Contextualise.** For each match, `Read` the surrounding function (roughly
   ±20 lines around the hit) so rubric items like "names the failed operation"
   can be evaluated against the caller intent.
5. **Skip negatives.** Drop matches that fit the known false-positive shapes in
   `PATTERNS.md` (e.g. Go sentinel `var Err\w+ = errors.New(...)` at package
   scope, Python exception class bodies without a `raise`).
6. **Grade.** Score each remaining message against the 7-point rubric. Compute
   a band: green (all 7 pass), yellow (exactly 1 fail), red (2+ fails).
   Messages matching `skip.messages` regex are marked intentional and dropped.
7. **Draft rewrites.** For non-green messages, produce a suggested rewrite that
   preserves the original's intent and fixes the failing rubric items.
   One-line justification must cite which rubric items (by number) failed.
8. **Report.** Emit a markdown report grouped by file, sorted red-before-yellow
   within each file. Respect `severity.min` — messages below the floor are
   summarised as a count, not listed.
9. **(Apply mode only) Walk interactively.** For each entry in the report, ask
   the user `y` (accept), `n` (skip), or `e` (edit the suggestion first). On
   `y`/`e`, use `Edit` to write the replacement back to disk. Never stage or
   commit; never touch a file that no longer has the original literal (stale
   match → report and skip).

## Non-goals

- Does not stage, commit, or push. The user owns VCS operations.
- Does not rewrite test files (see `PATTERNS.md` exclusions).
- Does not touch sentinel error declarations (`var ErrX = errors.New(...)`,
  Python class-level `class XError(Exception): pass`, Rust
  `#[error(...)]` on an enum variant).
- Does not redact or rewrite secrets already committed — only flags messages
  that would leak them at runtime.
- No AST parsing. Regex/grep detection is intentional for portability; see
  README "Known limitations".

## Required tools

- `Grep` — run per-language detection patterns.
- `Read` — load `PATTERNS.md`, `RUBRIC.md`, `.error-msg-improve.yaml`, and the
  surrounding function of each match.
- `Edit` — apply accepted rewrites in `--apply` mode.
- `Bash` (optional) — only for reading `.error-msg-improve.yaml` when a YAML
  parser isn't already loaded into the session.

## Output format

```
# Error-message audit — <target_path>

<N> messages scanned · <R> red · <Y> yellow · <G> green (<S> below min, skipped)

## <path/to/file1.go>

- **L42** · red · `errors.New("not found")`
  - fails: [1, 2, 4, 7] (operation, identifier, remediation, wrapping)
  - suggested: `fmt.Errorf("load config %q: %w", path, err)`

- **L88** · yellow · `"invalid input"`
  - fails: [2] (offending value missing)
  - suggested: `fmt.Sprintf("invalid input: expected int, got %q", raw)`
```

See `fixtures/` for before/after examples per language.
