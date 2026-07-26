# HoLCUs_QAOA

Research notebook and benchmark artifacts for testing **HoLCUs**-based expectation estimation inside **QAOA** workflows (classical simulators / Aer).

**Author:** Alejandro Mata Ali

## Paper

This repository accompanies:

> Alejandro Mata Ali. *Fast Expectation Value Calculation Speedup of Quantum Approximate Optimization Algorithm: HoLCUs QAOA*. arXiv:2503.01748, 2025. https://arxiv.org/abs/2503.01748

See also [`CITATION.cff`](CITATION.cff) for machine-readable citation metadata.

## Contents

| Path | Description |
|------|-------------|
| `HoLCUs_QAOA.ipynb` | Main Colab-oriented notebook: HoLCUs QAOA vs standard QAOA timing |
| `HoLCUs_final`, `HoLCUs_layers_*`, `normal_layers_*` | Saved timing / result artifacts |
| `Time_*.pdf` | Timing comparison figures |

## License

Licensed under the **Apache License 2.0**. See [`LICENSE`](LICENSE).

Copyright 2025 Alejandro Mata Ali.

## Dependencies

Not vendored; install and license separately. The notebook targets **Qiskit 1.3.2** and typically uses:

| Package | Role | Typical license |
|---------|------|-----------------|
| [Qiskit](https://github.com/Qiskit/qiskit) | Circuits / transpilation | Apache-2.0 |
| [qiskit-aer](https://github.com/Qiskit/qiskit-aer) (optional `qiskit-aer-gpu`) | Simulator backend | Apache-2.0 |
| NumPy | Arrays / numerics | BSD-3-Clause |
| SciPy | Classical optimizer (`minimize`) | BSD-3-Clause |
| Matplotlib | Plotting | PSF-based |
| pylatexenc | Circuit drawing support | MIT |

Install example (as in the notebook):

```bash
pip install qiskit==1.3.2 matplotlib pylatexenc qiskit-aer
# optional GPU simulator:
# pip install qiskit-aer-gpu
```

## How to cite

```bibtex
@misc{mataali2025holcusqaoa,
  title={Fast Expectation Value Calculation Speedup of Quantum Approximate Optimization Algorithm: HoLCUs QAOA},
  author={Mata Ali, Alejandro},
  year={2025},
  eprint={2503.01748},
  archivePrefix={arXiv},
  primaryClass={quant-ph},
  url={https://arxiv.org/abs/2503.01748}
}
```
