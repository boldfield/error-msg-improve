# Python — Before / After Fixtures

---

## 1. Context-free `raise ValueError("bad input")` → named field, expected type

**Before.**

```python
def parse_port(raw: str) -> int:
    try:
        port = int(raw)
    except Exception:
        raise ValueError("bad input")
    if not (1 <= port <= 65535):
        raise ValueError("bad input")
    return port
```

**After.**

```python
def parse_port(raw: str) -> int:
    try:
        port = int(raw)
    except ValueError as err:
        raise ValueError(f"parse port {raw!r}: expected integer") from err
    if not (1 <= port <= 65535):
        raise ValueError(f"parse port {port}: expected 1..65535")
    return port
```

**Why.** Both originals failed rules 1 (operation), 2 (value), 3 (expected
constraint). The `except` arm additionally failed rule 7 (swallowed the
cause — no `from err`). Both red.

---

## 2. Assert message → asserts the invariant

**Before.**

```python
def dispatch(event, handlers):
    assert handlers, "nope"
    handlers[event.type](event)
```

**After.**

```python
def dispatch(event, handlers):
    assert handlers, f"dispatch {event.type!r}: handlers table must be non-empty"
    handlers[event.type](event)
```

**Why.** Failed rules 1 (operation), 2 (event.type), 3 (invariant). Red.

---

## 3. Exception chaining — `raise X from err`, not swallow-and-replace

**Before.**

```python
def read_config(path: str) -> dict:
    try:
        with open(path) as f:
            return json.load(f)
    except Exception:
        raise ConfigError("decode failed")
```

**After.**

```python
def read_config(path: str) -> dict:
    try:
        with open(path) as f:
            return json.load(f)
    except (OSError, json.JSONDecodeError) as err:
        raise ConfigError(f"read config {path!r}") from err
```

**Why.** Failed rules 1 (vague operation), 2 (no path), 7 (no `from err` —
stack trace of the real cause is lost). Also tightened the bare `except`.
Red.

---

## 4. API error body — structured → structured with field + reason

**Before.**

```python
@app.post("/users")
def create_user(payload: dict):
    if "email" not in payload:
        return {"error": "invalid"}, 400
    ...
```

**After.**

```python
@app.post("/users")
def create_user(payload: dict):
    if "email" not in payload:
        return {"error": "missing field", "field": "email"}, 400
    ...
```

**Why.** Failed rules 1 (no operation), 2 (no field identifier), 3 (no
expectation). Yellow at minimum — once multiple fields are missing the
structured form scales.

---

## 5. Custom exception class body (negative example)

**Leave alone.**

```python
class ConfigError(Exception):
    pass


class DatabaseError(Exception):
    pass
```

**Why.** These are type declarations, not raise sites. `PATTERNS.md`'s
`class \w+Error(\w+): pass` negative shape catches them. The messages live
at the `raise` sites.
