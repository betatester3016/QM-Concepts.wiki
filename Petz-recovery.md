markdown# Quantum Memory Concepts

## Petz recovery: fidelity advantage over classical repetition scales with noise. Scalable QEC candidate for AI learning on NISQ hardware.

### The concept

Classical error correction fights noise through repetition — majority vote wins. Under sustained noise, it collapses. Petz recovery uses the mathematical structure of the noise channel itself to reverse degradation. The noisier the system, the stronger the case for Petz.

$$ \mathcal{R}_{\sigma, \mathcal{N}}(\rho) = \sigma^{1/2} \mathcal{N}^\dagger \left( (\mathcal{N}(\sigma))^{-1/2} \rho (\mathcal{N}(\sigma))^{-1/2} \right) \sigma^{1/2} $$

### Simulation

**Single qubit · Amplitude damping channel · 100 reps (t=0–20, ramped noise) · Raw unscaled results**

| p_base | Q Final | C Final | Ratio | Mean Advantage |
|--------|---------|---------|-------|----------------|
| 0.03   | 1.000   | 0.903   | 1.11x | +3%            |
| 0.05   | 1.000   | 0.834   | 1.20x | +6%            |
| 0.10   | 1.000   | 0.744   | 1.35x | +12%           |
| 0.20   | 1.000   | 0.709   | 1.41x | +20%           |
| 0.30   | 1.000   | 0.707   | 1.41x | +24%           |
| 0.50   | 1.000   | 0.707   | 1.41x | +28%           |

Quantum fidelity holds at 1.000 across all noise levels. Classical degrades and plateaus at ~0.707 (1/√2). Advantage grows monotonically with noise.

- [Results](https://github.com/betatester3016/QM-Concepts/blob/main/Concepts/Petz/sim_petz_vs_classical.py_results.csv) Raw data CSV
- [Noise sweep](https://github.com/betatester3016/QM-Concepts/blob/main/Concepts/Petz/petz_noise_sweep.xlsx) Full parameter sweep

### Caveat

Single qubit simulation, amplitude damping only. Real NISQ hardware involves multiple error types. Results establish structural behavior, not production performance claims.

### Reproduction

- [sim_petz_vs_classical.py](https://github.com/betatester3016/QM-Concepts/blob/main/Concepts/Petz/sim_petz_vs_classical.py) Core loop

Fork, PRs welcome. Remember who saw it first.
