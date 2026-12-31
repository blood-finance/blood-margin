<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
    <img src="assets/banner-dark.svg" alt="blood-margin — Deterministic cross/isolated margin, discrete liquidation, ADL & zero-sum funding" width="100%" />
  </picture>
</div>

<p align="center">
  <strong>Deterministic cross/isolated margin, discrete liquidation, ADL &amp; zero-sum funding.</strong>
</p>

<p align="center">
  <a href="https://github.com/anomalyco/blood"><img src="https://img.shields.io/badge/Blood-0.0.28-dc2626?style=flat-square" alt="Blood 0.0.28" /></a>
  <img src="https://img.shields.io/badge/caps-none%20%5B%5D-dc2626?style=flat-square" alt="caps: []" />
  <a href="https://github.com/jackrdye/blood-mutants"><img src="https://img.shields.io/badge/mutants-91.30%25-238636?style=flat-square" alt="Mutation kill rate 91.30%" /></a>
  <a href="LICENSE-MIT"><img src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-1f6feb?style=flat-square" alt="MIT OR Apache-2.0" /></a>
</p>

<p align="center">
  <a href="#worked-edge-case-zero-sum-funding--dust-conservation">Demo</a> ·
  <a href="#install">Quickstart</a> ·
  <a href="#verification--performance-scorecard">Scorecard</a> ·
  <a href="https://github.com/blood-finance">Blood Finance Org</a>
</p>

> [!WARNING]
> **Pre-alpha / unaudited.** Built on pre-alpha `anomalyco/blood` (`v0.0.28`). Not audited and not intended for production real-money funds — use synthetic data only.

## Worked Edge Case: Zero-Sum Funding & Dust Conservation

When open interest splits across fractional positions, naive per-position rounding silently leaks units out of the exchange ledger. In `blood-margin`, `settle_funding` uses single-rounding 192-by-128 integer arithmetic (`ceil` for payers, `floor` for receivers) and accounts for every sub-unit as explicit `protocol_dust` (`sum(cashflows) + protocol_dust == 0`), verified directly in [`margin_tests.blood`](margin_tests.blood) at mark `65_000_123_456` (`$65,000.123456`) and rate `+0.01%` (`+100_000`):

| Position Slot | Side & Qty (`10^-6` BTC) | Rounding Direction | Cashflow (`10^-6` USD) |
| :--- | :--- | :--- | ---: |
| `[0]`, `[1]`, `[2]` (3 Longs) | `333_333` each (`0.333333` BTC × 3) | Payers round **up (`ceil`)** | `-2_166_669` × 3 = **`-6_500_007`** |
| `[3]` (1 Short) | `999_999` (`0.999999` BTC) | Receiver rounds **down (`floor`)** | **`+6_500_005`** |
| `[4]` (zero-qty slot) | `0` | No-op | `0` |
| **Settlement Conservation** | **Balanced OI (`999_999` vs `999_999`)** | `total_paid` / `total_received` / `protocol_dust` | **`6_500_007` paid / `6_500_005` received / `2` dust = `0` unaccounted** |

The negative-rate case (`-0.015%`, `-150_000`) obeys the same runtime invariant (`9_750_009` paid / `9_750_006` received / `3` dust = `0` unaccounted). Reproduce all 17 margin, liquidation, funding, and ADL tests locally with `blood test`.

> Star `blood-margin` to keep these funding and liquidation test cases handy.

## Install

```sh
blood pkg add github:blood-finance/blood-margin@v0.1.0 --name blood_margin
```

Or pin directly in `package.blood` with zero ambient capabilities:

```blood
deps: [
    Dep {
        name: "blood_margin"
        source: .Git {
            url: "https://github.com/blood-finance/blood-margin"
            tag: "v0.1.0"
        }
        caps: []
    }
]
```

```sh
blood pkg lock && blood map blood_margin
```

## Quick Example

```blood
namespace demo

pub fn run_demo() -> blood_margin.IsolatedMetrics fails { blood_margin.Error } {
    let tiers: Vec<blood_margin.MarginTier> = blood_margin.build_continuous_tiers([
        blood_margin.TierInput { max_notional: 50_000_000_000, im_bps: 100u32, mm_bps: 40u32 },
        blood_margin.TierInput { max_notional: 250_000_000_000, im_bps: 200u32, mm_bps: 50u32 },
        blood_margin.TierInput { max_notional: 1_000_000_000_000, im_bps: 500u32, mm_bps: 100u32 },
    ])?
    let btc_perp: blood_margin.MarketSpec = blood_margin.MarketSpec {
        market_id: 1u32,
        max_leverage: 100u32,
        tiers,
        fee_bps: 5u32,
        tick_size: 100_000,
    }
    let pos: blood_margin.Position = blood_margin.Position {
        market_id: 1u32,
        side: blood_margin.PositionSide.Long,
        mode: blood_margin.MarginMode.Isolated,
        qty: 500_000,
        entry_price: 65_000_500_000,
        isolated_collateral: 3_250_000_000,
        realized_pnl: 0i64,
    }
    blood_margin.evaluate_isolated_position(pos, btc_perp, 66_000_000_000)?
}
```

## Verification & Performance Scorecard

Check/lint/test/fuzz verified on Blood `0.0.28` `#43475fb3`; baseline mutants/benchmarks measured on Apple M4 Max (`macos-arm64`, Blood `0.0.26` `#26b18274`; benchmark timings vary with CPU model and machine load):

