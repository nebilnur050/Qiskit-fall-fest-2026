# Ground-State Potential Energy Surface & Error-Mitigated VQE for $\mathrm{HeH}^+$

**Quantum Grad Qiskit Fall Fest 2026 Hackathon — Building Blocks (Beginner) Track, BasQ VQE Challenge ($\mathrm{HeH}^+$ PES) + Resource, Ansatz & Error-Mitigation Extensions**

## Overview
VQE study of the helium hydride molecular ion (**$\mathrm{HeH}^+$**, `charge = +1`, `spin = 0`, `STO-3G` minimal basis) using *ab initio* electronic-structure integrals from `PySCFDriver` and Qiskit.

### What the notebook does
- **Ab initio PES (Section 2):** 27-point sweep over $R \in [0.45, 3.00]\text{ \AA}$ with a local 5-point parabolic fit (`dE/dR = 0`) giving $R_{\mathrm{eq}} = 0.9218\text{ \AA}$ ($E_{\min} = -2.862667\text{ Ha}$, $D_e = 0.054883\text{ Ha} \approx 34.44\text{ kcal/mol}$) relative to the isolated $\mathrm{He} + \mathrm{H}^+$ limit ($-2.807784\text{ Ha}$), cross-checked with a `CubicSpline` interpolation ($|\Delta R_{\mathrm{eq}}| = 0.0083\text{ \AA}$).
- **Heterolytic dissociation & correlation energy (Section 2b):** $E_{\mathrm{corr}}(R) = E_{\mathrm{HF}}(R) - E_{\mathrm{Exact}}(R)$ plotted and interpreted physically ($8.32\text{ mHa}$ / $5.22\text{ kcal/mol}$ at $R_{\mathrm{eq}}$, peaking at $9.87\text{ mHa}$ near $0.70\text{ \AA}$ and decaying to $0.000\text{ mHa}$ at $3.00\text{ \AA}$ as $\mathrm{HeH}^+ \to \mathrm{He}(1s^2) + \mathrm{H}^+$).
- **Symmetry-filtered exact reference:** `problem.get_default_filter_criterion()` restricts exact diagonalization to the 2-electron singlet sector so it does not drop into the 3-electron neutral $\mathrm{HeH}$ sector.
- **Resource reduction & ansatz test (Sections 3 & 3b):** Compares 4-qubit Jordan-Wigner UCCSD (`56` logical / `22` compiled two-qubit gates), 2-qubit Parity UCCSD (`4` logical / `2` compiled two-qubit gates), and 2-qubit Parity `RealAmplitudes(reps=1)` (`1` logical / `1` compiled two-qubit gate) across four representative bond lengths. Directly measures the electron-number expectation value $\langle \hat{N} \rangle$ on 4-qubit JW states to verify particle-number conservation.
- **Noisy simulation on a closed physical gate basis (Section 4):** Compiles every circuit, folded inverse, and measurement suffix strictly into `BASIS_GATES = ["rz", "sx", "sxdg", "x", "cx"]` (verified by runtime assertions so no gates bypass the noise model). Performs per-seed empirical SPAM/readout calibration ($|0\dots0\rangle$ and $|1\dots1\rangle$) instead of using oracle error rates, and compares **Linear ZNE** vs. **Quadratic (Richardson) ZNE** ($1\times, 3\times, 5\times$ barrier-protected folding) over **20 independent seeds** (`16,384` shots per grouped measurement setting).
- **Real-QPU execution on IQM Resonance (Section 5):** An archived real-hardware job of the 2-qubit Parity UCCSD circuit is reloaded from `qpu_counts_uccsd.json` and its energy is recomputed from the raw counts. A live job of the compact 1-CNOT Parity `RealAmplitudes(reps=1)` circuit is submitted when `IQM_TOKEN` is set; otherwise that step is skipped without error.

