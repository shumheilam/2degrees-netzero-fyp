# Toward Net-Zero: Sustainable Power Innovations for 2degrees

**ENEL892 Industrial Project (Final Year Project), Auckland University of Technology (AUT)**
BEng (Hons) Electrical & Electronic Engineering, 2026
Industry partner: 2degrees | Supervisor: Dr Ramon Zamora, Senior Lecturer, AUT

> **Status: completed and submitted (October 2026). Simulation only. No hardware was built or tested.**

---

## Project overview

2degrees is a New Zealand mobile operator with over 2,500 cell sites and a commitment to net zero by 2040. This project asks a practical question: *could a cell site run mostly on its own solar and wind generation, with a battery, instead of on grid power?*

A team of five students built a **simulated smart cell site** in MATLAB/Simulink. Solar, wind and battery storage share one **48 V DC bus**, the usual voltage of telecom equipment. The team also did a simplified economic screening for a rural site.

All results are from simulation. Cost inputs are assumed placeholders, not supplier quotes.

---

## System architecture

The **battery converter is the only unit that regulates the 48 V bus** (the "bus master"). Solar and wind are current-injecting sources that reduce their output when the bus voltage rises (curtailment). The grid is a simplified rectifier plus diode.

```
   PV array                    Wind turbine (PMSM)
   10.77 kW                    5 kW
      │                              │
 Buck converter + MPPT         Rectifier + buck
 (15 kHz, P&O)                       │
      │                              │
      └────────────┬─────────────────┘
                   │
        ══════════════════════════  48 V DC bus  ══════════════════
                   │                        │                │
        Bidirectional battery          Site load         Grid (rectifier
        converter (bus master)        (resistive)         + diode, v2)
                   │
        38.4 kWh LiFePO4 battery
```

**Two-level integration.** The solar converter needs a 1 µs time step, while battery dispatch and Deep Sleep act over seconds to hours, so they cannot run in one simulation:

| Level | Time step | What it shows |
|---|---|---|
| Electrical | 1 µs, seconds of simulated time | Bus stability, interface behaviour, curtailment and restart |
| Energy | 1 s to 1 h, up to a year | Energy flows, battery dispatch, grid import, curtailment |

---

## Team and subsystems

| Subsystem | Owner | Scope |
|---|---|---|
| Solar PV generation and **system integration** | Hei Lam Shum | PV array, DC-DC converter, MPPT, curtailment and restart; connects the subsystem models |
| Wind generation | Aziz Osman | 5 kW permanent-magnet generator, rectifier, buck converter, pitch and overspeed protection |
| Battery energy storage | Rohan Chand, Sesh Nadan | Battery bank and bidirectional converter that regulates the bus; dispatch and state-of-charge limits |
| Control and system design | Jacob Jin | Traffic-aware Deep Sleep algorithm (researched as an option), grid branch |
| Economics | All members | Cost, payback and emissions screening |

**Integration status:** solar, battery and wind are merged and tested as one three-source model. The Deep Sleep controller is **not** merged into the electrical model; no mergeable Deep Sleep model was available at submission.

---

## My contribution: solar PV subsystem and system integration

### Solar PV subsystem

Built and validated in MATLAB/Simulink.

| Item | Final design |
|---|---|
| PV array (Pukehangi reference site) | 10S × 5P, 50 × 215.34 W modules, **10.77 kW** at 1,000 W/m² and 25 °C |
| PV array (rural reference site) | 10S × 2P, 4.3 kW |
| Module | Voc 36.3 V, Isc 7.8 A, Vmp 29.1 V, Imp 7.4 A, 60 cells |
| Converter | **Buck only**, 15 kHz. String Vmp is about 291 V at 25 °C and 240 V at 65 °C, always far above the 48 V bus |
| MPPT | Perturb and Observe (P&O) |
| Curtailment | Starts at 50.5 V, disables at 54 V, bus limit 56 V |

**Design change on evidence:** the first proof of concept was a 100 kW array with a boost converter. Once site data and the 48 V bus interface were known, it was replaced by the 10.77 kW array and a buck converter.

### Key solar results (simulation)

| Result | Value |
|---|---|
| Power at MPP, 1,000 W/m², 25 °C | 10.74 kW = **99.7 %** of rated 10.77 kW |
| Averaged converter efficiency | **98.1 %** (about 200 W loss, roughly two thirds in the diode; model parameters only) |
| Temperature effect, 25 → 65 °C | 10.74 → 8.85 kW (about −0.44 %/°C) |

### Integration findings

- **Interface mismatch.** The solar output rose from 0 to about 10.7 kW in roughly 15 ms, about ten times faster than the battery loop could respond, so the converter kept tripping off.
- **Fix.** A minimum off-time of 0.2 s, a 0.1 s duty soft-start and a slow reference walk-down (0.05 V per 10 ms) removed the cycling.
- **Full-battery limit cycle.** Sources cycled on and off when the battery was full and the load small. Fixed in simulation, but the margin to the 54 V disable is only about 1.2 V at 65 °C.
- **Merged three-source test** (12 m/s wind, 65 °C, full battery): bus settles at 51.6 V with solar about 0.94 kW and wind about 3.27 kW sharing a 4.19 kW load.

