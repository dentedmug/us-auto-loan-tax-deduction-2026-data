# US Auto Loan Interest Deduction & Section 179 Vehicle Data (2026)

Open-source JSON reference dataset covering the **One, Big, Beautiful Bill Act (OBBBA)** auto loan interest deduction (IRS Schedule 1-A / Form 1098-VLI), US final assembly VIN prefix rules (`1`, `4`, `5`), MAGI phase-out thresholds, and **IRS Section 179** heavy vehicle (>6,000 lbs GVWR) deduction caps for tax years 2025–2028.

Interactive calculators & full model-by-model lookups:
- **[CarFinanceLab.com](https://carfinancelab.com/)** — Free 2026 Auto Loan Interest Deduction & MAGI Phase-Out Calculator
- **[2026 Qualifying Vehicle List & VIN Checker](https://carfinancelab.com/cars/)** — 50 popular 2026 models with US vs. non-US assembly verification
- **[2026 Section 179 Heavy Vehicle List (>6,000 lbs)](https://carfinancelab.com/section-179/)** — 30 SUVs, pickups, and cargo vans with Form 4562 limits

## Key Rules Summary

- **Auto Loan Interest Deduction (2025–2028)**: Up to **$10,000/year** above-the-line deduction for new personal-use vehicles (<14,000 lbs GVWR) with US final assembly (VIN starts with `1`, `4`, or `5`). Phases out by $200 per $1,000 (or fraction thereof) above **$100,000 MAGI** (Single) / **$200,000 MAGI** (Married Filing Jointly).
- **Section 179 Heavy SUV Cap**: **$32,000** for 2026 (up from **$31,300** in 2025) for vehicles over 6,000 lbs GVWR; full-size pickups with a 6+ ft bed and commercial cargo vans are uncapped up to the annual Section 179 limit.

## Files

- `qualifying-vehicles-2026.json` — 50 popular 2026 models with US final assembly status, plant locations, and VIN prefix notes.
- `section-179-heavy-vehicles-2026.json` — 30 heavy SUVs, pickups, and vans (>6,000 lbs GVWR) with 2026 cap classifications.
- `obbba-rules-2026.json` — Statutory thresholds, phase-out formulas, and VIN WMI prefixes.
- `LICENSE` — MIT License.
