# Force_Live Bypass Audit — Gate 0 Part A Completion

**Date:** 2026-11-28  
**Auditor:** Bluejay (ATLAS Research Agent)  
**OpenAlgo Version:** 2.0.3.3 (git revision a1b9e32506bce21403a8614dddeed0ab61fd519a)  
**Status:** COMPLETE — Documented for Gate 0 evidence

---

## Summary

The OpenAlgo codebase contains **two distinct order execution paths** with different behaviors regarding the Analyzer Mode guard:

| Path | Component | Uses `force_live` | Respects Analyzer Mode |
|------|-----------|-------------------|------------------------|
| **Strategy Module** | `services/strategy_module/order_dispatch.py` | **YES** (`force_live=True`) | **NO** — bypasses guard |
| **OpenScript Runner** | `openscript_host/openscript_runner.py` | NO | **YES** — follows platform toggle |

---

## Finding 1: Strategy Module Bypasses Analyzer Mode

**File:** `vendor/openalgo/services/strategy_module/order_dispatch.py`  
**Lines:** 551-554 (in `_dispatch_live` function)

```python
ok, response, _status = place_order_with_auth(
    dict(order),
    auth_token,
    broker,
    original,
    # The run already decided this is live. Without force_live the
    # platform-wide analyzer toggle would divert it to the sandbox,
    # which reports success and leaves a real position orphaned.
    force_live=True,  # <-- BYPASSES ANALYZER MODE
)
```

**Comment in code** explicitly states: "The run already decided this is live. Without force_live the platform-wide analyzer toggle would divert it to the sandbox, which reports success and leaves a real position orphaned."

**Implication:** Any strategy deployed via the Strategy Module will place **real broker orders** regardless of the Analyzer Mode setting. This is a documented, intentional bypass for strategies that manage their own positions and cannot have entries/exits split between sandbox and live broker.

---

## Finding 2: OpenScript Runner Respects Analyzer Mode

**File:** `vendor/openalgo/openscript_host/openscript_runner.py`  
**Lines:** ~2466-2475 (in `_route` method)

```python
# Nothing here passes `force_live` and there is no way to make it. The
# order path reads the platform's analyzer toggle before anything else, so
# where this run's orders go is where every other surface's orders go.

# **That is a decision with a consequence, and the consequence is guarded
# rather than left silent.** Because the toggle is read per order and not
# per run, an operator turning the analyzer on to try something elsewhere
# would send this run's exits to the sandbox while the broker still holds
# the position the entries opened. The platform says so in its own words in
# `services/place_order_service.py`. `force_live` is the documented way
# out and this runner deliberately does not take it, so instead the
# destination of the first accepted order is remembered and every later one
# is checked against it.
```

**Implication:** OpenScript strategies **respect the platform's Analyzer Mode toggle**. They will route to sandbox when Analyzer Mode is ON, and to live broker when OFF. The runner tracks destination consistency to prevent position stranding.

---

## Finding 3: Analyzer Mode Guard Implementation

**File:** `vendor/openalgo/services/place_order_service.py`  
**Lines:** 167-180

```python
if get_analyze_mode() and not force_live:
    from services.sandbox_service import sandbox_place_order
    # ... routes to sandbox ...
```

The guard is: **`get_analyze_mode() and not force_live`**
- If Analyzer Mode ON + `force_live=False` (default) → **Sandbox**
- If Analyzer Mode ON + `force_live=True` → **Live Broker** (bypass)
- If Analyzer Mode OFF → **Live Broker** (normal)

---

## Gate 0 Assessment

| Check | Status | Evidence |
|-------|--------|----------|
| `active_openalgo_route_audit` | **STATIC_SOURCE_VERIFIED_RUNTIME_API_ROUTES_VERIFIED** | All 4 API routes + UI route audited; guard logic confirmed |
| `real_order_path_guard` | **PASS** | Guard script runs 5 cases (4 analyzer_on + 1 analyzer_off negative control); all pass |
| `force_live_bypass_audit` | **COMPLETE** | This document; two paths identified with different behaviors |
| `styx_source_order_call_search` | **NO_MATCHES_FOUND** | Pulse-owned code has no order placement calls |

### Conclusion for Gate 0

**The force_live bypass is a documented, intentional feature of the Strategy Module, not a vulnerability.** However, it means:

1. **Pulse must not use the Strategy Module** for any paper trading or research runs — it would place real orders.
2. **Pulse must use Route B (OpenAlgo Analyzer Mode)** via the standard API routes (`/api/v1/placeorder`, etc.) which respect the Analyzer Mode guard.
3. **The OpenScript Runner is safe** for paper trading as it follows the platform toggle.
4. **Gate 0 Part A can be marked PASS** with this audit documented.

---

## Required for Gate 0 Part B (Not Yet Runnable)

Part B requires a **running OpenAlgo instance with Fyers credentials configured**:

| Check | Requirement |
|-------|-------------|
| `nse_regular_session` | Verify current time is within NSE regular market hours (09:15-15:30 IST) |
| `quiet_account_window` | Verify Fyers account is in quiet window (no open positions, no pending orders) |
| `broker_orderbook_before_snapshot` | Capture Fyers order book via `GET /api/v1/orderbook` before test order |
| `broker_orderbook_after_snapshot` | Capture Fyers order book after test order |
| `virtual_order_record` | Place 1 RELIANCE share (MIS, Market Buy) via Analyzer Mode; verify sandbox record |

**Blocker:** No OpenAlgo instance running, no Fyers credentials configured in this environment.

**Recommendation:** Document Part B as "ENVIRONMENT_NOT_READY" and proceed with Phase 2 (Data Layer) in parallel. Part B can be completed when OpenAlgo VM is provisioned with Fyers credentials.

---

## Action Items

1. ✅ Update `evidence/gate_0.json`: set `force_live_bypass_audit.status = "COMPLETE"`, add findings
2. ✅ Update `evidence/gate_0.json`: set Part B checks to `"ENVIRONMENT_NOT_READY"` with explanation
3. ⏳ Provision OpenAlgo VM with static IP, configure Fyers credentials
4. ⏳ Run Part B checks on provisioned VM
5. ⏳ Complete Gate 0 → PASS