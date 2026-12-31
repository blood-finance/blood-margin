# `blood-margin` — Agent & Contributor Guide

Deterministic cross/isolated derivatives margin, discrete liquidation prices, ADL, and zero-sum funding (`caps: []`). (Verified on Blood `0.0.28`.)

## 1. Fast Orientation
```sh
blood map .                  # Package modules & public symbols
blood show blood_margin.Error  # Inspect typed error / core definitions
```

## 2. File Map
- `math.blood` — Exact 128-bit integer basis-point and mark-price PnL arithmetic
- `market.blood` — Contract specifications, leverage tiers, and initial/maintenance margin schedules
- `funding.blood` — Zero-sum perpetual funding rate accrual
- `engine.blood` — Cross/isolated equity, health checks, liquidation price, and ADL engine
- `margin_tests.blood / bench_tests.blood` — Conservation, liquidation, fuzz, and benchmark suites

## 3. Hard Invariants
- Strict `caps: []` and zero IEEE-754 floats.
- Preserve zero-sum funding conservation and conservative rounding on maintenance/liquidation thresholds.
- Keep `bench_*` functions strictly in `bench_tests.blood` and `blood lint` at `0` findings.

## 4. Mandatory Verification Gate
```sh
blood check --all-errors && blood lint
blood test && blood test --release --engine native
blood test --release --guard=underflow && blood test --release --asan
blood test --fuzz 5s
blood-mutants --repo . --diff origin/main --fail-under 90
```
