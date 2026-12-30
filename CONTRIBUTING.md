# Contributing to `blood-margin`

`blood-margin` is a pure, deterministic, zero-capability (`caps: []`), zero-float perpetual futures & spot cross/isolated margin, liquidation, and funding engine written in Blood.

## Non-Negotiable Invariants

- **`caps: []` stays empty:** Never add `.Fs`, `.Net`, `.Clock`, `.Env`, or `.Process` to `package.blood` or add host-service `needs` to production functions.
- **Zero floating-point operations:** Every notional, unrealized PnL, tiered initial/maintenance margin, bankruptcy price, liquidation price, funding cashflow, and ADL priority score uses exact fixed-point integer arithmetic (`PRICE_SCALE = 10^6`, `QTY_SCALE = 10^6`, `BPS_SCALE = 10_000`, `FUNDING_SCALE = 10^9`) and overflow-checked 128-bit/192-bit widening arithmetic.
- **Conservative directional rounding:** Required initial/maintenance margin and fees always round **up (`ceil`)**; unrealized PnL and free collateral always round conservatively (**toward `-infinity` / `floor`**); Long liquidation/bankruptcy prices round **up (`ceil`)** and Short liquidation/bankruptcy prices round **down (`floor`)** so triggers fire early, never late.
- **Exact zero-sum funding conservation:** `sum(cashflows) + protocol_dust == 0` holds identically for every settlement, with non-negative `protocol_dust >= 0` whenever long and short open interest are balanced.

## Local Verification

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
blood-mutants --repo . --workers 4 --fail-under 85
```

Keep benchmarks in `bench_tests.blood` so downstream `caps: []` consumers resolve cleanly. Contributions are dual-licensed under **`MIT OR Apache-2.0`**.
