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

Introduces the fundamental Qiskit components used throughout the book, including:

- Circuit construction
- Quantum and classical registers
- Quantum measurements
- Statevector and histogram visualization
- Ideal simulation with **AerSimulator**
- Backend-aware simulation with **GenericBackendV2**
- Matrix Product State (MPS) simulation
- Basic examples for learning and experimentation

This appendix provides the programming foundations required for the remainder of the book.

---

## Appendix B – Qiskit Implementations

Contains the complete Qiskit implementations referenced throughout the chapters.

The notebooks reproduce the quantum circuits presented in the book, including:

- Quantum gates
- Gate decompositions
- Quantum arithmetic circuits
- Quantum Fourier Transform (QFT)
- Deutsch and Deutsch–Jozsa algorithms
- Grover's search algorithm
- Shor's algorithm
- Quantum teleportation
- Dense coding
- Enhanced quantum dense coding
- Quantum walks
- Other representative examples discussed in the text

Each notebook is self-contained and can be executed independently.

---

## Appendix C – Python Simulations and Repository Access

Contains the Python simulations supporting the numerical examples presented throughout the book.

This appendix also provides:

- Repository information
- QR code for direct access
- Download instructions
- Version information
- Software requirements

The directory structure follows the organization of the book, allowing readers to locate each notebook easily.

---

# ⚙️ Requirements

The notebooks were developed and validated using:

- Python **3.13.2**
- **Qiskit 2.5**
- Qiskit Aer
- Qiskit IBM Runtime
- Jupyter Notebook

Install the required packages using:

```bash
python -m pip install --upgrade \
    "qiskit[visualization]>=2.5,<2.6" \
    qiskit-aer \
    qiskit-ibm-runtime \
    jupyter
```

To verify the installed versions:

```bash
python -c "import qiskit; print('Qiskit:', qiskit.__version__)"
python -c "import qiskit_aer; print('Qiskit Aer:', qiskit_aer.__version__)"
```

The notebooks were validated using **Qiskit 2.5**.

Since IBM Quantum and Qiskit continue to evolve, minor API or backend changes may occur after publication. Updated versions of the notebooks will be maintained in this repository whenever appropriate.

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
