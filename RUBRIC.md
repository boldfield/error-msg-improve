# Error-Message Rubric

Each candidate error string is graded against these seven rules, **in order**.
The agent stops on none of them — every rule is evaluated — but listing them
in the same order every time keeps reports comparable.

A message is bucketed by how many rules it fails:

| Band | Fails | Action |
|------|-------|--------|
| **Green** | 0 | Skip — do not include in the report (except in counts). |
| **Yellow** | 1 | Optional rewrite — report and suggest, but the user can reasonably decline. |
| **Red** | 2+ | Prioritised rewrite — report first, sort to top within the file. |

---

## 1. Names the failed operation

**Rule.** The message names the verb or subsystem that failed, not just that
"something" went wrong. A caller reading the log must know which code path
failed without re-running with a debugger.

**Pass example.**
- Go: `fmt.Errorf("parse config %q: %w", path, err)`
- Python: `raise ValueError(f"parse ISO date {raw!r}: expected YYYY-MM-DD")`

**Fail example.**
- Go: `errors.New("failed")`
- Python: `raise RuntimeError("oops")`

---

## 2. Includes the offending value or identifier (redact secrets)

**Rule.** When the error is tied to a specific input (a filename, a key, a
row ID, a numeric boundary), include it. If that value could be a secret
(token, password, API key, session id), include *only* a safe prefix or a
redaction marker — see rule 5.

**Pass example.**
- Go: `fmt.Errorf("unknown user id %d", uid)`
- TS: `` throw new Error(`unknown endpoint "${path}"`) ``

**Fail example.**
- Go: `fmt.Errorf("user not found")` (which user?)
- TS: `throw new Error("invalid")` (invalid what?)

---

## 3. States the expected state or constraint

**Rule.** When the failure is a violated constraint (range, format, type,
precondition), say what was expected. Pair with the actual value from rule 2.

**Pass example.**
- Python: `raise ValueError(f"port {port}: expected 1..65535")`
- Go: `fmt.Errorf("read %s: want JSON object, got %s", path, tokenKind)`

**Fail example.**
- Python: `raise ValueError("bad port")`
- Go: `return errors.New("invalid file")`

---

## 4. Suggests remediation when one exists

**Rule.** If the user can fix the failure by doing something specific, name
that remediation. A stable "run `tool foo init` first" is worth more than a
page of debugger output. Do not invent remediations when none exist — a
genuine internal invariant has no user-facing fix.

**Pass example.**
- Go: `fmt.Errorf("no config file at %s: run `app init` to create one", path)`
- TS: `` throw new Error(`missing API key — set APP_API_KEY in .env`) ``

**Fail example.**
- Go: `errors.New("no config")` (and fixing it is two flags away)

---

## 5. Does not leak secrets or PII

**Rule.** Tokens, passwords, session ids, cookies, and personally-identifying
data must not appear in the message. A safe prefix ("starts with 'abc…'"),
length ("12 chars"), or hash suffix is fine. Never embed the whole secret.

**Pass example.**
- Go: `fmt.Errorf("reject token: prefix=%s", token[:4])`
- Python: `raise AuthError(f"reject token: sha256[:8]={h[:8]}")`

**Fail example.**
- Go: `fmt.Errorf("reject token %s", token)`
- Python: `raise AuthError(f"wrong password {pw}")`

This is the only rule that should produce a **red** finding on its own —
even a single secret leak is graded red regardless of the other checks.

---

## 6. Consistent style

**Rule.** Sentence case (lowercase first word except for proper nouns and
capitalised identifiers). Language-appropriate punctuation — Go convention is
no trailing period; Python/TS are either way but must be consistent within
the repo. Neutral tone — never blame the user.

**Pass example.**
- Go: `fmt.Errorf("open database %q: %w", dsn, err)`
- Python: `raise ValueError(f"Parse date {raw!r}: expected ISO-8601.")`

**Fail example.**
- Go: `errors.New("Failed!!")` (capitalised, trailing !!, emotive)
- Python: `raise ValueError("You messed up the date format.")` (blaming)

Per-repo overrides in `.error-msg-improve.yaml` under `style.<language>`
decide the trailing-period question.

---

## 7. Wraps rather than replaces the cause

**Rule.** When an error comes from a lower layer, the outer message must
preserve the inner via the language's wrap mechanism. Replacing the cause
loses the stack and the original type, both of which callers may pattern on.

- **Go.** Use `fmt.Errorf("... %w", err)`. Bare `errors.New` in a wrapping
  position fails.
- **Python.** Use `raise NewError(...) from err`. Silent `except` + `raise
  NewError` fails.
- **TS/JS.** Use `Error` with `{ cause: err }` (ES2022+), or attach
  `.cause` manually on older targets. Swallowing a caught error fails.
- **Rust.** Use `.context(...)` (anyhow) or `#[source]` + `?`. Replacing the
  cause with `anyhow!("...")` that doesn't carry the inner fails.

**Pass example.**
- Go: `return fmt.Errorf("decode %s: %w", path, err)`
- Python: `raise ConfigError("decode failed") from err`

**Fail example.**
- Go: `return errors.New("decode failed")` (drops `err`)
- Python: `except Exception: raise ConfigError("decode failed")` (no `from`)

---

## Grading a message

```
score = 0
for rule in 1..7:
    if rule fails: score += 1
if rule 5 fails: band = "red"            # secret leak always red
elif score == 0: band = "green"
elif score == 1: band = "yellow"
else:            band = "red"
```

The agent records which rule numbers failed and cites them in the report:

```
- **L42** · red · `errors.New("not found")`
  - fails: [1, 2, 4, 7]
  - suggested: `fmt.Errorf("load config %q: %w", path, err)`
```
