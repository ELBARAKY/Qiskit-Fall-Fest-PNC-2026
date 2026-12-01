# Hybrid QAOA–Grover for CVRPTW

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Qiskit 2.x](https://img.shields.io/badge/Qiskit-2.x-6929C4.svg)](https://www.ibm.com/quantum/qiskit)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Event](https://img.shields.io/badge/Hackathon-Qiskit%20Fall%20Fest%20PNC%202026-blueviolet.svg)](#)

A quantum-classical hybrid implementation combining the **Quantum Approximate Optimization Algorithm (QAOA)** with a **Grover-style Time-Window Phase Oracle** to solve the **Capacitated Vehicle Routing Problem with Time Windows (CVRPTW)**.

Developed for **Qiskit Fall Fest PNC 2026 | Quantum Computing Hackathon**.



---

## Overview

The **Capacitated Vehicle Routing Problem with Time Windows (CVRPTW)** is an NP-hard combinatorial optimization problem where a fleet of vehicles with limited capacity must depart from a central depot, serve a set of customers within strict time intervals $[a_i, b_i]$, and return to the depot at minimum total travel cost.

Standard penalty-only QAOA formulations fold all constraints into a single scalar Hamiltonian, which often creates rugged energy landscapes when penalty weights are large. This project explores a **Hybrid QAOA–Grover** architecture that decouples time-window feasibility using a dedicated diagonal phase oracle:

$$U(\gamma_\ell, \beta_\ell, \phi_\ell) = U_M(\beta_\ell)\, U_{\text{TW}}(\phi_\ell)\, U_C(\gamma_\ell)$$

* **Cost / Penalty Operator ($U_C(\gamma_\ell) = e^{-i\gamma_\ell \hat{H}_C}$):** Encodes route distance and capacity/time-window penalties in the computational basis.
* **Grover-Style Time-Window Oracle ($U_{\text{TW}}(\phi_\ell)$):** Applies a targeted relative phase shift $e^{i\phi_\ell}$ to time-window-compliant routing plans.
* **Transverse-Field Mixer ($U_M(\beta_\ell) = e^{-i\beta_\ell \hat{H}_B}$):** Uses $R_X(2\beta_\ell)$ rotations to convert phase contrast into constructive interference on feasible, low-cost routes.

---