| Axis | Verified Status (`Blood 0.0.28 #43475fb3` check/lint/test/fuzz; baseline mutants/benches `0.0.26`, Apple M4 Max) |
| :--- | :--- |
| **Capability Isolation** | `caps: []` · zero production `needs {}` host services · zero IEEE-754 floats |
| **Checks & Sanitizers** | `blood check --all-errors` · `0` lint (`{"lexicon": true}`) · **17/17** VM & `-O3` · `--guard=underflow` · `--asan` |
| **Timed VM Fuzzing** | `blood test --fuzz 5s` — **0 failures** (**77 cases**, 19 corpus, **765 edges** observed across multi-tier liquidations, zero-sum funding, and ADL) |
| **Mutation Testing** | [`blood-mutants`](https://github.com/jackrdye/blood-mutants) unfiltered: **91.30%** (**189/207** killed, **18** survivors at zero-boundary comparisons, **0 unviable**, **0** timeouts) |
| **Native `-O3` Speed** | `bench_evaluate_cross_10_positions`: **7,427.6 ns/iter** (~0.74 µs/position) · `bench_settle_funding_100_positions`: **4,994.7 ns/iter** (~49.9 ns/position) |

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
```

| Benchmark | Sampled Median (`-O3`, Apple M4 Max) | p95 | Peak RSS | Notes |
| :--- | ---: | ---: | ---: | :--- |
| `blood_margin.bench_evaluate_cross_10_positions` | **7,427.6 ns/iter** | 7,675.9 ns | 1.8 MiB | 10 cross positions across 5 multi-tier markets + tier-aware pre-trade `can_open_order` check |
| `blood_margin.bench_settle_funding_100_positions` | **4,994.7 ns/iter** | 5,079.4 ns | 1.7 MiB | 100 balanced perpetual positions (50 Long / 50 Short) with exact 192-by-128 rounding & dust conservation (~20.0M pos/sec) |

## Features (`v0.1.0`)

- **Capability Isolation (`caps: []`):** Declares `caps: []` in `package.blood` with zero production `needs { ... }` host services — keeping all margin, liquidation, and settlement math isolated from `.Net`, `.Fs`, `.Clock`, `.Env`, and `.Process` host access.
- **Exact 128-bit / 192-bit Fixed-Point Math ([`math.blood`](math.blood)):** Fixed scales `PRICE_SCALE = 10^6` (`$65,000.50 = 65_000_500_000`), `QTY_SCALE = 10^6`, `BPS_SCALE = 10_000`, and `FUNDING_SCALE = 10^9` (`+0.01% = +100_000`), with overflow-checked `mul_div_floor_u64`, `mul_div_ceil_u64`, `mul_div_toward_zero_i64`, `mul_div_floor_i64`, and exact 192-by-128 division (`div_round_u192_by_u128`).
- **Conservative Directional Rounding:**
  - Position notional, required initial/maintenance margin, and fees always round **up (`ceil`)**.
  - Unrealized PnL and free collateral always round conservatively (**toward `-infinity` / `floor`**: gains round down, losses round away from zero).
  - Long bankruptcy and liquidation prices round **up (`ceil`)** and Short bankruptcy and liquidation prices round **down (`floor`)** so triggers fire early, never late.
- **Continuous Tiered Margin Schedules ([`market.blood`](market.blood)):** `build_continuous_tiers` and `validate_market_spec` enforce strictly ascending `max_notional`, `0 < mm_bps < im_bps <= 10_000`, `tiers[0].im_bps >= ceil(10_000 / max_leverage)`, non-decreasing tier rates, and exact boundary continuity `mm(N) = ceil(N * mm_bps / 10_000) - maintenance_amount`. Strict `select_tier` enforces `max_notional` on pre-trade admission while `select_tier_clamped` clamps over-limit existing positions to the top tier so liquidation and ADL are never blocked on adverse moves.
- **Isolated & Cross Margin Engine ([`engine.blood`](engine.blood)):**
  - `evaluate_isolated_position` & `isolated_liquidation_price`: computes notional, conservative `unrealized_pnl`, equity, clamped top-tier IM/MM, margin ratio (`bps`), bankruptcy price, exact discrete multi-tier liquidation price with 100% parity against discrete `floor`/`ceil` `equity(p) <= mm(p)` (ignoring overflowing non-minimal upper-tier short candidates), and `is_liquidatable`.
  - `evaluate_cross_account` & `can_open_order`: multi-market cross-margin portfolio netting (ring-fencing isolated positions and aggregating same-market cross exposure to block tier-splitting), `AccountHealth` classification (`Healthy`, `InitialMarginBreach`, `Liquidatable`, `Bankrupt`), `available_balance`, and incremental-IM + fee pre-trade checks with strict `max_notional` enforcement.
- **Zero-Sum Funding Settlement & Deterministic ADL ([`funding.blood`](funding.blood)):**
  - `settle_funding`: single-rounding 192-by-128 funding settlement (`ceil` for payers, `floor` for receivers) with permutation-invariant unsigned `total_paid`/`total_received` aggregation, explicit `protocol_dust` tracking, and exact conservation (`sum(cashflows) + protocol_dust == 0`, with `0 <= protocol_dust <= positions.len()` on balanced open interest).
  - `rank_adl_candidates`: strictly integer Auto-Deleveraging priority score (`pnl_pct_bps * effective_leverage_bps`), descending order, deterministic tie-breaking by ascending `position_idx`.

## Contributing & Security

See [AGENTS.md](AGENTS.md) (for coding agents & fast repo orientation), [CONTRIBUTING.md](CONTRIBUTING.md), and [SECURITY.md](SECURITY.md).

## License

Dual-licensed under **`MIT OR Apache-2.0`** ([LICENSE-MIT](LICENSE-MIT) / [LICENSE-APACHE](LICENSE-APACHE)).
