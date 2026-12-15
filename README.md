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

## Reproducing the notebook

The repository is frozen during manuscript review (see [maintenance](MAINTENANCE.md)).
The notebook was designed for a Colab-style environment and its setup cell
**unconditionally installs qiskit-aer-gpu**, in addition to Qiskit 1.3.2,
Matplotlib and pylatexenc. Do not run that cell blindly on a CPU-only machine.

### CPU-only preparation (candidate)

Use a fresh checkout and an isolated Python environment compatible with
Qiskit 1.3.2 and its simulator. The following is an illustrative Python 3.12
setup, not a recovered lock file or a validated historical environment.

Windows PowerShell:

```powershell
git clone https://github.com/DOKOS-TAYOS/HoLCUs_QAOA.git
cd HoLCUs_QAOA
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install qiskit==1.3.2 qiskit-aer numpy scipy matplotlib pylatexenc notebook
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe -c "from qiskit_aer import AerSimulator; print(AerSimulator().available_devices())"
.\.venv\Scripts\python.exe -m notebook HoLCUs_QAOA.ipynb
```

Linux/Bash:

```bash
git clone https://github.com/DOKOS-TAYOS/HoLCUs_QAOA.git
cd HoLCUs_QAOA
python3.12 -m venv .venv
.venv/bin/python -m pip install qiskit==1.3.2 qiskit-aer numpy scipy matplotlib pylatexenc notebook
.venv/bin/python -m pip check
.venv/bin/python -c "from qiskit_aer import AerSimulator; print(AerSimulator().available_devices())"
.venv/bin/python -m notebook HoLCUs_QAOA.ipynb
```

Stop if dependency resolution or the import fails. The device query is an
installation diagnostic, not validation of the HoLCUs workflow. Use this
environment as the kernel. Skip the GPU installation cell and inspect all
later simulator/device settings before running a small circuit. If a
later cell explicitly requires GPU, stop or adapt a separate untracked copy
for CPU use; do not modify the committed notebook. A complete CPU-only run
has not been verified.

### GPU environment and historical benchmarks

For GPU reproduction, use a separate compatible Linux/Colab environment with
an authorized CUDA-capable device and a simulator build compatible with
Qiskit 1.3.2. Install qiskit-aer-gpu in that environment instead of the CPU
Aer distribution, not on top of it. Verify the driver/runtime compatibility
and Aer device availability before executing any benchmark. The original
notebook does not establish a fully pinned modern GPU stack.

Inspect the recorded timing artifacts and figures listed above before running
new experiments. Record the source revision, resolved package versions,
device, parameters and seeds. Save new outputs separately and do not overwrite
the historical artifacts. New CPU timing is not directly comparable to the
original GPU timing. No notebook, dependencies or timing files have changed.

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