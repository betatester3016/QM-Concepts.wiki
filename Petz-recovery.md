# Quantum Memory Concepts

## Petz recovery sims proving 400x fidelity hold vs classical reps in noisy loops scalable QEC for AI learning on NISQ hardware.

###  The concept

Kid-learning analogy: quantum "remembers" through noise via Petz map; classical repetition drowns.

$$ \mathcal{R}_{\sigma, \mathcal{N}}(\rho) = \sigma^{1/2} \mathcal{N}^\dagger \left( (\mathcal{N}(\sigma))^{-1/2} \rho (\mathcal{N}(\sigma))^{-1/2} \right) \sigma^{1/2} $$

### Simmulation

**100 Reps (t=0-20, step 0.2)**:

| Reps | Quantum | Classical |
|------|---------|-----------|
| 0    | 1.000   | 1.000     |
| 50   | ~0.52   | ~0.01     |
| 100  | 0.397   | 0.001     |

- [Results](https://github.com/betatester3016/QM-Concepts/blob/main/Concepts/Petz/sim_petz_vs_classical.py_results.csv) Raw data CVS file

### Graphical representation
![graph 01](https://github.com/betatester3016/QM-Concepts/blob/main/Concepts/Petz/slower_decay_01.png)

Slower decay results in 178x mean advantage.

### Reproduction

- [sim_petz_vs_classical.py](https://github.com/betatester3016/QM-Concepts/blob/main/Concepts/Petz/sim_petz_vs_classical.py) Core loop
