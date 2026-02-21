# FPV Field Guide — Printable Reference Cards

Printable A4 reference cards for FPV flying. Two pages, 16 business-card-sized cards total. Cut out, laminate, and take to the field.

Built for the **BetaFPV Pavo20 Pro II** with **DJI O4 Pro**, **ELRS 2.4 GHz**, and **EdgeTX** — but most cards are generic enough to be useful for any 2–6S LiPo/LiHV setup.

---

## Cards Overview

### Page 1 — Batteries · Radio · Video

| # | Front | Back |
|---|-------|------|
| 1 | LiHV specs & parallel charging (3S 550/680 mAh) | LiHV survival rules |
| 2 | LiPo specs & parallel charging (3S 550/650/1000 mAh) | LiPo survival rules |
| 3 | ELRS 2.4 GHz setup & safe thresholds | EdgeTX alarm setup (step-by-step) |
| 4 | DJI Goggles 3 + O4 Pro flying setup | O4 Pro recording (VTX + Goggles POV) |
| 5 | LiPo/LiHV universal formulas (any S count) | Voltage quick reference table (1S–6S) |

### Page 2 — Pavo20 Pro II · Betaflight · Field Ops

| # | Front | Back |
|---|-------|------|
| 6 | Pre-flight checklist (Pavo20-specific) | BF PID reference (P/I/D/F/D-Max per axis) |
| 7 | BF filter reference (gyro + D-term, stock 4.5.0) | BF failsafe setup (Stage 1/2, ELRS config) |
| 8 | Post-flight checklist | Emergency LiPo handling |
| — | Pavo20 Pro II quick specs | — |

---

## How to Print

1. Open `fpv-field-guide.html` in Chrome or Edge
2. **Ctrl+P** (or Cmd+P on Mac)
3. Set:
   - Paper size: **A4**
   - Margins: **None**
   - Scale: **100%**
   - ☑ **Background graphics**
4. Print both pages
5. Cut along the dashed lines
6. Laminate for field use

---

## Hardware This Was Built For

| Component | Model |
|-----------|-------|
| Quad | BetaFPV Pavo20 Pro II |
| FC | F4 BETAFPVF405 · BF 4.5.0 |
| Motors | LAVA 1104 7200KV |
| Props | Gemfan 2218 3-blade |
| VTX | DJI O4 Pro Air Unit |
| Goggles | DJI Goggles 3 |
| Radio | EdgeTX + ELRS 2.4 GHz |
| Batteries | 3S LiHV 550/680 mAh · 3S LiPo 550/650/1000 mAh |

---

## Customising

All cards are plain HTML/CSS — no build tools, no dependencies, no JavaScript. Open in any text editor and adjust values directly.

Key things you might want to change:

- **Battery capacities** — update the `<td>` values in the LiHV/LiPo spec tables
- **PID values** — edit the PID reference table to match your actual tune
- **Parallel charge amps** — recalculate as `N × capacity_in_Ah`
- **Card colours** — each topic has a CSS class (`.lipo`, `.telem`, `.dji`, `.formula`) with its own accent colour

---

## Notes

- BF 2025.12+ has a confirmed boot regression on the Pavo20 Pro — the filter card includes a warning; stay on 4.5.0 until resolved
- PID values on card 6B are stock BF 4.5.0 baseline for 1104 7200KV on 3S — adjust P ±5 first, D last
- The plastic FC damper nuts on the Pavo20 Pro are known to loosen; the pre-flight card reminds you to check them (replace with metal nuts)
- RPM filtering is OFF on the filter card — the F4 AIO does not support bidirectional DSHOT

---

## License

MIT — use, modify, and share freely.
