# Quantum Memory Concepts

## Multi-Qubit Petz (GHZ, Phase Damping γ=0.2)

### Simulation

Global Petz recovers **perfect fidelity**:

| N | Classical F | Petz F | Gain |
|---|-------------|--------|------|
| 1 | 0.973      | 1.000 | 1.03x |
| 3 | 0.926      | 1.000 | **1.08x** |
| 5 | 0.887      | 1.000 | 1.13x |
| 7 | 0.854      | 1.000 | **1.17x** |

**Edge**: Gain *rises* with entanglement. NISQ-ready.

- [Results](https://github.com/betatester3016/QM-Concepts/blob/main/Concepts/Petz/petz_multi_qubit_scaling.csv) Timestamp: 2026-03-06 15:00 CST

### Reproduction

- [petz_multi_qubit_scaling.py](https://github.com/betatester3016/QM-Concepts/blob/main/Concepts/Petz/petz_multi_qubit_scaling.py)