### Key Verified Findings (`HeH_plus_VQE_PES.ipynb`)
- **Two-qubit gate compression ($56 \to 4 \to 1$ logical; $22 \to 2 \to 1$ compiled):** Under the closed physical basis `["rz", "sx", "sxdg", "x", "cx"]` with `optimization_level=1`, compiled two-qubit (`cx`) gate counts at $1\times$ drop from **22** (`JW 4q UCCSD`, 56 logical) to **2** (`Parity 2q UCCSD`, 4 logical) to **1** (`Parity 2q RealAmplitudes(reps=1)`, 1 logical).
- **Direct particle-number check ($\langle \hat{N} \rangle$):** On 4-qubit JW, `RealAmplitudes(reps=1)` drops below the 2-electron exact energy at 3 of 4 distances with measured $\langle \hat{N} \rangle = 3.00$ (neutral 3-electron $\mathrm{HeH}$), whereas UCCSD preserves $\langle \hat{N} \rangle = 2.00$. On 2-qubit Parity, the reduced encoding fixes the 2-electron sector and `RealAmplitudes(reps=1)` matches exact diagonalization within $1.27 \times 10^{-8}\text{ Ha}$ using a single `cx` gate.
- **Empirical readout calibration:** Per-seed calibration recovers `0.0302` to `0.0305` against the true simulator flip rate $p_{\mathrm{ro}} = 0.0300$.
- **Error mitigation & bias-variance trade-off (20 seeds, 16,384 shots/setting):**
  - The compact 1-CNOT pipeline (`Parity 2q HEA + calibrated readout + Linear ZNE`) achieves a mean absolute error of $2.11 \times 10^{-3}\text{ Ha}$ (median $1.64 \times 10^{-3}\text{ Ha}$), bringing **9/20 seeds** below the $1.6\text{ mHa}$ chemical-accuracy threshold.
  - **Quadratic (Richardson) ZNE** reduces curvature-driven systematic bias relative to Linear ZNE (e.g., on `Parity 2q UCCSD` bias drops from $+3.28\text{ mHa}$ to $-0.70\text{ mHa}$, raising `< 1.6 mHa` from `3/20` to `5/20`) at the cost of higher statistical shot-noise variance (equal-noise amplification lower bound $\times 2.28$ vs. $\times 1.21$).

### Real quantum hardware (IQM Resonance)
| Circuit | Two-qubit gates / circuit | Shots / setting | Raw energy (Ha) | Raw $\|\Delta E\|$ (Ha) | Noisy simulation, raw $\|\Delta E\|$ (Ha) |
|---|---|---|---|---|---|
| Parity 2q UCCSD (job `01a223e0-3361-73ac-9529-1249ba509957`, physical qubits [1, 0]) | 4 | 4,000 | -2.816986 | 0.0457 | 0.0810 |

The hardware run is a single job with raw counts (no readout calibration, no ZNE), so it carries no error bar. Its raw error ($0.0457\text{ Ha}$) is nearly half that of the same circuit in our synthetic noise model ($0.0810\text{ Ha}$), indicating that the real device behaved better than the assumed depolarizing rates. The raw counts are stored in `qpu_counts_uccsd.json`, and the notebook recomputes this energy from them.

**Noisy-simulation results at $R_{\mathrm{eq}} = 0.9218\text{ \AA}$ (20 seeds, 16,384 shots per measurement setting; exact energy $-2.862667\text{ Ha}$).** Generated by the last code cell and also stored in `results_summary.json`:

| Pipeline | Mean E (Ha) | Bias (Ha) | Std E (Ha) | Mean $\|\Delta E\|$ (Ha) | Median $\|\Delta E\|$ (Ha) | < 1.6 mHa |
|---|---|---|---|---|---|---|
| JW (4q, UCCSD) Raw | -2.510162 | +3.53e-01 | 4.75e-03 | 3.53e-01 | 3.53e-01 | 0/20 |
| JW (4q, UCCSD) Readout (1x) | -2.569585 | +2.93e-01 | 5.79e-03 | 2.93e-01 | 2.93e-01 | 0/20 |
| JW (4q, UCCSD) + Lin-ZNE | -2.690484 | +1.72e-01 | 6.57e-03 | 1.72e-01 | 1.71e-01 | 0/20 |
| JW (4q, UCCSD) + Quad-ZNE | -2.825491 | +3.72e-02 | 1.68e-02 | 3.72e-02 | 3.94e-02 | 0/20 |
| Parity (2q, UCCSD) Raw | -2.781639 | +8.10e-02 | 1.55e-03 | 8.10e-02 | 8.08e-02 | 0/20 |
| Parity (2q, UCCSD) Readout (1x) | -2.830038 | +3.26e-02 | 1.78e-03 | 3.26e-02 | 3.22e-02 | 0/20 |
| Parity (2q, UCCSD) + Lin-ZNE | -2.859389 | +3.28e-03 | 3.45e-03 | 3.93e-03 | 3.27e-03 | 3/20 |
| Parity (2q, UCCSD) + Quad-ZNE | -2.863365 | -6.98e-04 | 3.91e-03 | 3.38e-03 | 3.28e-03 | 5/20 |
| Parity (2q, HEA) Raw | -2.794875 | +6.78e-02 | 2.09e-03 | 6.78e-02 | 6.75e-02 | 0/20 |
| Parity (2q, HEA) Readout (1x) | -2.844030 | +1.86e-02 | 2.30e-03 | 1.86e-02 | 1.85e-02 | 0/20 |
| Parity (2q, HEA) + Lin-ZNE | -2.861816 | +8.51e-04 | 2.57e-03 | 2.11e-03 | 1.64e-03 | 9/20 |
| Parity (2q, HEA) + Quad-ZNE | -2.862339 | +3.28e-04 | 5.72e-03 | 4.63e-03 | 4.36e-03 | 5/20 |

