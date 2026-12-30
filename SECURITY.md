# Security Policy (`blood-margin`)

> **Pre-Alpha / Unaudited:** `blood-margin` is experimental and has not undergone an independent security audit.

## Security Scope

High-priority issues for `blood-margin` include:
- Silent integer overflow, underflow, truncation, or non-conservative rounding errors in 128-bit/192-bit widening arithmetic, margin tiers, or liquidation/bankruptcy price formulas
- Discontinuous or non-monotonic tiered maintenance margin schedules accepted by `validate_market_spec`
- Under-collateralization or late liquidation triggers (Long liquidation price rounding down or Short liquidation price rounding up)
- Violations of zero-sum funding conservation (`sum(cashflows) + protocol_dust != 0`) or negative rounding dust on balanced open interest
- Non-deterministic Auto-Deleveraging (`rank_adl_candidates`) priority ordering or tie-breaking
- Any accidental capability creep out of `caps: []` or introduction of floating-point arithmetic

## Private Disclosure

Do **not** file public issues for security bugs. Report privately via **GitHub Security Advisories** ("Security" -> "Report a vulnerability") with a minimal reproducer or seeded test case.
