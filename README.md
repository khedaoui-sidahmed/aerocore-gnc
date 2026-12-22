# AeroCore GNC — Adaptive 6-DOF UAV Flight Control Showcase

Interactive **black-box showcase** and **198-flight verification benchmark** for the **AeroCore GNC v2** modular flight control platform.

> **IP Notice:** Proprietary control source code, internal gain schedules, and mathematical block implementations are intentionally withheld. This repository contains the static showcase web platform, benchmark summary plots, and verified flight telemetry datasets.

## Live Showcase (GitHub Pages)

Enable GitHub Pages in this repository (**Settings → Pages → Deploy from branch `main` / `(root)`**) to serve `index.html` live as an interactive portfolio site.

## Key Benchmark Highlights (198 Nonlinear 6-DOF Flights)

Benchmark compares **AeroCore v2** against an **Ablation** configuration (safety guard and online ID disabled) and a fair, PX4-grade **Cascaded PID** baseline under simultaneous wind gusts, CG offset, sensor lag, actuator degradation, and mid-flight payload release (`33%` mass drop at `t = 6.0 s`).

| Metric | AeroCore v2 | Ablation (No Guard / ID) | Cascaded PID (PX4 Baseline) |
| --- | :---: | :---: | :---: |
| **Monte Carlo Survival (`N = 60`)** | **60/60 (100.0%)** | 57/60 (95.0%) | 60/60 (100.0%) |
| **32° Safety-Cone Compliance** | **55/60 (91.7%)** | 30/60 (50.0%) | 0/60 (0.0%) |
| **Median Final Position Error** | **0.111 m** | 0.126 m | 0.349 m |
| **Post-Drop Online Re-ID** | **100%** | 0% | 0% |
| **`-30%` Motor Fault Peak Tilt** | **28.36°** | 25.83° | 70.62° |
| **`80 ms` Motor Lag + `15 ms` Delay** | **31.06° (Survived)** | 62.32° (Crashed) | 62.68° (Survived) |

![AeroCore GNC v2 vs Cascaded PID Benchmark](assets/aerocore_linkedin_benchmark.png)

## What Is Included

- `index.html` — Bilingual (`EN / AR`, `LTR / RTL`) interactive industrial showcase with 4 views:
  1. **Overview**: Multi-controller product lineup (`AC-D1`, `AC-A1`, `AC-I1`, `AC-H1`) and GNC-as-a-Service offerings.
  2. **Flight Lab**: Live animated attitude & `32°` safety-cone replay across 6 torture scenarios with switchable telemetry plots.
  3. **Validation**: 180-flight coupled Monte Carlo scatter, Wilson 95% CIs, torture matrix, and expandable 60-run raw dataset.
  4. **Platform & Engineer**: Black-box capability layers, physical airframe sizing estimator, and founder profile.
- `assets/aerocore_linkedin_benchmark.png` — High-resolution comparison chart (`-30%` motor fault & 180-flight MC envelope).
- `.nojekyll` — Ensures clean static hosting on GitHub Pages.

## Next Milestones

- **PX4 SITL (`SIH`)**: Offboard coordinate wrapper (`ENU ↔ NED`) verification and `.ulg` flight-log analysis.
- **Native C++ Module**: Transitioning the verified control stack into a deterministic PX4 C++ controller module.
- **Control Allocation Generalization**: Extending the single-core architecture to `6` and `8` rotors (`AC-H1` heavy-lift fault tolerance).

## Contact

**Khedaoui Sidahmed**  
M.Sc. Candidate in Automation & Industrial Informatics (expected June 2027)  
- LinkedIn: [linkedin.com/in/sidahmed-khadaoui-7a1a9b343](https://www.linkedin.com/in/sidahmed-khadaoui-7a1a9b343)  
- Email: `khadaoui03@gmail.com`
