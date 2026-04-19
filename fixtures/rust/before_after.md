# Rust — Before / After Fixtures

---

## 1. `anyhow!("something went wrong")` → named operation + `.context()`

**Before.**

```rust
use anyhow::{anyhow, Result};

fn load_config(path: &Path) -> Result<Config> {
    let bytes = std::fs::read(path).map_err(|_| anyhow!("something went wrong"))?;
    let cfg: Config = serde_json::from_slice(&bytes)
        .map_err(|_| anyhow!("parse failed"))?;
    Ok(cfg)
}
```

**After.**

```rust
use anyhow::{Context, Result};

fn load_config(path: &Path) -> Result<Config> {
    let bytes = std::fs::read(path)
        .with_context(|| format!("read config {}", path.display()))?;
    let cfg: Config = serde_json::from_slice(&bytes)
        .with_context(|| format!("parse config {}", path.display()))?;
    Ok(cfg)
}
```

**Why.** Both originals failed rules 1 (operation), 2 (path), and 7 (the
original `io::Error` / `serde_json::Error` cause was dropped by the
`map_err(|_| ...)` form). Red. `.with_context` on a `Result` preserves
the inner error as the `source` of the returned `anyhow::Error`.

---

## 2. `panic!` during migration — add version + column

**Before.**

```rust
fn migrate_v7_to_v8(row: &Row) -> Row {
    let created = row.get::<_, String>("created_at");
    let ts = DateTime::parse_from_rfc3339(&created)
        .unwrap_or_else(|_| panic!("bad date"));
    Row { created_at: ts, ..row.clone() }
}
```

**After.**

```rust
fn migrate_v7_to_v8(row: &Row) -> Row {
    let created: String = row.get("created_at");
    let ts = DateTime::parse_from_rfc3339(&created).unwrap_or_else(|err| {
        panic!(
            "migrate v7→v8: parse created_at {:?} (row id {}): {}",
            created, row.id, err,
        )
    });
    Row { created_at: ts, ..row.clone() }
}
```

**Why.** Failed rules 1 (operation/migration), 2 (id + raw value), 3
(implied expected format), 7 (inner error dropped). Red. During a
migration, a panic message is the only signal the operator gets — pack
it with everything needed to pick up and retry.

---

## 3. `thiserror` attribute — passthrough vs. structured

**Leave the passthrough alone.**

```rust
#[derive(thiserror::Error, Debug)]
pub enum ReadError {
    #[error("{0}")]
    Io(#[from] std::io::Error),

    #[error("parse config {path}: {reason}")]
    Parse { path: PathBuf, reason: String },
}
```

**Why.** `#[error("{0}")]` is a passthrough — grade the inner error, not
this attribute. `PATTERNS.md`'s `#[error("{0?}")]` / `#[error("{\w+}")]`
negative shape catches passthrough forms. The `Parse` variant's message
IS graded and passes all 7 rules.

---

## 4. `bail!` with a blaming tone → neutral, field-named

**Before.**

```rust
if age < 0 {
    anyhow::bail!("You gave me a negative age, that's wrong!!");
}
```

**After.**

```rust
if age < 0 {
    anyhow::bail!("validate age {}: expected non-negative", age);
}
```

**Why.** Failed rules 1 (operation), 3 (constraint), 6 (tone,
punctuation). Red.
