# SAKTI

We have made a wearable Heath montoring Device that is Directly connects with the suite and shows the health Stats.

**An autonomous, suit-integrated astronaut health-monitoring prototype combining a mechanistic cardiovascular digital twin, wearable physiological-signal models, a local Rust runtime, and an ESP32-C circular-display wearable.**  
Team Star Busters (Harsh Prajapati, Jatin Pandey, Arpit), University of Lucknow — NASA Space Apps Challenge 2026 (*Create Health Monitoring Software for Astronauts on Space Missions*).

> **Research Paper:** [**Open `Sakti Research Paper.pdf`**](https://github.com/HarshPrajapati7/Shakti/blob/main/Sakti%20Research%20Paper.pdf) · [**Direct Download (PDF)**](https://github.com/HarshPrajapati7/Shakti/raw/main/Sakti%20Research%20Paper.pdf)  
> 24-page IEEE-format technical manuscript detailing the evaluated models, multi-organ digital-twin equations, ESP32-C suit interface, safety supervisor, and the **SAKTI Mission Replay** validation specification.

---

## Core Idea (In Brief)

Astronauts face altered gravity, radiation, isolation, and communication delays where fixed clinical thresholds fail because baseline physiology shifts per crew member and motion corrupts wearable readings.

- **Personalised, not generic:** SAKTI learns each crew member's individual baseline and reports which physiological systems are drifting, with calibrated uncertainty and clear next actions.
- **Direct suit integration:** The wearable connects directly to suit telemetry over an isolated wired UART/CAN bus (`0xAA 0x55` framed packets with CRC-16/CCITT-FALSE verification) to display live status on the wrist and desktop without relying on radio links in operational mode.
- **Physics + ML + strict safety boundaries:** A local Rust engine (`astra-core`) runs a personalised 11-parameter cardiovascular ODE twin (**GRAVITY-HEART**) for Earth/Mars/Moon orthostatic response alongside motion-robust wrist heart-rate tracking (**PPG-HR**), keeping measured telemetry, inferred states, literature priors, and scenario assumptions explicitly separated.

<details>
<summary><strong>Quick Navigation</strong></summary>

- [Research Paper & Abstract](#research-paper--abstract)
- [Try It Now](#try-it-now)
- [System Architecture & Benchmarks](#system-architecture--benchmarks)
- [The Mathematics](#the-mathematics)
- [Hardware Prototype](#hardware-prototype)
- [Mission Protocols (Health Gamification)](#mission-protocols-health-gamification)
- [Quick Start (Research Pipeline)](#quick-start-research-pipeline)
- [Repository Structure](#repository-structure)
- [Evaluation Protocol & Safety Boundaries](#evaluation-protocol--safety-boundaries)
- [Credits](#credits)

</details>

---

## Research Paper & Abstract

**Title:** *SAKTI: An Autonomous Suit-Integrated Astronaut Health-Monitoring and Mechanistic Digital-Twin Framework for Long-Duration Spaceflight*  
**File:** [`Sakti Research Paper.pdf`](Sakti%20Research%20Paper.pdf) (24 pages) — [**View on GitHub**](https://github.com/HarshPrajapati7/Shakti/blob/main/Sakti%20Research%20Paper.pdf) · [**Download PDF**](https://github.com/HarshPrajapati7/Shakti/raw/main/Sakti%20Research%20Paper.pdf)

### Crisp Summary of the Abstract

Long-duration spaceflight couples altered gravity, radiation, isolation, constrained life-support resources, and communication delays into a multi-timescale biomedical problem. **SAKTI** addresses this with an autonomous astronaut-health architecture pairing independently trained physiological specialists, a mechanistic cardiovascular digital twin, local Rust inference, a crew-facing desktop/web app, and an ESP32-C circular-display wearable prototype:

1. **Evaluated Core (Real Cohorts):**
   - **GRAVITY-HEART:** An 11-parameter cardiovascular ODE model with hydrostatic loading, venous pooling, transcapillary filtration, Frank–Starling preload coupling, and baroreflex feedback. On 59 PhysioNet PRCP posture manoeuvres (10 subjects), personal hierarchical calibration achieved **6.21 bpm** HR RMSE and **6.26 mmHg** MAP RMSE.
   - **PPG-HR v2:** A spectro-temporal CNN ensemble with causal HMM tracking and cross-subject split-conformal calibration. On 15-subject PPG-DaLiA LOSO evaluation, it achieved **4.46 ± 1.46 bpm** online MAE (**3.82 ± 1.39 bpm** offline smoothed) and **89.8%** empirical coverage at a nominal 90% level (mean width 17.15 bpm).
   - **STRESS:** A personal-baseline 1D-CNN evaluated on WESAD (15 subjects), achieving binary stress macro-F1 of **0.952 ± 0.078** (chest) and **0.919 ± 0.122** (wrist).
2. **Specified Multi-Organ & Mission Architecture:** Formalises state, observation, and constrained-optimisation models for cranial–ocular mechanics (SANS), renal fluid/electrolyte balance, biventricular remodelling, immune-inflammatory coupling, dosimeter-driven radiation/endothelial dynamics, EVA O2/CO2 mass balance, two-compartment PK/PD scenario analysis, constrained countermeasure selection, supervised pneumatic actuation, and eyes-free haptic cues.
3. **SAKTI Mission Replay (Proposed Validation Layer):** Defines an event-sourced multirate replay ledger, campaign-disjoint NASA analog validation ladder, digital-twin identifiability analysis, FMEA/fault-injection protocol, target-device benchmarking, NASA-TLX crew human-factors study, and a versioned reproducibility manifest.

<details>
<summary><strong>Read Full Paper Abstract (Verbatim from Page 1 of Sakti Research Paper.pdf)</strong></summary>

> Long-duration human spaceflight couples altered gravity, radiation, isolation, constrained life-support resources, and delayed clinical communication into a multi-timescale biomedical control problem. We present SAKTI, an autonomous astronaut-health architecture that combines independently trained physiological specialists, a mechanistic cardiovascular digital twin, local inference, a crew-facing application, and an ESP32-C-series circular-display wearable-form-factor prototype. The quantitatively evaluated core comprises GRAVITY-HEART, an eleven-parameter reduced-order cardiovascular ordinary-differential-equation model with hydrostatic loading, venous pooling, transcapillary filtration, Frank–Starling preload coupling, active-stand transients, and arterial/cardiopulmonary baroreflex feedback; PPG-HR, a spectro-temporal convolutional ensemble with causal hidden-Markov belief tracking and cross-subject split-conformal calibration; and STRESS, a personal-baseline classifier evaluated on chest and wrist channels. On 59 accepted PhysioNet PRCP posture manoeuvres from 10 participants, the personalised hierarchical cardiovascular configuration achieved mean held-out-manoeuvre root-mean-square errors of 6.21 bpm for heart rate and 6.26 mmHg for mean arterial pressure. On 15-subject PPG-DaLiA leave-one-subject-out evaluation, the selected PPG-HR v2 system achieved 4.46 ± 1.46 bpm causal online mean absolute error and 3.82 ± 1.39 bpm retrospective smoothed error; the cross-subject conformal interval achieved 89.8% empirical coverage at a nominal 90% level, with a mean width of 17.15 bpm. On WESAD, the personal-baseline one-dimensional CNN achieved binary stress-versus-non-stress macro-F1 of 0.952 ± 0.078 on chest channels and 0.919 ± 0.122 on wrist channels. Beyond these evaluated models, we specify a physics-grounded multi-organ and mission-resource architecture spanning ocular–cerebral mechanics relevant to spaceflight-associated neuro-ocular syndrome, renal fluid/electrolyte balance, biventricular remodelling, immune-inflammatory state estimation, dosimeter-driven radiation/endothelial coupling, EVA oxygen and carbon-dioxide mass balance, pharmacokinetic/pharmacodynamic scenario analysis, constrained countermeasure optimisation, supervised pneumatic actuation, and eyes-free haptic interaction. Each subsystem is expressed as a state model, observation model, or constrained optimisation problem. The design separates measured telemetry, model-derived state estimates, literature-derived priors, and scenario assumptions; it is a research decision-support architecture and is not a certified medical, suit, or life-support controller. We additionally define SAKTI Mission Replay, an event-sourced multirate mission-replay and reproducible-validation specification with analog-cohort testing, digital-twin identifiability analysis, fault injection, target-device benchmarking, human-factors evaluation, and a versioned research-release manifest; these are proposed methods rather than new completed experiments.

</details>

---

## Try It Now

- **Research paper (PDF):** [Open in GitHub viewer](https://github.com/HarshPrajapati7/Shakti/blob/main/Sakti%20Research%20Paper.pdf) · [Direct download](https://github.com/HarshPrajapati7/Shakti/raw/main/Sakti%20Research%20Paper.pdf)
- **Windows desktop application (one click):** Download [`sakti.exe`](https://github.com/HarshPrajapati7/Shakti/releases/download/v1.0.0/sakti.exe) and run it (no installation or network required).
- **Video demonstration:** https://youtu.be/w6IXvcISsVY
- **Web build (any OS, Node 20+):**
  ```powershell
  cd apps\web; npm ci; npm run dev     # http://localhost:5173
  ```
- **Build the desktop app from source (Node 20+, Rust, Visual Studio C++ Build Tools):**
  ```powershell
  .\build-app.ps1                        # builds the UI and the native Tauri app -> sakti.exe
  ```

The application opens with a loading screen, offers a 14-day sample crew record, and runs every live model natively through the `astra-core` Rust engine (Tauri on desktop, WebAssembly in browser).

---

## System Architecture & Benchmarks

![SAKTI system architecture](docs/architecture.png)

The figure shows the target perception–cognition–action architecture: a perception layer that encodes physiological, radiation, and context signals; a cognition layer that reasons over clinical and operational rules; and an action layer that returns risk assessments, recommendations, and explanations. The **current build implements the parts that can be evaluated today**: three independently trained specialist models exposed through one local runtime, combined with reference-range and robust-baseline rules. The multimodal encoder and symbolic reasoning engine in the diagram describe the intended direction rather than a trained end-to-end model; treating unrelated public datasets as a single synchronized astronaut cohort would be an invalid training design, so the models are kept separate and connected through the application.

| Module | What it does | Dataset (real) | Evaluated result (unseen subjects / manoeuvres) |
|---|---|---|---|
| **GRAVITY-HEART** | Personalised 11-parameter hydrostatic & baroreflex circulation ODE; Earth/Mars/Moon gravity scenarios | PhysioNet PRCP (10 subjects, 59 manoeuvres) | Personalised E3: **6.21 bpm** HR / **6.26 mmHg** MAP RMSE vs population E1 **8.05 / 7.61** (*p* = 0.002 / 0.010) |
| **PPG-HR (v2)** | Motion-aware wrist heart rate (224 bins) with causal HMM tracking & conformal intervals | PPG-DaLiA (15 subjects, LOSO) | **4.46 ± 1.46 bpm** online MAE, **3.82 ± 1.39 bpm** offline (classical tracker **13.95 bpm**); **89.8%** conformal coverage |
| **STRESS** | Laboratory stress vs. personal rest baseline (first 5 min rest, excluded from scoring) | WESAD (15 subjects, LOSO) | 1D-CNN macro-F1 **0.952 ± 0.078** chest (AUROC **0.992**), **0.919 ± 0.122** wrist (AUROC **0.980**) |

Every number above is backed by `results/*/metrics.json` and documented in `Sakti Research Paper.pdf`. Full tables are in `reports/tables` and figures in `reports/figures`. The STRESS branch is evaluated offline and is not yet dispatched by the live `astra-core` runtime.

---

## The Mathematics

### GRAVITY-HEART

The cardiovascular response to a change in gravitational loading is a reduced-order dynamical system. The head-to-foot gravity input and its hydrostatic pressure scale are:

```
u(t)      = (g_local / g_E) · sin φ(t)
ΔP_h(t)   = ρ · g_E · h · u(t)
```

with `g_E = 9.80665 m/s²`, blood density `ρ = 1060 kg/m³`, and effective vessel height `h` (pressures converted via `133.322 Pa/mmHg`). A fast venous-pooling state `V_f` and a slower transcapillary-filtration state `V_s` follow first-order dynamics driven by `u`, setting the central stressed volume `V_cs`. Relative stroke volume uses a saturating Frank–Starling relation, and mean arterial pressure couples heart rate, stroke volume, and total peripheral resistance:

```
MAP(t) = MAP0 · (HR/HR0) · (SV/SV0) · (1 + δTPR) · (1 − v_d)
```

Baroreflex and cardiopulmonary feedback drive saturating `tanh` effector targets for heart rate and resistance with time constants `τ_HR` and `τ_TPR`. Eleven positive parameters are fitted in log space under a log-normal prior via bounded nonlinear least squares with pseudo-Huber loss on standardised HR and MAP residuals (MAP estimate). Ablations compare zero-response (`Z`), population ridge FIR (`E0`), population physics (`E1`), personalised weak prior (`E2`), and personalised empirical-Bayes hierarchical prior (`E3`) under leave-one-manoeuvre-out evaluation. Parameter uncertainty uses a Laplace approximation from `(JᵀJ)⁺`.

### PPG-HR

Each estimate uses an 8-second wrist BVP window at 64 Hz and a synchronous three-axis accelerometer window (32 Hz), advanced by a 2-second hop with 7 windows of context. A spectro-temporal convolutional ensemble (234,945 parameters) outputs a distribution over 224 heart-rate bins (30–239 bpm). A hidden Markov model with Gaussian log-rate transitions tracks heart rate causally via forward belief updates:

```
α_t(k) ∝ p_t(k) · Σ_j α_{t−1}(j) · T(k | j)
```

where `p_t(k)` is the CNN probability for bin `k` and `T(k | j)` is the transition probability. Offline forward–backward smoothing is reported as a non-causal comparator, and cross-subject split-conformal calibration calibrates the 90% prediction-interval width. Recorded single-thread host CPU latency is **9.39 ms** per window (9.25 ms CNN + 0.14 ms HMM, or 0.47% of the 2000 ms hop).

### STRESS and Personal Baselines

For a measured variable `x_j`, the personal baseline is the median `m_j` with a robust scale from the median absolute deviation:

```
s_j = max(1.4826 · MAD(x_j), 0.06·|m_j|, 1e-6)
z_j = (x_j − m_j) / s_j
```

A personal deviation can escalate a status level but never lowers a range-based warning. The WESAD stress branch classifies 60-second windows (5-second hop, 4 Hz) against the first five minutes of each subject's rest baseline, which are excluded from scoring.

---

## Hardware Prototype

SAKTI drives a circular 1.28-inch GC9A01 SPI TFT display (240×240) from an ESP32-C-series development board with four active-LOW tactile buttons. The firmware and wiring documentation are in [`firmware/`](firmware/README.md).

![SAKTI prototype electronics wiring](docs/hardware-wiring.jpg)

The core concept attaches the wearable **directly to the suit** over an isolated, read-only wired telemetry gateway rather than relying on radio links. The firmware separates rendering from the data source behind a `WatchData`/`WatchSource` abstraction:

- **Direct suit bus** (`suit_source.cpp`): Operational integration contract — reads packed physiological frames over wired UART/CAN (`0xAA 0x55` header, payload length, CRC-16/CCITT-FALSE verification).
- **WiFi + HTTP/JSON** (`wifi_source.cpp`): Bench demonstration transport only, enabling live display output without a physical flight suit umbilical.

The watch UI displays status, heart rate, SpO2, blood pressure, a heart-rate trend, body-system highlights, check-in state, and the next Mission-Protocol task. The current breadboard/ESP32 assembly demonstrates the wearable interface and electronics layout and is not electrically connected to or certified for a flight spacesuit.

---

## Mission Protocols (Health Gamification)

The **Mission** page turns recurring astronaut health activities into short, mission-themed objectives across suit-up/EVA readiness, deep-space transit and arrival, surface traverse and recovery, and daily long-duration routines. It rewards *reliable health-maintenance behaviour and measurement quality rather than favourable readings*: an honestly recorded abnormal measurement still earns completion points and opens the appropriate health pathway. Active health alerts suspend gamification and take priority. Daily adherence is:

```
C_d = 100 · (completed tasks on day d) / (scheduled tasks on day d)
```

with a seven-day rolling mean (days without scheduled tasks are treated as gaps, not zeros). Progress is stored locally and works offline. Implemented in `apps/web/src/lib/mission.ts` and `apps/web/src/pages/Mission.tsx`; full specification in [`SAKTI_MISSION_PROTOCOLS_SPEC-1.md`](SAKTI_MISSION_PROTOCOLS_SPEC-1.md).

---

## Quick Start (Research Pipeline)

```powershell
py -3.9 -m venv --system-site-packages .venv          # CUDA torch 2.2.2, see requirements.txt
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe scripts\run_pipeline.py --smoke   # 3-minute check that everything runs
.\.venv\Scripts\python.exe scripts\run_pipeline.py           # full training (~3-4 h on an RTX 4050)
cd apps\web; npm install; npm run dev                        # dashboard at http://localhost:5173
```

Datasets are located automatically in this folder or its parent: `prcp-1.0.0.zip`, `cardioresp-response-orthostat-1.0.zip`, `ppg+dalia.zip`, `WESAD.zip`.

---

## Repository Structure

```
src/astra/gravity/     GRAVITY-HEART model, data pipeline, fitting
scripts/               run_pipeline, train_*, edge_tests, make_figures, export_web_data, build_notebook
notebooks/             ASTRA_HEALTH_training.ipynb (runnable, judge-facing)
models/  results/      trained artefacts (.json/.pt/.onnx/.txt) and metrics
reports/               paper-ready figures (PNG + PDF) and tables (CSV + LaTeX)
apps/web/              React + Vite + Tailwind + react-three-fiber dashboard (includes Mission page)
engine/                Rust inference core (astra-core) and Tauri desktop app (sakti-app)
firmware/              ESP32-C + GC9A01 round-watch firmware and documentation
docs/                  architecture and wiring diagrams
Sakti Research Paper.pdf   24-page technical manuscript
```

---

## Evaluation Protocol & Safety Boundaries

- **Validation splits:** Leave-one-subject-out (LOSO) for PPG-DaLiA and WESAD; leave-one-manoeuvre-out (LOMO) with an empirical-Bayes prior from *other* subjects for GRAVITY-HEART personalisation.
- **Verification suite:** 13/13 edge-case tests pass (`results/edge_tests.json`), including zero-gravity invariance, monotonic gravity ordering, flat/corrupted PPG uncertainty growth, missing-channel handling, calibration-window exclusion, and Python/Rust reference-vector agreement (`max abs diff = 0.0128 < 0.013`).
- **Clinical & operational boundary:** All reduced-gravity outputs (Earth 1.00 g, Mars 0.38 g, Moon 0.17 g) are simulations extrapolated from terrestrial posture data and labelled as conditional outputs. Extended subsystems (ocular–cerebral, renal, cardiac, immune, radiation, EVA, PK/PD, pneumatic/haptic) are mathematical specifications, not validated clinical outputs. **SAKTI is a research decision-support prototype, not a certified medical device or suit life-support controller.**

---

## Credits

NASA Human Research Program hazard and risk framework · PhysioNet PRCP (Heldt et al.) · PPG-DaLiA (Reiss et al., CC BY 4.0) · WESAD (Schmidt et al., non-commercial research use) · Body model: three.js examples (Mixamo Xbot).
