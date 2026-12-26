# serde-deny-unknown-fields

> Reject unexpected keys with `#[serde(deny_unknown_fields)]`

## Why It Matters

By default, serde silently discards any key in the input that doesn't match a struct field. For user-facing config files and strict API contracts this is dangerous: a typo like `"timout_secs"` for a field with a default passes validation without error, and the intended field is simply never set. `#[serde(deny_unknown_fields)]` turns unrecognized keys into hard errors, surfacing mistakes immediately.

## Bad

```rust
use serde::{Serialize, Deserialize};
use serde_json;

#[derive(Serialize, Deserialize, Debug)]
struct ServerConfig {
    host: String,
    port: u16,
    #[serde(default)]
    timeout_secs: u64,
}

fn main() {
    // "timout_secs" is a typo — serde silently ignores it, timeout stays 0
    let json = r#"{"host":"localhost","port":8080,"timout_secs":30}"#;
    let cfg: ServerConfig = serde_json::from_str(json).unwrap();
    println!("{:?}", cfg); // timeout_secs is 0, not 30
}
```

## Good

```rust
use serde::{Serialize, Deserialize};
use serde_json;

#[derive(Serialize, Deserialize, Debug)]
#[serde(deny_unknown_fields)]
struct ServerConfig {
    host: String,
    port: u16,
    #[serde(default)]
    timeout_secs: u64,
}

fn parse_config(json: &str) -> Result<ServerConfig, serde_json::Error> {
    serde_json::from_str(json)
}

fn main() {
    // Typo is now a hard error
    let bad = r#"{"host":"localhost","port":8080,"timout_secs":30}"#;
    assert!(parse_config(bad).is_err());

    // Correct input still works
    let good = r#"{"host":"localhost","port":8080,"timeout_secs":30}"#;
    let cfg = parse_config(good).unwrap();
    println!("{:?}", cfg);
}
```

## Key Points

- Apply `deny_unknown_fields` to **config-file structs**, **request/response DTOs**, and any struct that forms a public API contract where typos must be caught.
- Skip it for **flexible or extensible** structs where callers are expected to pass extra metadata. Use `#[serde(flatten)]` with a `HashMap` catch-all instead.
- The attribute works with JSON, TOML, YAML, and most self-describing formats.
- Error messages name the unexpected field, making them actionable for end users.

## Caveats

serde does not support `#[serde(deny_unknown_fields)]` together with `#[serde(flatten)]`, **neither on the outer struct nor on the flattened one** (serde's attribute docs). It still compiles. A struct with a flattened field buffers every key that is not one of its own fields, lets the flattened fields take theirs, and only then does `deny_unknown_fields` on the outer struct reject the first key left in the buffer. That costs:

- A flattened map, `untagged` or internally tagged enum, or struct that itself flattens reads the buffer without taking its keys, so they stay "unknown" and valid input is refused (serde-rs/serde#1358, #1547, #1600). With a `HashMap` catch-all, every extra key is refused.
- The error comes after the whole map is read: `` unknown field `x` `` without the `` expected `a` or `b` `` list, reported at the end of the object (JSON) or at the table (TOML) instead of at the key. A misspelt required key is reported as `` missing field `a` ``.
- Values of flattened fields are read back from the buffer, which has no positions, so their errors lose the value's location too.
- On the flattened struct, `deny_unknown_fields` catches nothing: it is only shown its own keys (if it flattens too, it is shown all the rest, and refuses keys meant for flattened fields declared after it).

To reject unknown keys with serde's full errors, list the fields in the struct instead of flattening. To accept extra keys, keep the flattened `HashMap` without `deny_unknown_fields` and check its keys yourself.

## See Also

- [serde-flatten](serde-flatten.md) - inline nested structs or collect extra keys (incompatible with deny_unknown_fields)
- [api-parse-dont-validate](api-parse-dont-validate.md) - parse into validated types at boundaries
