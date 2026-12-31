# ISO 2859-1 / ANSI/ASQ Z1.4 — AQL 2.5 Pre-Shipment Sampling Table

Public statistical sampling reference for **General Inspection Level II (Normal Inspection, Single Sampling Plan)** — the global B2B default for Pre-Shipment Inspection (PSI) of consumer goods, electronics, hardware, and OEM batches manufactured in China.

> **Interactive Calculator:** [AQL 2.5 Sampling Calculator](https://sourcingagencyinchina.com/aql-2-5-sampling-calculator) · [Pre-Shipment Inspection (PSI) Guide](https://sourcingagencyinchina.com/pre-shipment-inspection-shenzhen)

---

## 1. Defect Severity Classification

| Defect Class | Standard AQL Limit | Definition & Typical Examples |
| --- | --- | --- |
| **Critical** | **0.0** (`Ac 0 / Re 1`) | Hazardous, unsafe, or non-compliant with mandatory regulations — sharp exposed edges, electrical shock/short hazard, missing mandatory safety warnings, wrong voltage rating, prohibited restricted substances, foreign insects/needles. **A single critical defect fails the entire lot.** |
| **Major** | **2.5** (or `1.5` for high-reliability electronics) | Reduces usability, fails core function, or makes the unit unsaleable — dead-on-arrival unit, missing accessory, incorrect firmware/barcode, cracked housing, mismatched pantone/logo print, failed drop/functionality test. |
| **Minor** | **4.0** | Departure from spec that does not affect usability or safety — tiny cosmetic scuff on non-primary surface, slight inner polybag wrinkle, minor label tilt within tolerance. |

---

## 2. General Inspection Level II — Single Sampling Table (Normal Inspection)

*Arrow-resolved per ISO 2859-1 Table 2-A / ANSI/ASQ Z1.4 Table II-A. Where the nominal code letter has an arrow pointing down or up for a specific AQL column, the effective sample size `n` for that AQL column is noted in parentheses.*

| Production Lot Size (Units) | Code Letter | Nominal Sample Size (`n`) | Critical (`AQL 0.0`) `Ac / Re` | Major (`AQL 2.5`) `Ac / Re` | Minor (`AQL 4.0`) `Ac / Re` |
| --- | :---: | :---: | :---: | :---: | :---: |
| **2 – 8** | `A` | `2` | `0 / 1` | `0 / 1` *(n=5 or 100% if lot < 5)* | `0 / 1` *(n=3 or 100% if lot < 3)* |
| **9 – 15** | `B` | `3` | `0 / 1` | `0 / 1` *(n=5)* | `0 / 1` |
| **16 – 25** | `C` | `5` | `0 / 1` | `0 / 1` | `0 / 1` *(n=3)* / `1 / 2` *(n=8)* |
| **26 – 50** | `D` | `8` | `0 / 1` | `0 / 1` *(n=5)* | `1 / 2` |
| **51 – 90** | `E` | `13` | `0 / 1` | `1 / 2` *(n=20)* / `0 / 1` *(n=5)* | `1 / 2` |
| **91 – 150** | `F` | `20` | `0 / 1` | `1 / 2` | `2 / 3` |
| **151 – 280** | `G` | `32` | `0 / 1` | `2 / 3` | `3 / 4` |
| **281 – 500** | `H` | `50` | `0 / 1` | `3 / 4` | `5 / 6` |
| **501 – 1,200** | `J` | `80` | `0 / 1` | `5 / 6` | `7 / 8` |
| **1,201 – 3,200** | `K` | `125` | `0 / 1` | `7 / 8` | `10 / 11` |
| **3,201 – 10,000** | `L` | `200` | `0 / 1` | `10 / 11` | `14 / 15` |
| **10,001 – 35,000** | `M` | `315` | `0 / 1` | `14 / 15` | `21 / 22` |
| **35,001 – 150,000** | `N` | `500` | `0 / 1` | `21 / 22` | `21 / 22` |
| **150,001 – 500,000** | `P` | `800` | `0 / 1` | `21 / 22` | `21 / 22` |
| **500,001+** | `Q` | `1,250` | `0 / 1` | `21 / 22` | `21 / 22` |

> **Practical Rule on Arrows (Small Lots):** When an arrow points down to a sample size larger than the entire lot, inspect **100% of the lot**. For lots `51–90` (`Code E`, `n=13`), ANSI/ASQ Z1.4 arrows move `AQL 2.5` down to `n=20` (`Ac 1 / Re 2`) or up to `n=5` (`Ac 0 / Re 1`) — clarify in your Purchase Order whether you apply the strict `Ac 0 / Re 1` or expanded `n=20` rule.

---

## 3. Master Carton Pull & Inspection Readiness Rules

1. **80%–100% Packed Rule:** Do not schedule PSI until **100% of units are manufactured** and at least **80% are packed into final export master cartons**. Pulling samples from "loose piles on a QC table" invalidates random sampling.
2. **Random Carton Pull Formula (`√N`):**
   ```text
   Cartons_to_Pull = ceil( sqrt(Total_Export_Cartons) )
   ```
   *Example:* For `400` export cartons, randomly pull `√400 = 20` cartons distributed across top, middle, and bottom pallet layers — **selected solely by the inspector**, never pre-staged by factory staff.
3. **Special Inspection Levels (`S-1` to `S-4`):** Use smaller special-level sample sizes (commonly `S-2` or `S-3`, e.g., `5–13` units) for **time-intensive functional checks, hi-pot/safety tests, barcode verification, ISTA 1A carton drop tests, or destructive teardown checks**.

---

## Related Free Resources on SourcingAgencyInChina.com
- [Interactive AQL 2.5 Sampling Calculator](https://sourcingagencyinchina.com/aql-2-5-sampling-calculator)
- [Shenzhen AQL Inspection Cost Guide](https://sourcingagencyinchina.com/shenzhen-aql-inspection-cost)
- [Sample-to-Mass-Production QC Checklist](https://sourcingagencyinchina.com/china-sample-to-mass-production-qc-checklist)
- [Defect, Rework & Chargeback ROI Calculator](https://sourcingagencyinchina.com/china-defect-rework-chargeback-calculator)