## Repository Contents
- `HeH_plus_VQE_PES.ipynb` — reproducible notebook with code, saved outputs, plots, and dynamic physical summary.
- `requirements.txt` — core Python/Qiskit dependencies (exact versions of the saved run).
- `requirements-iqm.txt` — optional IQM Resonance QPU client dependency.
- `results_summary.json` — generated automatically by the notebook (includes exact package versions and all metrics).
- `qpu_counts_uccsd.json` — raw counts of the archived real-hardware job (Parity 2q UCCSD).
- `qpu_counts.json` — generated only when a live QPU job is run with a valid `IQM_TOKEN`.

## Setup & Reproduction (Linux / macOS / WSL)
> **Tested environment of the saved run:** Python 3.12.16, `qiskit 2.6.2`, `qiskit-aer 0.18.4`, `qiskit-nature 0.8.0`, `qiskit-algorithms 0.4.0`, `pyscf 2.15.1`, `numpy 2.5.5`, `scipy 1.18.1`, `matplotlib 3.11.2` (the 20-seed noisy run takes ~1.4 min). These versions are also recorded in `results_summary.json`.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab HeH_plus_VQE_PES.ipynb
```

The noisy experiment runs 20 independent seeds by default; set `N_SEEDS` for a quick smoke test:
```bash
export N_SEEDS=3
jupyter lab HeH_plus_VQE_PES.ipynb
```

### Optional: Real IQM Resonance QPU Run
```bash
pip install -r requirements-iqm.txt                      # installs "iqm-client[qiskit]>=20.0"
export IQM_TOKEN="<your IQM Resonance API token>"        # never commit the token
export IQM_QUANTUM_COMPUTER="garnet"                     # optional; pick an accessible IQM QPU
export IQM_SHOTS=4000                                    # optional
jupyter lab HeH_plus_VQE_PES.ipynb
```
Without `IQM_TOKEN`, the live-QPU cell prints a notice and the rest of the notebook (including the archived hardware result) runs normally. A QPU execution is a single unmitigated job (raw counts, no error bar) intended as a hardware demonstration.

## Honest Scope & Limitations
- Noisy statistics in Section 4 come from `AerSimulator` with a synthetic depolarizing + symmetric-readout noise model ($p_{1q} = 0.002$ on physical 1q gates, virtual zero-error `rz`, $p_{2q} = 0.012$, $p_{\mathrm{ro}} = 0.03$).
- Circuit parameters are optimised noiselessly and evaluated under noise (no outer noisy-VQE optimisation loop).
- Readout mitigation uses empirical per-qubit $|0\dots0\rangle / |1\dots1\rangle$ SPAM calibration assuming uncorrelated single-qubit flips.
- `STO-3G` is a minimal basis set, so $R_{\mathrm{eq}} \approx 0.92\text{ \AA}$ is longer than the experimental $\approx 0.774\text{ \AA}$; chemical accuracy refers to matching exact diagonalization within `STO-3G`.

## Future Work (What We Would Do Next)
- **Hardware Error Mitigation:** Apply empirical SPAM readout calibration and barrier-protected ZNE directly on IQM Resonance hardware jobs rather than simulator-only runs.
- **Closed-Loop Noisy Optimization:** Extend beyond noiseless parameter optimization to outer-loop noisy VQE optimization (e.g., SPSA) on reduced Parity circuits.
- **Basis-Set & Molecular Scaling:** Generalize the Parity-reduced error-mitigation pipeline from minimal `STO-3G` to larger basis sets (`6-31G`) and heavier hydrides such as $\mathrm{LiH}$.

## AI Assistance Disclosure
AI assistants were used during development to help structure Qiskit boilerplate, troubleshoot `iqm-client` hardware connectivity, verify closed physical basis compilation, and refine documentation. All simulations, IQM Resonance hardware jobs, and physical analyses were executed and validated by the team.

## Attribution & License
Adapted from B. Tirado, *Ground-State Energy of a Molecule with VQE*, tutorial notebook, BasQ Qiskit Fall Fest 2026 ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) / [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)). Built with Qiskit, Qiskit Nature, Qiskit Aer, and PySCF.

## Team
- [ahm3tkdr](https://github.com/ahm3tkdr)
- [nebilnur050](https://github.com/nebilnur050)
- [FatihDuran01](https://github.com/FatihDuran01)
- [Ekremwq](https://github.com/Ekremwq)
