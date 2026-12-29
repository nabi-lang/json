# Changelog

All notable changes to this package. Versions follow semver, independent of the Nabi toolchain.

## 0.2.2 (2026-12-30)

- `from_str` and `to_str` of a type read and write the text directly,
  without a `Value` in between: about five times as fast, in a fifth to a
  third of the memory. Messages and positions of errors are as before.
- `parse` and writing a `Value` take about a quarter to a third less time.
- `FromJson::read_json`, `ToJson::write_json` and `ToJson::json_key`, for a
  hand-written impl that wants the same speed. Impls without them keep
  working.

## 0.2.1 (2026-12-28)

- Compact output is written about 10% faster.

## 0.2.0 (2026-12-10)

- Builds with the Nabi 0.2 series (`toolchain: "0.2"`). Projects on 0.1
  keep resolving the 0.1 releases.

## 0.1.0 (unreleased)

First release.

- `Value` tree and a strict RFC 8259 parser (`parse`) with `line:col` errors.
- Compact and indented writers.
- `Tokenizer`: a streaming reader of events for large inputs.
- Typed conversion with `#[derive(Json)]` and the `ToJson` / `FromJson`
  traits: `from_str`, `to_str`, `to_value`, `from_value`, as in std's
  `nabion` module.
- JSON Pointer.
- Tested against JSONTestSuite. Needs Nabi 0.1 or later.
