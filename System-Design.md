Awesome—let’s size **both** options around your Ring Alarm Pro (AC-only) and give you clear parts/specs. I’ll assume a conservative continuous draw of **15 W** (it’s usually \~10–15 W; LTE bursts can spike briefly). If you later add a modem/ONT or more gear, we can re-run numbers.

---

# DIY Build (Panels + MPPT + LiFePO₄ + Inverter)

## Load & Targets

* **Ring load:** 15 W continuous → **360 Wh/day**
* **Goal:** Work year-round with margin; 24–48 h autonomy on battery alone.

## Right-size it (12 V system; simple & efficient)

### Battery

* **1 day autonomy:** 360 Wh ÷ (usable 85%) ≈ **425 Wh** → at 12.8 V ≈ **33 Ah** → choose **12 V 50 Ah LiFePO₄** (640 Wh, plenty of headroom).
* **2 days autonomy:** 720 Wh target → **12 V 100 Ah LiFePO₄**.

> Tip: Pick LiFePO₄ with a proper BMS and **low-temp charge protection** if the battery can see <0 °C.

### Solar array

* Daily harvest needed ≈ 360 Wh.
* Using **4.5 peak-sun hours** (NC-ish average) and \~75% overall charging efficiency:
  360 Wh ÷ (4.5 h × 0.75) ≈ **107 W** → add winter/cloud margin: **160–200 W**.
* If you want strong winter resilience: **200–300 W**.

### Inverter (Ring is AC-only)

* **Pure-sine 150–300 W** min, **idle <3 W** (critical for solar). “Eco/sleep” mode preferred.

### Charge controller (MPPT)

* **100 V / 20–30 A MPPT** (lets you use common 200–300 W panels in series/parallel at 12 V).

### Protection & wiring (typical for a 12 V/30 A class build)

* **PV → MPPT:** 10–12 AWG PV wire; MC4 inline fuse/breaker sized to panel Isc × 1.25.
* **Battery ↔ MPPT:** short, thick leads (6–8 AWG). **Fuse 40 A** at battery positive.
* **Battery → inverter:** 8–6 AWG; **50–60 A fuse** near battery (300 W inverter ≈ 25 A at 12 V; add headroom).
* **DC distribution block** + labels; bond grounds; weatherproof enclosure (NEMA) for gear.

### Typical parts (by spec, not brand)

* 1× **200–300 W** solar panel (or 2× 100–160 W).
* 1× **MPPT 100/30** (or 100/20 for ≤200 W arrays).
* 1× **12 V 50–100 Ah LiFePO₄** (choose capacity per autonomy).
* 1× **150–300 W pure-sine inverter**, idle <3 W, eco mode.
* Fuses/breakers (PV, battery, inverter), 6–12 AWG cable, lugs, glands, ground rod/strap.

### Expected runtimes (battery only, no sun)

* **50 Ah (640 Wh) LiFePO₄:** \~640 Wh × 0.85 / 15 W ≈ **36 hours**.
* **100 Ah (1280 Wh):** \~1280 Wh × 0.85 / 15 W ≈ **72 hours** (\~3 days).

### MPPT charge profile (LiFePO₄—typical; follow your battery’s datasheet)

* Bulk/Absorb: **14.2–14.6 V**, Absorb time short (10–20 min or SOC-based).
* Float: **13.5–13.6 V** (or disabled if the battery maker advises).
* Low-temp charge cutoff: **0 °C** (use heated battery or protected location if needed).

### One-line wiring (DIY)

```
Panel(s) → PV fuse/disconnect → MPPT → (40 A fuse) → Battery → (50–60 A fuse) → Inverter → Ring AC adapter
(Chassis grounds bonded; lightning/SPD as appropriate)
```

---

# Plug-and-Play Solar Power Station (EcoFlow / Bluetti / Renogy class)

Easiest path: a **portable power station** (LiFePO₄ recommended) + folding/ridged panel. These have built-in MPPT + inverter + BMS + UPS-style pass-through.

## Pick a capacity (runtime at \~15 W load)

(Assuming \~85% net efficiency AC out)

* **EcoFlow River 2 Max (512 Wh LiFePO₄):** 512 × 0.85 / 15 ≈ **29 h**.
* **EcoFlow River 2 Pro (768 Wh):** ≈ **44 h**.
* **EcoFlow Delta 2 (1024 Wh, LiFePO₄):** ≈ **58 h (\~2.4 days)**.
* **Bluetti EB3A (268 Wh):** ≈ **15 h**.
* **Bluetti EB55 (537 Wh):** ≈ **30 h**.

> Want 2–3 days without sun? Aim for **\~1 kWh** class (Delta 2 / \~1000 Wh unit).

## Solar input for daily sustain

* To offset 360 Wh/day, with \~75% charging efficiency and \~4.5 PSH:
  360 ÷ (4.5 × 0.75) ≈ **107 W** → choose **160–200 W** panel for margin.
* Winter/cloud margin: **200–300 W**.

## What to buy (by spec)

* 1× power station (\~**512–1024 Wh LiFePO₄**; **UPS/passthrough** feature recommended).
* 1× **160–220 W** folding or rigid **solar panel** compatible with your unit’s input voltage/current.
* MC4 ↔ power-station adapter (often included).

## Setup

1. Keep the power station **indoors**; run a short AC cord to the Ring.
2. Mount the panel(s) with good tilt; connect via included MPPT input.
3. Enable **UPS/pass-through** so the Ring runs from wall power while the station stays topped up; in an outage it switches to battery automatically, and the panel recharges when the sun returns.

---

# Which should you choose?

* **Want dead-simple + portable?** Power station + 160–220 W panel. You’ll be done in minutes, great UI, safe BMS, UPS behavior.
* **Want maximum efficiency, lowest idle losses, and easy expansion?** DIY 12 V LiFePO₄ + MPPT + **very low-idle** pure-sine inverter. It’s cheaper per Wh and scales (add panels/batteries later).

---

# Quick bill of materials (both paths)

**DIY path**

* 200–300 W panel, 100/20–100/30 MPPT, 12 V 50–100 Ah LiFePO₄, 150–300 W pure-sine inverter (idle <3 W), PV fuse, 40 A battery fuse, 50–60 A inverter fuse, 6–12 AWG wiring, lugs, NEMA enclosure, ground kit.

**Power-station path**

* 512–1024 Wh LiFePO₄ power station (UPS capable), 160–220 W solar panel + adapter, short AC cable to Ring.

---

If you tell me:

* **Your city/ZIP** (for local winter sun-hours) and
* Whether you’ll **ever add a modem/ONT or another device**,

…I’ll recalc panel/battery sizes precisely, give **exact fuse sizes**, **wire gauges** by run length, and a **step-by-step placement plan** for your space.
