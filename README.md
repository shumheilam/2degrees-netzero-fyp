# Toward Net-Zero: Sustainable Power Innovations for 2degrees

**Final Year Project — Auckland University of Technology (AUT)**  
**BEng (Hons) Electrical & Electronic Engineering, 2026**  
**Industry Partner: 2degrees Mobile**  
**Supervisor: Associate Professor Ramon Zamora**

---

## Project Overview

2degrees operates over 2,500 cell sites and data centre facilities across New Zealand, each requiring continuous, reliable electrical power. This project develops a renewable energy integration framework to reduce 2degrees' dependence on grid and diesel power sources, directly supporting their Science Based Targets-validated commitment to **90% absolute emissions reduction by 2040** and **100% renewable energy in operations by FY30**.

The project is structured as a five-person multi-disciplinary team, with each member owning a dedicated subsystem that integrates into a unified smart cell site model.

---

## System Architecture

```
┌─────────────────┐    ┌─────────────────┐
│   Solar PV      │    │   Wind Energy   │
│  (Hei Lam Shum) │    │  (Aziz Osman)   │
└────────┬────────┘    └────────┬────────┘
         │                      │
         └──────────┬───────────┘
                    │ P(t) — Hybrid Renewable Generation Profile
                    ▼
         ┌──────────────────────┐
         │   BESS Integration   │
         │  (Sesh Nadan,        │
         │   Rohan Chand)       │
         └──────────┬───────────┘
                    │
                    ▼
         ┌──────────────────────┐
         │  Deep Sleep Control  │
         │  Algorithm (AI)      │
         │  (Jacob Jin)         │
         └──────────┬───────────┘
                    │
                    ▼
         ┌──────────────────────┐
         │  2degrees Cell Site  │
         │  Network (2,500+     │
         │  sites, 99.999%      │
         │  uptime)             │
         └──────────────────────┘
```

---

## My Role: Solar PV Sub-lead & System Integration Lead

### Solar PV Subsystem (Solar_PV_System_r1)

Designed, built, and validated a complete solar PV generation chain in MATLAB/Simulink:

**PV Array**
- Configuration: 47 series × 10 parallel modules
- Reference rating: 100 kW at 1,000 W/m² irradiance
- Module parameters: V_mp = 29.1 V, I_mp = 7.4 A, P_mp = 215.34 W per module

**DC-DC Boost Converter**
- Input voltage: 250–350 V
- Output voltage: 500 V (−48 V DC bus interface for telecom architecture)
- Switching frequency: 5 kHz
- Voltage ripple: ≤1% | Current ripple: ≤5%

**MPPT Controller**
- Algorithm: Perturb-and-Observe (P&O) with PI regulation
- Validated under stepped irradiance: 1,000 → 500 W/m² at t = 0.4 s
- Controller successfully relocates maximum-power operating point under disturbance

### System Integration Lead

Beyond the solar subsystem, I served as the cross-team integration coordinator:

- Led integration of the Solar PV model with Aziz Osman's Wind model to form the hybrid renewable generation profile P(t)
- Coordinated BESS interface between the hybrid renewable output and the battery sub-team (Sesh Nadan, Rohan Chand)
- Delivered the finalised P(t) data interface to Jacob Jin's Deep Sleep control algorithm as one of three real-time input streams
- Authored the unified Team Progress Report integrating all five individual sub-team reports
- Authored the 10-slide team briefing deck delivered to 2degrees and AUT (25 May 2026)
- Co-authored the 47-item 2degrees Data Requirements Table and produced the Phase 1 Must-Have subset (23 items) for formal submission to 2degrees

---

## Industry Engagement

| Date | Activity |
|------|----------|
| 18 Mar 2026 | Fortnightly meeting with 2degrees |
| 30 Mar 2026 | Fortnightly meeting with 2degrees |
| 15 Apr 2026 | Site visit — 2degrees Sylvia Park Data Centre (360 kW cooling load, 800 kW diesel 2N+1 backup) |
| 20 Apr 2026 | Fortnightly meeting with 2degrees |
| 11 May 2026 | Fortnightly meeting with 2degrees |
| 18 May 2026 | Submitted Phase 1 Must-Have data requirements to 2degrees (23 items across 9 sections) |
| 25 May 2026 | Semester 1 joint progress briefing to 2degrees and AUT |

---

## Six Operating Scenarios

The system is designed and validated across six representative scenarios:

| Scenario | Solar | Wind | Battery SOC | Grid |
|----------|-------|------|-------------|------|
| 1. Full sun + strong wind | High | High | Charging | Minimal draw |
| 2. Partly cloudy | Medium | Medium | Stable | Supplementary |
| 3. Overcast | Low | Medium | Discharging | Supplementary |
| 4. No wind | High | None | Charging | Minimal draw |
| 5. Low SOC | High | Medium | Critical | Increased draw |
| 6. Night / calm | None | None | Discharging | Primary |

---

## Technical Stack

- **Simulation:** MATLAB R2024a / Simulink
- **Data Sources:** NIWA SolarView (Auckland irradiance), NREL PVWatts (annual yield estimation)
- **Standards:** ITU-T L.1310 (telecom energy efficiency metrics)
- **Client:** 2degrees Mobile — Science Based Targets Initiative validated

---

## Semester 2 Roadmap

- [ ] Recalibrate Solar_PV_System_r1 with 2degrees site-specific data (pending security clearance)
- [ ] Solar-wind hybrid integration with Aziz Osman's wind model
- [ ] BESS integration with battery sub-team
- [ ] Full smart cell site model integration with Deep Sleep algorithm
- [ ] Techno-economic analysis: CAPEX, OPEX savings, payback period, emissions reduction
- [ ] Final report, poster, and presentation (October 2026)

---

## Key References

1. M. G. Villalva, J. R. Gazoli, and E. R. Filho, "Comprehensive approach to modeling and simulation of photovoltaic arrays," *IEEE Trans. Power Electron.*, vol. 24, no. 5, pp. 1198–1208, 2009.
2. T. Esram and P. L. Chapman, "Comparison of photovoltaic array maximum power point tracking techniques," *IEEE Trans. Energy Convers.*, vol. 22, no. 2, pp. 439–449, 2007.
3. R. W. Erickson and D. Maksimović, *Fundamentals of Power Electronics*, 3rd ed. Springer, 2020.
4. 2degrees, *FY25 Community Impact Report*. Auckland, NZ: 2degrees, 2025.

---

## Developer

**Hayley Shum (Hei Lam Shum)**  
BEng (Hons) Electrical & Electronic Engineering, Auckland University of Technology  
📧 hayleyshum0317@gmail.com  
🔗 [linkedin.com/in/hei-lam-shum](https://linkedin.com/in/hei-lam-shum)  
🌐 [github.com/shumheilam](https://github.com/shumheilam)

*Note: Simulink model files and 2degrees operational data are withheld pending completion of the security review and academic submission. Architecture diagrams and technical documentation are available on request.*
