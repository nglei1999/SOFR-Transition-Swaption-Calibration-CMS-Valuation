# Project: Swap Curve Bootstrapping, Swaption Calibration & CMS Valuation

A three-part quantitative finance project covering modern multi-curve fixed income
methodology - from OIS/SOFR curve construction through SABR swaption calibration
to CMS convexity adjustment via static replication.

---

## Project Structure

```
├── part1_bootstrapping_swap_curves.py   # OIS / LIBOR curve bootstrapping
├── part2_swaption_calibration.py        # DD and SABR swaption calibration
├── part3_cms_valuation.py               # CMS leg pricing + convexity correction
└── Swap and Swaption Markets.xlsx       # Market data (not included in repo)
```

---

## Part 1 - Bootstrapping Swap Curves

**P1.** LIBOR single-curve vs multi-curve (OIS-discounted) discount factors  
**P2.** OIS (SOFR) discount curve — D_OIS(0, T) out to 50Y  
**P3.** Term SOFR 3-month forward rates — bootstrapped quarterly

### Key methods
- `bootstrap_ois()` — iterative self-referential OIS bootstrap (annual fixed leg, stub periods handled)
- `bootstrap_libor_single()` — classic single-curve LIBOR bootstrap (semi-annual, 30/360)
- `bootstrap_libor_multi()` — multi-curve projection curve with OIS discounting
- `bootstrap_term_sofr()` — quarterly Term SOFR curve solved via Brent's method per pillar

### Run
```bash
python part1_bootstrapping_swap_curves.py
```

---

## Part 2 - Swaption Calibration (DD and SABR)

**P1.** Displaced-Diffusion calibration — σ and β per slice  
**P2.** SABR calibration — α, ρ, ν per slice (β_CEV = 0.75 fixed)  
**P3.** Implied vol profiles and smile fit plots

### Models
**Displaced-Diffusion** (Neo & Tee 2018, §3.2):
```
dF_t = σ [β F_t + (1−β) F_0] dW_t
```
Closed form via Black-76 on displaced variables: F′ = F/β, K′ = K + (1−β)/β·F, σ′ = βσ

**SABR** (Hagan et al. 2002):
```
dF_t = α_t F_t^β dW_t,   dα_t = ν α_t dZ_t,   ⟨dW, dZ⟩ = ρ dt
```
Lognormal vol via the Hagan ATM/smile approximation formula.

### Calibration
Two-stage optimiser: `differential_evolution` (global search) → `L-BFGS-B` (local polish).  
All 16 market slices + synthetic 30×30 smile are calibrated sequentially.  
**Expect ~5–10 minutes of runtime.**

### Run
```bash
python part2_swaption_calibration.py
```

---

## Part 3 - CMS Valuation via Static Replication

**P1.** PV of CMS 10Y semi-annual leg (5-year term)  
**P2.** PV of CMS 2Y quarterly leg (10-year term)  
**P3.** Forward swap rate vs CMS rate — convexity correction table and plots

### Method — Carr–Madan h''(K) static replication
Under the annuity measure, E^A[S_T] = F_S. CMS coupons are paid under the OIS
payment-date measure, introducing a convexity adjustment:

```
CMS Rate = F_S + Conv. Adj.

Conv. Adj. = (1/D_OIS(T_pay)) * [
    ∫_{F_S}^∞  h''(K) V_pay(K) dK  +
    ∫_0^{F_S}  h''(K) V_rec(K) dK
]
```

where h(K) = K / IRR(K), IRR is the OIS-anchored bond annuity,
and swaption prices V_pay/rec are priced using SABR-calibrated vols from Part 2.

SABR parameters are bilinearly interpolated across the calibrated grid
for arbitrary (expiry, tenor) pairs.

### Run
```bash
python part3_cms_valuation.py
```

---

## Requirements

```
numpy
pandas
scipy
matplotlib
openpyxl
```

Install with:
```bash
pip install numpy pandas scipy matplotlib openpyxl
```

---

## Data

Place `Swap and Swaption Markets.xlsx` in the same directory as the scripts.  
The workbook must contain the following sheets:

| Sheet name        | Contents                                         |
|-------------------|--------------------------------------------------|
| `LIBOR (legacy)`  | Tenor, Product (LIBOR/IRS), Par Rate             |
| `OIS (Term SOFR)` | Tenor, Par Rate                                  |
| `Swaption`        | Expiry, Tenor, 11 implied vols (−200 to +200 bp) |

> **Note:** OIS (SOFR) rates are hard-coded in Part 1 from a market snapshot
> and do not require a dedicated Excel sheet.

---

## Module dependencies

```
part1_bootstrapping_swap_curves.py
    └── (standalone)

part2_swaption_calibration.py
    └── imports: part1_bootstrapping_swap_curves

part3_cms_valuation.py
    └── imports: part1_bootstrapping_swap_curves
    └── imports: part2_swaption_calibration
```
