# Quantum Memory Concepts

## Petz recovery: fidelity advantage over classical repetition scales with noise and entanglement. Scalable QEC candidate for AI learning on NISQ hardware.

### The concept

Classical error correction fights noise through repetition — majority vote wins. Under sustained noise, it collapses. Petz recovery uses the mathematical structure of the noise channel itself to reverse degradation. The noisier the system, the stronger the case for Petz.

$$ \mathcal{R}_{\sigma, \mathcal{N}}(\rho) = \sigma^{1/2} \mathcal{N}^\dagger \left( (\mathcal{N}(\sigma))^{-1/2} \rho (\mathcal{N}(\sigma))^{-1/2} \right) \sigma^{1/2} $$

### Experiment 1 — Phase Damping, Perfect Fidelity Recovery

**GHZ state · Phase damping channel · γ=0.2 · Global Petz recovers perfect fidelity**

| N | Classical F | Petz F | Gain |
|---|-------------|--------|------|
| 1 | 0.973 | 1.000 | 1.03x |
| 3 | 0.926 | 1.000 | 1.08x |
| 5 | 0.887 | 1.000 | 1.13x |
| 7 | 0.854 | 1.000 | 1.17x |

Gain rises with entanglement. NISQ-ready.

- [Results](https://github.com/betatester3016/QM-Concepts/blob/main/Concepts/Petz/petz_multi_qubit_scaling.csv) Timestamp: 2026-03-06 15:00 CST

### Experiment 2 — Amplitude Damping, Noise Sweep N=1 to 5

**GHZ state · Amplitude damping channel · 100 reps (t=0–20, ramped noise) · Raw unscaled results**

| p_base | N=1 | N=2 | N=3 | N=4 | N=5 |
|--------|-----|-----|-----|-----|-----|
| 0.03   | 1.17x | 1.38x | 1.54x | 1.65x | 1.73x |
| 0.05   | 1.25x | 1.41x | 1.48x | 1.52x | 1.55x |
| 0.10   | 1.37x | 1.41x | 1.42x | 1.42x | 1.42x |
| 0.20   | 1.41x | 1.41x | 1.41x | 1.41x | 1.41x |
| 0.30   | 1.41x | 1.41x | 1.41x | 1.41x | 1.41x |
| 0.50   | 1.41x | 1.41x | 1.41x | 1.41x | 1.41x |

**Finding 1:** At low noise (p=0.03), advantage scales monotonically with qubit count: 1.17x → 1.38x → 1.54x → 1.65x → 1.73x. More entanglement = more Petz advantage.

**Finding 2:** At high noise all qubit counts converge to ~1.41x (1/√2). The quantum mechanical floor is reached regardless of entanglement.

**Finding 3:** Higher qubit counts reach the 1.41x ceiling at lower noise levels — more entangled systems are more sensitive to noise, but Petz recovery holds throughout.

- [petz_noise_sweep_raw.csv](https://github.com/betatester3016/QM-Concepts/blob/main/Concepts/Petz/petz_noise_sweep_raw.csv) Raw simulation data
- [petz_1_to_5_qubit_comparison.xlsx](https://github.com/betatester3016/QM-Concepts/blob/main/Concepts/Petz/petz_1_to_5_qubit_comparison.xlsx) Full comparison table

### Caveat

Single and multi-qubit simulations, amplitude and phase damping only. Real NISQ hardware involves multiple error types. Results establish structural behavior, not production performance claims.

### Reproduction

- [sim_petz_vs_classical.py](https://github.com/betatester3016/QM-Concepts/blob/main/Concepts/Petz/sim_petz_vs_classical.py) Core loop
- [petz_multi_qubit_scaling.py](https://github.com/betatester3016/QM-Concepts/blob/main/Concepts/Petz/petz_multi_qubit_scaling.py) Multi qubit scaling

Fork, PRs welcome. Remember who saw it first.