# error-msg-improve

A Claude Code skill that audits user-facing error messages in a codebase,
grades each one against a 7-point rubric, and suggests rewrites. Read-only
by default; opt into `--apply` to let the agent write accepted rewrites back.

The skill is pure markdown — there is no binary, no package, no build step.
The agent itself does the scanning (via `Grep`/`Read`), grading (via
`RUBRIC.md`), and rewriting (via `Edit`).

## Install

Copy the skill's files into the `.claude/skills/error-msg-improve/` directory
of the target repo:

```bash
cd <target-repo>
mkdir -p .claude/skills/error-msg-improve
curl -sL https://github.com/boldfield/error-msg-improve/archive/refs/heads/main.tar.gz \
  | tar -xz --strip-components=1 -C .claude/skills/error-msg-improve \
    --exclude='.error-msg-improve.example.yaml' \
    --exclude='README.md'
```

Or vendor the files directly:

- `SKILL.md`
- `RUBRIC.md`
- `PATTERNS.md`
- `fixtures/**` (optional — used for self-check)

Copy `.error-msg-improve.example.yaml` to your repo root as
`.error-msg-improve.yaml` if you want per-repo overrides. Both files are
optional; the skill has sensible defaults.

## Usage

From inside Claude Code, once the skill is installed:

```
/error-msg-improve                      # scan cwd, read-only report
/error-msg-improve src/handlers/         # scan a subtree
/error-msg-improve --lang go             # restrict language
/error-msg-improve --min red             # filter by severity
/error-msg-improve --apply               # interactive rewrite mode
```

The report groups findings by file and sorts red before yellow:

```
# Error-message audit — ./src

42 messages scanned · 4 red · 7 yellow · 31 green (0 below min, skipped)

## src/handlers/upload.go

- **L88** · red · `errors.New("failed")`
  - fails: [1, 2, 4, 7]
  - suggested: `fmt.Errorf("store upload %q: %w", name, err)`
```

In `--apply` mode the agent presents each suggestion and waits for
`y` / `n` / `e` before writing. Declined or edited-then-declined suggestions
are not written. The skill does not stage or commit — that's on you.

## The rubric (summary)

Full text in [`RUBRIC.md`](./RUBRIC.md). The seven checks the agent runs
against every candidate message:

1. Names the failed operation.
2. Includes the offending value or identifier (redacting secrets).
3. States the expected state or constraint.
4. Suggests remediation when one exists.
5. Does not leak secrets or PII.
6. Consistent style (sentence case, language-appropriate punctuation).
7. Wraps rather than replaces the cause (`%w` in Go, `from err` in Python).

Bands: **green** (passes all 7), **yellow** (fails 1), **red** (fails 2+).

## Detection

Language patterns live in [`PATTERNS.md`](./PATTERNS.md). Current coverage:

- **Go** — `errors.New`, `fmt.Errorf`, `panic`, custom logger Error calls.
- **Python** — `raise <Exception>(...)`, `assert x, "..."`, API
  `{"error": "..."}` return shapes.
- **TypeScript / JavaScript** — `new Error(...)`, `throw new ...Error(...)`,
  `{ error: "..." }` response bodies.
- **Rust** — `anyhow!`, `bail!`, `panic!`, `thiserror` enum variant
  `#[error("...")]` attributes.

## Known limitations

- **Regex detection, not AST.** Dynamic error strings (format templates built
  at runtime, errors assembled via builders) may be missed. Trade-off for
  portability across languages.
- **Language-scoped patterns.** Only the four languages above ship with
  detection patterns. Others require extending `PATTERNS.md`.
- **Context window ~±20 lines.** Large functions with the error far from its
  trigger point may be mis-graded on rubric item 1 (operation name).
- **No repo-crossing inference.** Sentinel error declarations shared across
  files are detected locally; a cross-file use-site check would need a
  second pass.
- **`--apply` is interactive.** There is no bulk/non-interactive apply mode
  on purpose — a human should confirm every rewrite.

## Design doc

Full design and decision rationale live in the
[designs repo](https://github.com/boldfield/designs/blob/main/docs/plans/2026-04-16-error-msg-improve-design.md).

## License

MIT. See [`LICENSE`](./LICENSE) if present, otherwise the repo's top-level
license applies.
