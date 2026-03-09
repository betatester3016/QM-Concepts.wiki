# Quantum Memory Concepts

## Petz recovery: fidelity advantage over classical repetition scales with noise. Scalable QEC candidate for AI learning on NISQ hardware.

### The concept

Classical error correction fights noise through repetition — majority vote wins. Under sustained noise, it collapses. Petz recovery uses the mathematical structure of the noise channel itself to reverse degradation. The noisier the system, the stronger the case for Petz.

$$ \mathcal{R}_{\sigma, \mathcal{N}}(\rho) = \sigma^{1/2} \mathcal{N}^\dagger \left( (\mathcal{N}(\sigma))^{-1/2} \rho (\mathcal{N}(\sigma))^{-1/2} \right) \sigma^{1/2} $$

### Simulation

### Petz Recovery Scaling — N=1 to 5 Qubits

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

- [petz_1_to_5_qubit_comparison.xlsx](https://github.com/betatester3016/QM-Concepts/blob/main/Concepts/Petz/petz_1_to_5_qubit_comparison.xlsx) Full comparison table

### Reproduction

- [sim_petz_vs_classical.py](https://github.com/betatester3016/QM-Concepts/blob/main/Concepts/Petz/petz_multi_qubit_scaling.py) Multi qubit scaling.

