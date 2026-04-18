# Detection Patterns

The agent runs these patterns (ripgrep syntax) against the target tree to
find candidate error strings. Language is inferred from file extension;
`languages.only` in `.error-msg-improve.yaml` restricts the set.

For each hit, the surrounding function is `Read` so the rubric can be
applied with context. Negative-shape patterns flag matches that must NOT
be reported (sentinels, type declarations, test helpers).

## Test-file globs (skipped in every language)

```
*_test.go
test_*.py  *_test.py  tests/**  conftest.py
*.test.ts  *.test.tsx  *.test.js  *.test.jsx
__tests__/**  __mocks__/**
*_tests.rs  tests/**/*.rs
```

Plus anything in `skip.paths` from `.error-msg-improve.yaml`.

---

## Go

### Positive patterns

```
# errors.New(...) — any string literal
errors\.New\("([^"]*)"\)

# fmt.Errorf(...) — capture format string only (first arg)
fmt\.Errorf\("([^"]*)"

# panic(...) with a string literal
panic\("([^"]*)"\)

# Common structured-logger Error calls
(?:log|logger|slog)\.Error(?:f)?\("([^"]*)"

# Error wrappers that take a message
errors\.Wrap(?:f)?\([^,]+, "([^"]*)"
```

Capture group 1 is the message literal.

### Negative shapes (skip if match)

```
# Sentinel declarations at package scope, both single-line and in-block:
#   var ErrNotFound = errors.New("not found")
^var\s+Err\w+\s*=\s*errors\.New\(
#   var (
#       ErrNotFound      = errors.New("not found")
#       ErrAlreadyExists = errors.New("already exists")
#   )
^\s+Err\w+\s*=\s*errors\.New\(

# Error type declarations (Error() method bodies contain format strings
# that are the error, not a message-of-error):
^func\s+\([^)]*\s+\*?\w+Error\)\s+Error\(\)\s+string\s*\{
```

### Style defaults

- No trailing period.
- Sentence case (lowercase first word).
- `%w` required when an inner `err` is in scope; `%s`/`%v` on an error value
  is a rule-7 fail.

---

## Python

### Positive patterns

```
# raise <ExceptionType>("literal message", ...)
raise\s+\w+\s*\("([^"]*)"

# raise <ExceptionType>(f"literal with vars")  — grab the template text
raise\s+\w+\s*\(f"([^"]*)"

# assert x, "message"
assert\s+[^,]+,\s*"([^"]*)"
assert\s+[^,]+,\s*f"([^"]*)"

# API error body shape:  return {"error": "..."}  /  jsonify({"error": "..."})
(?:return|jsonify\()\s*\{\s*"error"\s*:\s*"([^"]*)"

# Flask / FastAPI HTTPException style
HTTPException\([^,)]+,\s*detail=["']([^"']*)["']
```

### Negative shapes (skip if match)

```
# Exception subclass bodies that just `pass` — no message to grade.
^class\s+\w+Error\(\w+\):\s*$
^class\s+\w+Error\(\w+\):\s*\n\s+pass\s*$

# Docstrings — triple-quoted strings that start a function/class body.
^(?:\s*)"""
```

### Style defaults

- Either trailing period OR no period — configurable; enforce repo-wide
  consistency. Default: sentence ending with period for multi-word messages.
- `from err` required when inside an `except` block, per rule 7.

---

## TypeScript / JavaScript

### Positive patterns

```
# new Error("...")  /  new <Specific>Error("...")
new\s+\w*Error\("([^"]*)"\)
new\s+\w*Error\(`([^`]*)`\)           # template literal

# throw <literal string> (legal but bad)
throw\s+"([^"]*)"

# Error response bodies
return\s+(?:res\.)?(?:json|status\(\d+\)\.json)\(\s*\{\s*error:\s*"([^"]*)"
\{\s*error:\s*"([^"]*)",?\s*\}

# NestJS / fastify HttpException shapes
new\s+\w*HttpException\("([^"]*)"
```

### Negative shapes (skip if match)

```
# Class declaration for custom error (no instance being thrown here):
^(?:export\s+)?class\s+\w+Error\s+extends\s+\w*Error\s*\{

# Enum/const maps of error codes (not throwing, just naming):
^(?:export\s+)?const\s+\w+\s*=\s*\{\s*$
```

### Style defaults

- Trailing period optional; enforce repo-wide consistency (default off).
- Sentence case.
- `cause` (ES2022) required when rethrowing, per rule 7:
  `throw new Error("...", { cause: err })`.

---

## Rust

### Positive patterns

```
# anyhow! / bail! macros
anyhow!\("([^"]*)"\)
anyhow!\("([^"]*)",
bail!\("([^"]*)"\)
bail!\("([^"]*)",

# panic! with a literal — tolerate if inside migration / build script; flag
# for other code.
panic!\("([^"]*)"\)
panic!\("([^"]*)",

# thiserror attribute message
#\[error\("([^"]*)"\)\]
```

### Negative shapes (skip if match)

```
# #[error("{0}")] / #[error("{}")] passthrough — just surfaces an inner
# value verbatim; grade the INNER error, not this attribute.
#\[error\("\{0?\}"\)\]
#\[error\("\{\w+\}"\)\]

# Error enum variant declarations (just a type, no runtime message site):
^(?:pub\s+)?enum\s+\w+Error\s*\{
```

### Style defaults

- Sentence case, no trailing period.
- `.context("...")` on a `Result` is the preferred wrap; plain `anyhow!`
  that drops an inner error is a rule-7 fail.
- `?` with `From<InnerError>` is fine — the cause flows automatically.

---

## Running the patterns

The agent runs each language's positive patterns first, then filters out
any hit whose surrounding 5 lines match one of the language's negative
shapes. For Go and Rust specifically, the agent also scans upward in the
same file for a package-scope `var Err…` / `pub enum …Error` block and
skips sentinel matches by reference.

The order within a language doesn't matter — de-duplicate by
`(file, line, column)` before grading.
