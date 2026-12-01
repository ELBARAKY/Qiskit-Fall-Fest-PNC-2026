# Hybrid QAOA–Grover for CVRPTW

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Qiskit 2.x](https://img.shields.io/badge/Qiskit-2.x-6929C4.svg)](https://www.ibm.com/quantum/qiskit)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Event](https://img.shields.io/badge/Hackathon-Qiskit%20Fall%20Fest%20PNC%202026-blueviolet.svg)](#)

A quantum-classical hybrid implementation combining the **Quantum Approximate Optimization Algorithm (QAOA)** with a **Grover-style Time-Window Phase Oracle** to solve the **Capacitated Vehicle Routing Problem with Time Windows (CVRPTW)**.

Developed for **Qiskit Fall Fest PNC 2026 | Quantum Computing Hackathon**.

![CVRPTW Architecture](assets/cvrptw_architecture.png)

---

## Overview

The **Capacitated Vehicle Routing Problem with Time Windows (CVRPTW)** is an NP-hard combinatorial optimization problem where a fleet of vehicles with limited capacity must depart from a central depot, serve a set of customers within strict time intervals $[a_i, b_i]$, and return to the depot at minimum total travel cost.

Standard penalty-only QAOA formulations fold all constraints into a single scalar Hamiltonian, which often creates rugged energy landscapes when penalty weights are large. This project explores a **Hybrid QAOA–Grover** architecture that decouples time-window feasibility using a dedicated diagonal phase oracle:

$$U(\gamma_\ell, \beta_\ell, \phi_\ell) = U_M(\beta_\ell)\, U_{\text{TW}}(\phi_\ell)\, U_C(\gamma_\ell)$$

* **Cost / Penalty Operator ($U_C(\gamma_\ell) = e^{-i\gamma_\ell \hat{H}_C}$):** Encodes route distance and capacity/time-window penalties in the computational basis.
* **Grover-Style Time-Window Oracle ($U_{\text{TW}}(\phi_\ell)$):** Applies a targeted relative phase shift $e^{i\phi_\ell}$ to time-window-compliant routing plans.
* **Transverse-Field Mixer ($U_M(\beta_\ell) = e^{-i\beta_\ell \hat{H}_B}$):** Uses $R_X(2\beta_\ell)$ rotations to convert phase contrast into constructive interference on feasible, low-cost routes.

---

## Repository Structure

```text
hybrid-qaoa-grover-cvrptw/
├── assets/
│   └── cvrptw_architecture.png          # Conceptual overview of CVRPTW constraints & objectives
├── notebooks/
│   └── hybrid_qaoa_grover_cvrptw.ipynb  # Interactive step-by-step tutorial & visualizations
├── src/
│   ├── __init__.py
│   ├── cvrptw_instance.py               # 4-node CVRPTW definition & classical ground-truth evaluator
│   └── quantum_solver.py                # p=1 and p=2 Hybrid QAOA-Grover circuits & optimizers
├── tests/
│   └── test_cvrptw.py                   # Unit tests for classical feasibility & quantum simulation
├── main.py                              # Command-line runner reproducing notebook experiments
├── requirements.txt                     # Python dependencies
├── .gitignore                           # Standard Python & Jupyter ignore rules
└── LICENSE                              # MIT License
```

---

## Benchmark Instance & Results

We evaluate a 4-node instance (`0` = Central Depot, `1, 2, 3` = Customers) served by 2 vehicles with capacity $Q = 3$, mapped onto a 2-qubit register $|q_1 q_0\rangle$:

| Basis State | Vehicle 0 Route | Vehicle 1 Route | Distance | Cap. Viol. | TW Viol. | Feasible | Penalized Cost |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `|00>` | `0 → 1 → 2 → 0` | `0 → 3 → 0` | 12.0 | 1 | 1 | No | 212.0 |
| **`|01>`** | **`0 → 1 → 0`** | **`0 → 2 → 3 → 0`** | **12.0** | **0** | **0** | **Yes** | **12.0** |
| `|10>` | `0 → 2 → 1 → 0` | `0 → 3 → 0` | 12.0 | 1 | 0 | No | 112.0 |
| `|11>` | `0 → 3 → 1 → 0` | `0 → 2 → 0` | 12.0 | 0 | 1 | No | 112.0 |

### Simulation Performance (`Statevector`)

* **Single-Layer ($p = 1$) Grid Search:** Achieves expected cost `62.1423` at $(\gamma, \beta, \phi_{\text{tw}}) = (0.992, 0.579, 0.785)$.
* **Two-Layer ($p = 2$) Powell Refinement:** Concentrates **$99.90\%$** probability mass on the feasible optimum `|01>` ($P(|01\rangle) = 0.9990$, expected cost `12.1330`).

---

## Quickstart

### 1. Clone and Install Dependencies

```bash
git clone https://github.com/<your-username>/hybrid-qaoa-grover-cvrptw.git
cd hybrid-qaoa-grover-cvrptw
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Run the CLI Simulation

```bash
python main.py
```

### 3. Launch the Interactive Jupyter Notebook

```bash
jupyter notebook notebooks/hybrid_qaoa_grover_cvrptw.ipynb
```

### 4. Run Tests

```bash
pytest
```

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.


List any tools, runtimes, or dependencies required before running the project:

- Tool or runtime (e.g., Python 3.x, Node.js, Git)

### Installation

1. Clone the repository:
   ```bash
   git clone [https://github.com/your-username/your-repository.git](https://github.com/your-username/your-repository.git)
   cd your-repository