### Lessons for integration

1. A subsystem validated on a stiff source is not validated for a shared bus.
2. State the time scale of each model in its interface (microseconds for converters, hours for dispatch).
3. Sources that curtail on the same voltage signal share a small load in a way nobody designed, so agree the sharing rule between owners.
4. Total renewable generation is not the same as grid savings.

---

## Six operating scenarios

| # | Scenario | Intended behaviour | Coverage |
|---|---|---|---|
| S1 | Full sun and strong wind | Surplus charges the battery; at full state of charge both sources curtail | Electrical tests |
| S2 | Partly cloudy | Solar fluctuates; battery and wind cover the gaps | Electrical tests |
| S3 | Overcast, no solar | Wind and battery supply the load | Electrical tests |
| S4 | No wind | Solar and battery supply the load | Electrical tests |
| S5 | Low battery state of charge | Battery protected at its reserve floor; grid and generation recharge | Electrical (reserve floor not applied) and energy-level screening |
| S6 | Night and calm | Battery, then grid, supply the load | Electrical and energy-level screening |

The six scenarios were **not** run in the team's dispatch model. The energy-level results come from a simplified hourly balance written for screening.

---

## Energy and economic screening (rural reference site)

From a simplified hourly model (PVWatts solar, simulated wind, flat load, 38.4 kWh battery, no export, no Deep Sleep):

| Case | Share of demand met on site |
|---|---|
| Solar only | about 27 % |
| Wind only | about 47 % |
| Solar + wind | about 64 % |

About a quarter of the solar and wind generation is curtailed, so generation is not the same as grid energy replaced. With the team's assumed costs, simple payback is about **14 years**, close to break-even and sensitive to the assumed wind capital cost (no supplier quote exists). Treat this as a screening indicator, not a business case.

---

## Known limitations and open issues

- **Bus dip when the sun returns to a full battery:** sources disable and the bus drops to about 38 to 40 V for roughly 0.2 s. Tested fixes stopped the disable in all ramp cases except a 10 ms step.
- **Unexplained 14 to 15 Hz oscillation** in the merged model.
- **Grid-loss dip:** with a grid carrying the whole load, losing it dips the bus to about 35 V, below the battery model's 44 V limit.
- **P&O lag** under continuously varying irradiance was not tested.
- Constant-resistance electrical load; constant-power loads were tested only briefly.
- Battery reserve floor not applied in the electrical model.
- Deep Sleep not integrated; no four-subsystem result.
- Simulation only, with assumed costs and one run per test condition.

### Future work

- Merge a Deep Sleep model and run the six scenarios in a single dispatch model.
- Find the cause of the 14 to 15 Hz oscillation and the 38 to 40 V dip.
- Test a constant-power load and the real traffic-driven load profile.
- Replace assumed costs with supplier quotes.
- Validate on hardware.

---

## Technical stack

- **Simulation:** MATLAB/Simulink R2024b, Simscape Electrical (Specialized Power Systems). Merged-bus tests use a fixed-step ode4 solver at 1 µs.
- **Solar resource:** NREL PVWatts hourly data.
- **Wind resource:** NASA POWER (used by the wind subsystem).
- **Models in this work:** `Solar_PV_System_r1` (baseline), `r4` to `r6` (48 V stage, curtailment, buck), `Merge_Battery_Solar_r7` to `r13`, `Merge_Battery_Solar_Wind_v1`.

---

## Repository note

Simulink model files and all 2degrees operational and site data are **withheld**. They are covered by a student-company confidentiality agreement and cannot be published. Documentation and diagrams are available on request, subject to that agreement.

---

## Key references

1. M. G. Villalva, J. R. Gazoli, and E. R. Filho, "Comprehensive approach to modeling and simulation of photovoltaic arrays," *IEEE Trans. Power Electron.*, vol. 24, no. 5, pp. 1198-1208, 2009.
2. T. Esram and P. L. Chapman, "Comparison of photovoltaic array maximum power point tracking techniques," *IEEE Trans. Energy Convers.*, vol. 22, no. 2, pp. 439-449, 2007.
3. R. W. Erickson and D. Maksimović, *Fundamentals of Power Electronics*, 3rd ed. Springer, 2020.

---

## Developer

**Hayley Shum (Hei Lam Shum)**
BEng (Hons) Electrical & Electronic Engineering, Auckland University of Technology
Email: hayleyshum0317@gmail.com
LinkedIn: [linkedin.com/in/hei-lam-shum](https://linkedin.com/in/hei-lam-shum)
GitHub: [github.com/shumheilam](https://github.com/shumheilam)

*This is a student project completed under a student-company agreement with 2degrees. It is not an official 2degrees publication and does not represent the company's views or plans.*
