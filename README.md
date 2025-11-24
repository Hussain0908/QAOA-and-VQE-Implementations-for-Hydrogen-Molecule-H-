# QAOA and VQE Implementations for the Hydrogen Molecule (H₂)

This project studies the **ground-state energy of the hydrogen molecule (H₂)** using two quantum variational methods:

- **QAOA (Quantum Approximate Optimization Algorithm)**
- **VQE (Variational Quantum Eigensolver)**

Constructed ansätze, derived closed-form energy expressions, and results with Qiskit simulations.

---

# 🔬 Hydrogen Molecule Hamiltonian

The effective **4-qubit Hamiltonian**:

$$
H = H_0 + V
$$

### Diagonal Part

$$
\begin{aligned}
H_0 &= c_1 I + c_2 Z_2 + c_2 Z_3 + c_3 Z_0 + c_3 Z_1 \\
&\quad + c_4 Z_3 Z_2 + c_5 Z_3 Z_1 + c_5 Z_2 Z_0 \\
&\quad + c_6 Z_2 Z_1 + c_6 Z_3 Z_0 + c_7 Z_1 Z_0
\end{aligned}
$$

### Off-Diagonal Part

$$
\begin{aligned}
V &= c_8 Y_3 Y_2 X_1 X_0 + c_8 X_3 X_2 Y_1 Y_0 \\
&\quad + c_9 X_3 Y_2 Y_1 X_0 + c_9 Y_3 X_2 X_1 Y_0
\end{aligned}
$$

### Hamiltonian Coefficients

| c# | Value |
|----|--------|
| c1 | −0.138754 |
| c2 | −0.152989 |
| c3 | 0.164190 |
| c4 | 0.144579 |
| c5 | 0.111373 |
| c6 | 0.146726 |
| c7 | 0.169348 |
| c8 | −0.035353 |
| c9 | 0.035353 |

---

# ⚙️ QAOA Implementation in Qiskit

### Key Steps:

1. **Hamiltonian Construction**  
   Using `PauliSumOp` in Qiskit to construct the Hamiltonian $H = H_0 + V$ from the coefficients table.  
   Diagonal terms ($H_0$) are implemented using `RZ` and `RZZ` gates, while off-diagonal terms ($V$) are implemented with `RXX` and `RYY` gates.

2. **Ansatz Circuit**  
   The QAOA ansatz is implemented as:
   $'\lvert \psi(\beta, \gamma) \rangle = e^{-i \beta H_0} e^{-i \gamma V} \lvert 0011 \rangle'$
   where `beta` and `gamma` are classical parameters to be optimized. The initial state $\lvert 0011 \rangle$ is prepared using `X` gates.

3. **Simulation and Optimization**  
   - Use a Qiskit simulator to evaluate the expectation value of $H$.  
   - Performed classical optimization over `(beta, gamma)` using an optimizer to approximate the ground-state energy. 

This approach demonstrates the **hybrid quantum-classical workflow**.

---

# ⚙️ VQE Implementation in Qiskit

### Key Steps:

1. **Hamiltonian Construction**  
   Implemented the full Hamiltonian using `PauliSumOp` in Qiskit.

2. **Variational Ansatz Circuit**  
   The ansatz is:
   $'\lvert \psi(\theta) \rangle = e^{-i \theta X_3 X_2 X_1 Y_0} \lvert 0011 \rangle'$.
   This was implemented using standard Qiskit gates: `RX`, `RY`, `CX`, or `RXX`. `θ` was a classical parameter to be optimized.

3. **Simulation and Optimization**  
   - Evaluated the expectation value on a Qiskit simulator.  
   - Used a classical optimizer to minimize the energy with respect to `θ`.  

This workflow shows how **VQE leverages parameterized quantum circuits**.

---
