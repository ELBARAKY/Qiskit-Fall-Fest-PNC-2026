# Hybrid QAOA–Grover for CVRPTW

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Qiskit 2.x](https://img.shields.io/badge/Qiskit-2.x-6929C4.svg)](https://www.ibm.com/quantum/qiskit)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Event](https://img.shields.io/badge/Hackathon-Qiskit%20Fall%20Fest%20PNC%202026-blueviolet.svg)](#)

A quantum-classical hybrid implementation combining the **Quantum Approximate Optimization Algorithm (QAOA)** with a **Grover-style Time-Window Phase Oracle** to solve the **Capacitated Vehicle Routing Problem with Time Windows (CVRPTW)**.

Developed for **Qiskit Fall Fest PNC 2026 | Quantum Computing Hackathon**.

---

## Table of Contents

- [Overview](#overview)
- [Mathematical & Circuit Architecture](#mathematical--circuit-architecture)
- [Test Instance & Experimental Results](#test-instance--experimental-results)
- [Repository Structure](#repository-structure)
- [Installation & Usage](#installation--usage)
- [Limitations & Future Work](#limitations--future-work)
- [License & Context](#license--context)

---

## Overview

The **Capacitated Vehicle Routing Problem with Time Windows (CVRPTW)** is an NP-hard combinatorial optimization problem where a fleet of vehicles with limited capacity must depart from a central depot, serve a set of customers within strict time intervals $[a_i, b_i]$, and return to the depot at minimum total travel cost.

Standard penalty-only QAOA formulations fold all constraints into a single scalar Hamiltonian, which often creates rugged energy landscapes when penalty weights are large. This project explores a **Hybrid QAOA–Grover** architecture that decouples time-window feasibility using a dedicated diagonal phase oracle across layers $\ell = 1, \dots, p$:

$$U(\gamma_\ell, \beta_\ell, \phi_\ell) = U_M(\beta_\ell)\, U_{\text{TW}}(\phi_\ell)\, U_C(\gamma_\ell)$$

- **Cost / Penalty Operator ($U_C(\gamma_\ell) = e^{-i\gamma_\ell \hat{H}_C}$):** Encodes route distance and capacity/time-window penalties in the computational basis.
- **Grover-Style Time-Window Oracle ($$U_{\text{TW}}(\phi_\ell)$$):** Applies a targeted relative phase shift $e^{i\phi_\ell}$ to time-window-compliant routing plans.
- **Transverse-Field Mixer ($U_M(\beta_\ell) = e^{-i\beta_\ell \hat{H}_B}$):** Uses $R_X(2\beta_\ell)$ rotations to convert phase contrast into constructive interference on feasible, low-cost routes.

---

## Mathematical & Circuit Architecture

1. **Initial Superposition:** Prepares an equal superposition $\vert{}\psi_0\rangle = H^{\otimes n}\vert{}0\rangle^{\otimes n}$ across the $n$ qubits encoding candidate routing plans.
2. **Cost / Penalty Phase Evolution ($U_C$):** Applies diagonal phase shifts $e^{-i\gamma_\ell c(x)}$ proportional to the penalized classical cost $$c(x) = \text{dist}(x) + 100 \cdot \text{viol}_{\text{cap}}(x)^2 + 100 \cdot \text{viol}_{\text{tw}}(x)$$.
3. **Time-Window Phase Oracle ($U_{\text{TW}}$):** Shifts the relative phase by $e^{i\phi_\ell}$ on time-window-compliant states (distinct from full Grover search, which repeats the exact diffusion operator $2\vert{}s\rangle\langle s\vert{} - I$).
4. **Mixer Operator ($U_M$):** Applies $R_X(2\beta_\ell)$ rotations to mix amplitudes and convert relative phase shifts into constructive/destructive interference.
5. **Hybrid Classical–Quantum Loop:** Evaluates expected cost $\langle \hat{H}_C \rangle = \sum_x P(x)c(x)$ (via exact `Statevector` simulation on small instances), optimizes $(\boldsymbol{\gamma}, \boldsymbol{\beta}, \boldsymbol{\phi})$ classically (grid search followed by `Powell` optimization with a target-state bonus on `|01>`), and decodes/verifies candidate routes classically.

---

## Test Instance & Experimental Results

The notebook evaluates a **4-node** instance (`0` = depot, `1, 2, 3` = clients) with **2 vehicles** (`V0`, `V1`) of capacity $Q = 3$ and unit speed, client demands $q_1 = 2, q_2 = 2, q_3 = 1$, and time windows $[0, 4]$, $[0, 3]$, and $[2, 6]$. Four candidate plans are mapped onto **2 qubits** $\vert{}q_1 q_0\rangle$:

| State | Route V0 | Route V1 | Distance | Cap. Viol. | TW Viol. | Feasible | Penalized Cost |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| `\|00>` | `[0, 1, 2, 0]` | `[0, 3, 0]` | `12.0` | `1` | `1` | No | `212.0` |
| `\|01>` | `[0, 1, 0]` | `[0, 2, 3, 0]` | `12.0` | `0` | `0` | **Yes** | **`12.0` (Optimum)** |
| `\|10>` | `[0, 2, 1, 0]` | `[0, 3, 0]` | `12.0` | `1` | `0` | No | `112.0` |
| `\|11>` | `[0, 3, 1, 0]` | `[0, 2, 0]` | `12.0` | `0` | `1` | No | `112.0` |

- **Single Layer ($p = 1$, 2,000-point grid search):** Best parameters `gamma = 0.992`, `beta = 0.579`, `phi_tw = 0.785`, yielding an expected cost of `62.1423`.
- **Two Layers ($p = 2$, coarse grid + `Powell` refinement with bonus `25.0` on `|01>`):** `gammas = [3.44, 3.818]`, `betas = [0.801, 0.796]`, `phis_tw = [0.041, 6.229]`, achieving an expected cost of `12.1330` and $P(\vert{}01\rangle) = 0.9990$.

---

## Repository Structure

```text
.
├── README.md                # Project documentation
├── 1.png                    # Conceptual CVRPTW diagram referenced in the notebook
└── cvrptw_qaoa_grover.ipynb # Qiskit notebook (classical ground truth, p=1 and p=2 circuits, Matplotlib plots)
