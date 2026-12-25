# Project 1: First Quantum Circuit & GHZ State
**Quantum Computing Virtual Internship · Python · Qiskit · Quantum Circuit Simulation**

Can three quantum bits be connected to form an entangled quantum state? This project explores the creation and simulation of a three-qubit GHZ (Greenberger–Horne–Zeilinger) state using Qiskit and Python.

The project demonstrates fundamental quantum computing concepts, including superposition, quantum gates, entanglement, measurement, and quantum circuit simulation using Qiskit Aer.

## Project Overview

The project implements a three-qubit quantum circuit to generate and analyze a GHZ state.

The implementation includes:

- **Quantum Circuit Creation** – creates a quantum circuit containing three qubits and three classical bits.
- **Hadamard Gate** – applies a Hadamard gate to the first qubit to create superposition.
- **CNOT Gates** – applies two Controlled-NOT gates to establish entanglement between the three qubits.
- **Statevector Verification** – examines the quantum state and its probability distribution before measurement.
- **Quantum Simulation** – executes the circuit using the Qiskit Aer simulator.
- **Measurement Visualization** – displays measurement counts using a histogram.

## Run the Project

### 1. Open Google Colab

Open [Google Colab](https://colab.research.google.com/) and create a new Python notebook.

### 2. Install Dependencies

Run the following command in a code cell:

```python
!pip install qiskit qiskit-aer pylatexenc
```

### 3. Import Required Libraries

```python
from qiskit import QuantumCircuit, transpile
from qiskit_aer import AerSimulator
from qiskit.quantum_info import Statevector
from qiskit.visualization import plot_histogram
import matplotlib.pyplot as plt
```

### 4. Create the Quantum Circuit

```python
qc = QuantumCircuit(3, 3)
```

### 5. Apply Quantum Gates

```python
qc.h(0)

qc.cx(0, 1)
qc.barrier()

qc.cx(0, 2)

qc.draw(output='mpl')
```

### 6. Verify the GHZ State

```python
state = Statevector.from_instruction(qc)

print("Quantum State:")
print(state)

print("\nProbabilities:")
print(state.probabilities_dict())
```

### 7. Measure the Qubits

```python
qc.measure([0, 1, 2], [0, 1, 2])
```

### 8. Run the Quantum Simulation

```python
simulator = AerSimulator()

compiled_circuit = transpile(qc, simulator)

job = simulator.run(compiled_circuit, shots=1024)

result = job.result()

counts = result.get_counts()

print("Measurement Results:")
print(counts)
```

### 9. Visualize the Results

```python
plot_histogram(counts)
plt.title("GHZ State Measurement Results")
plt.show()
```

## Research Objectives

- Understand the fundamental concepts of quantum computing.
- Construct a quantum circuit using three qubits.
- Generate superposition using a Hadamard gate.
- Create quantum entanglement using CNOT gates.
- Prepare and verify a three-qubit GHZ state.
- Simulate quantum measurements using Qiskit Aer.
- Analyze and visualize measurement outcomes.

## Quantum State

The project generates the following three-qubit GHZ state:

\[
|GHZ\rangle = \frac{|000\rangle + |111\rangle}{\sqrt{2}}
\]

This state represents a superposition of two correlated quantum states.

The expected measurement probabilities are:

| Measurement Outcome | Probability |
|---|---:|
| 000 | 50% |
| 111 | 50% |
| Other combinations | 0% |

## Methodology

### 1. Quantum Circuit Initialization
Create a quantum circuit with three quantum bits and three classical bits. Initially, all qubits are in the state |000⟩.

### 2. Superposition Generation
Apply a Hadamard gate to the first qubit to create an equal superposition of |0⟩ and |1⟩.

### 3. Entanglement Generation
Apply two CNOT gates using the first qubit as the control qubit and the remaining two qubits as target qubits.

### 4. GHZ State Preparation
The resulting circuit generates the entangled state:

\[
\frac{|000\rangle+|111\rangle}{\sqrt{2}}
\]

### 5. Statevector Analysis
Use the Statevector function to examine the quantum state and verify its probability amplitudes before measurement.

### 6. Measurement and Simulation
Measure all three qubits and execute the circuit using Qiskit Aer with 1,024 shots.

### 7. Result Visualization
Generate a histogram to display the frequency of the measurement outcomes and analyze the correlated results.

## Expected Results

The ideal simulator is expected to produce two measurement outcomes:

- **000:** Approximately 50% probability.
- **111:** Approximately 50% probability.

The exact measurement counts may vary between simulation runs because of sampling.

The absence of other measurement outcomes in the ideal simulation confirms the expected GHZ measurement pattern.

## Technologies Used

- Python
- Google Colab
- Qiskit
- Qiskit Aer
- NumPy
- Matplotlib
- Pylatexenc

## Project Structure

```text
first-quantum-circuit-ghz-state/
│
├── Project_1_GHZ_State.ipynb
├── README.md
└── requirements.txt
```

## Applications

- Understanding quantum entanglement.
- Studying multi-qubit quantum systems.
- Exploring quantum information processing.
- Learning quantum circuit design and simulation.
- Building a foundation for advanced quantum algorithms.

## Limitations

- The project uses an ideal quantum simulator rather than physical quantum hardware.
- The implementation is limited to three qubits.
- Simulation results may differ when realistic hardware noise is introduced.
- The project demonstrates fundamental quantum computing concepts rather than practical quantum advantage.

## Future Scope

- Execute the GHZ circuit on real quantum hardware.
- Extend the implementation to more qubits.
- Introduce quantum noise models and analyze their effects.
- Explore quantum error correction techniques.
- Investigate other entangled quantum states.

## References and Technologies

- [Qiskit Documentation](https://quantum.cloud.ibm.com/docs)
- [Qiskit Aer Documentation](https://qiskit.github.io/qiskit-aer/)
- [Google Colab](https://colab.research.google.com/)

---

**Project 1 – First Quantum Circuit & GHZ State**

*Quantum Superposition · Quantum Entanglement · Hadamard Gate · CNOT Gate · Qiskit Simulation*
