# TypeScript / JavaScript — Before / After Fixtures

---

## 1. `new Error("failed")` with no context → operation + id

**Before.**

```ts
async function loadUser(id: string): Promise<User> {
    const res = await fetch(`/api/users/${id}`);
    if (!res.ok) {
        throw new Error("failed");
    }
    return res.json();
}
```

**After.**

```ts
async function loadUser(id: string): Promise<User> {
    const res = await fetch(`/api/users/${id}`);
    if (!res.ok) {
        throw new Error(
            `load user ${JSON.stringify(id)}: HTTP ${res.status} ${res.statusText}`,
        );
    }
    return res.json();
}
```

**Why.** Failed rules 1 (operation), 2 (id), 3 (expected HTTP 2xx). Red.

---

## 2. API error body — opaque → structured with field + reason

**Before.**

```ts
app.post("/users", (req, res) => {
    if (!req.body.email) {
        return res.status(400).json({ error: "invalid" });
    }
    ...
});
```

**After.**

```ts
app.post("/users", (req, res) => {
    if (!req.body.email) {
        return res.status(400).json({
            error: "missing field",
            field: "email",
            expected: "non-empty string",
        });
    }
    ...
});
```

**Why.** Failed rules 1 (operation), 2 (field), 3 (expectation). Same
shape as the Python API fixture — if your frontend parses `{error, field,
expected}` once, every bad-request response can use it.

---

## 3. Token-leaking error → prefix-only redaction

**Before.**

```ts
function verifySession(token: string): Session {
    const s = sessions[token];
    if (!s) throw new Error(`unknown session ${token}`);
    return s;
}
```

**After.**

```ts
function verifySession(token: string): Session {
    const s = sessions[token];
    if (!s) {
        const prefix = token.slice(0, 4);
        throw new Error(
            `verify session: unknown (prefix=${JSON.stringify(prefix)}, len=${token.length})`,
        );
    }
    return s;
}
```

**Why.** Failed rule 5 (secret leak) — red on its own. Also fixed rule 1
(operation) and rule 2 (safe identifier).

---

## 4. Swallowed cause → preserved via `cause` (ES2022+)

**Before.**

```ts
async function saveOrder(o: Order): Promise<void> {
    try {
        await db.query("INSERT INTO orders ...", [o]);
    } catch (err) {
        throw new Error("save failed");
    }
}
```

**After.**

```ts
async function saveOrder(o: Order): Promise<void> {
    try {
        await db.query("INSERT INTO orders ...", [o]);
    } catch (err) {
        throw new Error(`save order ${JSON.stringify(o.id)}`, { cause: err });
    }
}
```

**Why.** Failed rules 1 (operation), 2 (id), 7 (dropped the inner error).
Red.

---

## 5. Error class declaration (negative example)

**Leave alone.**

```ts
export class ConfigError extends Error {
    constructor(message: string, public code: string) {
        super(message);
        this.name = "ConfigError";
    }
}
```

**Why.** The literal `"ConfigError"` is the `name` tag on the class, not
a runtime message site. `PATTERNS.md`'s `class \w+Error extends \w*Error`
negative shape catches it; the `super(message)` call forwards whatever
the caller passed, which is evaluated at the throw site instead.
