# Go — Before / After Fixtures

Each fixture is a minimal diff showing the shape of a rewrite the skill
should produce, plus the rubric items that justified it. Use these both
as documentation and as a regression check (Task 6 in the plan).

---

## 1. Anonymous `errors.New` → wrapped with operation and identifier

**Before.**

```go
func loadConfig(path string) (*Config, error) {
    b, err := os.ReadFile(path)
    if err != nil {
        return nil, errors.New("not found")
    }
    var c Config
    if err := json.Unmarshal(b, &c); err != nil {
        return nil, errors.New("parse failed")
    }
    return &c, nil
}
```

**After.**

```go
func loadConfig(path string) (*Config, error) {
    b, err := os.ReadFile(path)
    if err != nil {
        return nil, fmt.Errorf("load config %q: %w", path, err)
    }
    var c Config
    if err := json.Unmarshal(b, &c); err != nil {
        return nil, fmt.Errorf("parse config %q: %w", path, err)
    }
    return &c, nil
}
```

**Why.** Both lines failed rules 1 (operation), 2 (offending identifier),
and 7 (wrap instead of drop `err`). Both are red.

---

## 2. Blaming tone → neutral, field-named rewrite

**Before.**

```go
if !isISO8601(raw) {
    return fmt.Errorf("you passed a bad date")
}
```

**After.**

```go
if !isISO8601(raw) {
    return fmt.Errorf("parse start_date %q: expected ISO-8601 YYYY-MM-DD", raw)
}
```

**Why.** Failed rules 1 (operation), 2 (value), 3 (expected format), and 6
(blaming tone). Red — four fails.

---

## 3. Sentinel declaration — MUST NOT be rewritten (negative example)

**Leave alone.**

```go
// sentinels.go
package userstore

import "errors"

var (
    ErrNotFound      = errors.New("not found")
    ErrAlreadyExists = errors.New("already exists")
)
```

**Why.** These are type-stable sentinels callers pattern-match via
`errors.Is`. Rewriting them would break every caller. `PATTERNS.md`'s
"sentinel declarations at package scope" negative shape catches these.

---

## 4. Secret-leaking message → prefix-only redaction

**Before.**

```go
func verifyToken(token string) error {
    if !validTokens[token] {
        return fmt.Errorf("rejected token %s", token)
    }
    return nil
}
```

**After.**

```go
func verifyToken(token string) error {
    if !validTokens[token] {
        prefix := ""
        if len(token) >= 4 {
            prefix = token[:4]
        }
        return fmt.Errorf("verify token: unknown (prefix=%q, len=%d)", prefix, len(token))
    }
    return nil
}
```

**Why.** Failed rule 5 (secret leak) — which alone is red regardless of
other checks. Also fixed rule 1 (operation) and rule 2 (safe identifier).
The safe prefix + length lets an operator correlate logs without exposing
the token.

---

## 5. `%s` on an error value → `%w`

**Before.**

```go
if err := publish(ctx, msg); err != nil {
    return fmt.Errorf("publish %s: %s", topic, err)
}
```

**After.**

```go
if err := publish(ctx, msg); err != nil {
    return fmt.Errorf("publish %s: %w", topic, err)
}
```

**Why.** Failed only rule 7 — yellow, single-fail rewrite. Callers using
`errors.Is` / `errors.As` on the inner error silently break without `%w`.
