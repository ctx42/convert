This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Run all tests
go test -v -race ./...

# Run tests for a single package
go test -v -race ./pkg/convert/...
go test -v -race ./pkg/codegen/...

# Run a single test
go test -v -run TestName ./pkg/convert/...

# Regenerate all files in pkg/convert that are marked "DO NOT EDIT"
cd pkg/codegen && go generate
```

## Architecture

The module provides **lossless numeric type conversions** in Go:

- `pkg/convert`: the public API. `init()` in `convert.go` registers the
  handwritten converters (`bool_to_bool.go`, `string_to_*.go`) and calls the
  generated `registerNumeric`.
- `pkg/codegen`: the code generator, not part of the public API. It writes
  every other `*_to_*.go` and `any_to_*.go` file and `numeric_register.go`;
  never edit those by hand. `numericTypes()` in `00_generate_main.go` is the
  list of types, and `Type.ConvActions` in `type.go` is the core algorithm: the
  shortest ordered list of steps for a safe conversion.

### Key design invariants

- Every conversion is **lossless or an error** — no silent truncation or rounding.
- Float-to-integer conversions check for NaN, ±Inf, fractional part, and safe integer range.
- `byte` / `rune` / `time.Duration` are aliases over `uint8` / `int32` / `int64` respectively; the generator handles them via `Type.Alias(...)`.
- `internal/test/test.go` exposes `test.Type{}` used in generated tests to trigger `ErrUnkConv`.
