# json

[![CI](https://github.com/nabi-lang/json/actions/workflows/ci.yml/badge.svg)](https://github.com/nabi-lang/json/actions/workflows/ci.yml) [![packages.nabi-lang.org](https://img.shields.io/github/v/tag/nabi-lang/json?label=packages.nabi-lang.org&sort=semver)](https://packages.nabi-lang.org/packages/json) [![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)](#license)

JSON ([RFC 8259](https://www.rfc-editor.org/rfc/rfc8259)) for Nabi: a `Value`
tree, a strict parser with `line:col` errors, compact and indented writers, a
streaming tokenizer for large inputs, typed conversion with
`#[derive(Json)]`, and JSON Pointer. The API follows std's `nabion` module:
`parse` / `to_str` / `from_str` / `to_value` / `from_value`, with `ToJson` /
`FromJson` traits.

## Add it

```sh
nabi add json
```

Needs Nabi 0.2 or later.

## Usage

```nabi
let v = try json::parse("{\"name\": \"geom\", \"sizes\": [1, 2.5, 12345678901234567890]}");
println(v.get("name")?.as_str() ?? "");          // geom
let big = v.pointer("/sizes/2")?.as_int() ?? 0;  // 12345678901234567890 (exact)
println(v.to_pretty(2));
```

Derive `Json` on your own types for typed `from_str` / `to_str`, and read
large inputs event by event with `Tokenizer`:

```nabi
#[derive(json::Json)]
struct User { id: i64; name: str; tags: List<str> = []; }

let us = try json::from_str::<List<User>>("[{\"id\": 1, \"name\": \"Ada\"}]");
println(json::to_str(us));                       // [{"id":1,"name":"Ada","tags":[]}]
```

Derived and built-in types are read straight from the text and written
straight into it, with no `Value` between: when you know the shape of a
document, a typed `from_str` takes about half the time of `parse` and
a fraction of its memory. A type with a hand-written `to_json` / `from_json`
works anywhere in them and goes through a `Value` for its own part; give it
`write_json` / `read_json` too if that part is large. A document that does
not fit is read again through a `Value` for the error, and so is one that
repeats a key of a `Dict` or spells a field name with escapes (`"n\u0061me"`).

`parse` reads text straight into a `Value`: strings are found with
vectorized scans and, when they hold no escapes, share the input's
bytes instead of copying them; floats are read by the Eisel-Lemire
method (correctly rounded, the exact fallback only for the rare cases it
cannot decide). An invalid document is read again by the tokenizer for
the `line:col` error, so errors cost nothing on the happy path.

## Docs

https://docs.nabi-lang.org/packages/json/latest

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at
your option. `tests/jsontestsuite.txt` is from JSONTestSuite, MIT License,
Copyright (c) 2016 Nicolas Seriot.
