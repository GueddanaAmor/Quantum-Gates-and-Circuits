<div align="center">

# Quantum Gates and Circuits: An Introduction

This repository contains the Jupyter notebooks and Python simulations accompanying the book

**_Quantum Gates and Circuits: An Introduction_**

by **Dr. Amor Gueddana** and **Prof. Vasudevan Lakshminarayanan**,

to be published by **SPIE Press (2026)**.

</div>

---

# 📚 Contents

The repository is organized according to the three computational appendices of the book.

## Appendix A – Fundamental Qiskit Elements

This appendix introduces the fundamental Qiskit components used throughout the book, including:

- Quantum and classical registers
- Quantum circuits
- Quantum measurements
- Circuit visualization
- Histogram visualization
- Statevector visualization
- Ideal simulation using **AerSimulator**
- Backend-aware simulation using **GenericBackendV2**
- Matrix Product State (MPS) simulation
- Reusable programming examples

It provides the programming foundations required for the remainder of the book.

---

## Appendix B – Qiskit Implementations

This appendix contains the complete Qiskit implementations referenced throughout the book.

The notebooks reproduce the quantum circuits presented in the chapters, including:

- Quantum gates
- Gate decompositions
- Quantum arithmetic circuits
- Quantum Fourier Transform (QFT)
- Deutsch's algorithm
- Deutsch–Jozsa algorithm
- Grover's search algorithm
- Shor's factoring algorithm
- Quantum teleportation
- Quantum dense coding
- Enhanced quantum dense coding
- Quantum walks
- Additional representative examples discussed in the text

Each notebook is self-contained and can be executed independently.

---

## Appendix C – Python Simulations and Repository Access

This appendix contains the Python simulations supporting the examples presented throughout the book.

It also provides:

- Repository information
- QR code for direct access
- Download instructions
- Software requirements
- Version information

The repository structure follows the organization of the book, allowing readers to locate every notebook quickly and reproduce the presented results.

---

# ⚙️ Requirements

The notebooks were **developed, tested, and validated** using:

- Python **3.13.2**
- **Qiskit 2.5.0**
- Qiskit Aer
- Qiskit IBM Runtime
- Jupyter Notebook

## Installation

### Latest version (recommended)

```bash
python -m pip install -U \
    qiskit \
    qiskit-aer \
    qiskit-ibm-runtime \
    "qiskit[visualization]" \
    jupyter
```

### Version used throughout the book (Qiskit 2.5.0)

```bash
python -m pip install \
    qiskit==2.5.0 \
    qiskit-aer \
    qiskit-ibm-runtime \
    "qiskit[visualization]" \
    jupyter
```

### Verify the installed version

```bash
python -c "import qiskit; print('Qiskit:', qiskit.__version__)"
python -c "import qiskit_aer; print('Qiskit Aer:', qiskit_aer.__version__)"
```

The notebooks were developed, tested, and validated using **Qiskit 2.5.0**.

Since IBM Quantum services and Qiskit continue to evolve, minor API or backend changes may occur after publication. Whenever appropriate, updated versions of the notebooks will be made available through this repository.

---

# 🔗 Access the Code

Scan the QR code below to access the repository.

[![QR Code](qr-code.png)](https://github.com/GueddanaAmor/Quantum-Gates-and-Circuits)

Alternatively, clone the repository using:

```bash
git clone https://github.com/GueddanaAmor/Quantum-Gates-and-Circuits.git
```

---

# 📄 License

This project is distributed under the **MIT License**.

You are free to use, copy, modify, merge, publish, distribute, sublicense, and/or redistribute the source code, provided that the original copyright notice and license are retained.

See the [LICENSE](LICENSE) file for complete details.

---

# 🙏 Acknowledgments

This repository accompanies the book

**_Quantum Gates and Circuits: An Introduction_**

to be published by **SPIE Press (2026)**.

The authors gratefully acknowledge the reviewers and the SPIE Press editorial team for their valuable comments and constructive suggestions, which significantly improved the technical accuracy, consistency, clarity, and pedagogical quality of both the manuscript and its accompanying computational material.
