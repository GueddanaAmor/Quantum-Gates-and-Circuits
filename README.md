
<div align="center">

# Quantum Logic Gates and Circuits: An Introduction

### From Mathematical Foundations to Quantum Algorithms and Physical Implementation

**Amor Gueddana and Vasudevan Lakshminarayanan**

**SPIE Press | 2026 | First Edition | PM401**

Official companion repository

</div>

---

## About the Book

*Quantum Logic Gates and Circuits: An Introduction* provides a comprehensive introduction to the mathematical foundations, design, simulation, optimization, and physical implementation of quantum gates and circuits.

Bridging theory and practice, the book brings together concepts from quantum physics, mathematics, computer science, information theory, electrical engineering, telecommunications, cryptography, and photonics.

Its pedagogical approach makes quantum computing accessible to students, educators, researchers, and engineers with a basic knowledge of matrix theory and linear algebra. No prior knowledge of quantum physics is required.

Through theoretical developments, illustrative examples, numerical simulations, and practical circuit implementations, the book establishes a foundation for understanding and exploring emerging quantum technologies.

## Book Information

**Amor Gueddana and Vasudevan Lakshminarayanan**  
*Quantum Logic Gates and Circuits: An Introduction*  
SPIE Press, Bellingham, Washington, USA, 2026.

| Bibliographic information | Details |
|---|---|
| Publisher | SPIE Press |
| Edition | First Edition, 2026 |
| SPIE book identifier | PM401 |
| Paperback ISBN | 9781510695252 |
| PDF ISBN | 9781510695269 |
| EPUB ISBN | 9781510695276 |
| Library of Congress Control Number | 2025042779 |
| Library of Congress Classification | QA76.889 .G84 2025 |

- Publisher: [SPIE](https://www.spie.org)
- Library of Congress: [Official bibliographic record](https://lccn.loc.gov/2025042779)

## Table of Contents

| Chapter | Title |
|---|---|
| 1 | Dirac Notation for Quantum Processing |
| 2 | Framework of Quantum Mechanics: From Single-Qubit to Multi-Qubit Systems |
| 3 | Quantum Gates |
| 4 | Decomposing Quantum Gates Based on Universal Libraries |
| 5 | Basics of Quantum Circuits |
| 6 | Optimization and Execution of Quantum Circuits |
| 7 | Pioneering Quantum Algorithms: Deutsch and Deutsch–Jozsa |
| 8 | Circuits for Implementing and Querying Quantum Databases |
| 9 | Coined Discrete-Time Quantum Walks |
| 10 | Discrete Quantum Fourier Transform |
| 11 | Circuit Implementation of Shor’s Algorithm: A Concrete Threat to Modern Cryptography |
| 12 | Quantum Communication Circuits for Teleportation, Dense Coding, and Quantum Stretching |
| 13 | Physical Implementation of Quantum Gates |
| Appendix A | Basic Elements for Qiskit |
| Appendix B | Qiskit Code Examples Referenced in the Chapters |
| Appendix C | Numerical Simulations Supporting the Book Content |

---

## Repository Contents

This repository provides the Jupyter notebooks, Python source code, and numerical simulations accompanying the book.

The computational resources are organized according to the three appendices and are designed to support independent learning, classroom instruction, experimentation, and reproducibility.

### Appendix A – Basic Elements for Qiskit

This appendix introduces the fundamental Qiskit components and programming techniques used throughout the book:

- Quantum and classical registers
- Quantum circuit construction
- Quantum measurements
- Circuit visualization
- Histogram visualization
- Statevector visualization
- Ideal simulation using `AerSimulator`
- Backend-aware simulation using `GenericBackendV2`
- Matrix Product State (MPS) simulation
- IBM Quantum account configuration
- Circuit execution on IBM Quantum hardware
- Reusable quantum programming examples

These notebooks provide the practical programming foundations required to implement and execute quantum circuits.

### Appendix B – Qiskit Code Examples Referenced in the Chapters

This appendix provides Jupyter notebooks corresponding to selected examples and case studies developed in the book.

| Chapter | Example or case study | Implementation |
|---|---|---|
| 5 | Example 13 | Quantum multiplication by binary shifts |
| 7 | Example 2 | Deutsch–Jozsa algorithm for a constant function |
| 8 | Case Study | Grover’s search algorithm |
| 9 | Example 5 | Two-dimensional quantum walks |
| 10 | Example 4 | Quantum Fourier Transform (QFT) and inverse QFT |
| 12 | Example 3 | Enhanced quantum dense coding |

These implementations enable readers to construct, visualize, simulate, and investigate the behavior of the corresponding quantum circuits.

### Appendix C – Numerical Simulations Supporting the Book Content

The notebook `Simulations.ipynb` contains numerical simulations supporting the theoretical developments, examples, and quantum circuits presented throughout the book.

These simulations complement the mathematical treatment and provide a computational framework for exploring quantum systems and reproducing numerical results.

Appendix C also provides the repository link and a QR code for direct access to the companion computational resources.

---

## Software Environment and Reproducibility

The companion notebooks were developed, tested, and validated using the following software environment:

| Software | Version |
|---|---|
| Python | 3.13.2 |
| Qiskit | 2.5.2 |
| Qiskit Aer | 0.17.2 |
| Qiskit IBM Runtime | 0.49.0 |
| Jupyter Notebook | Interactive computing environment |

**Last verified: November 29, 2026.**

All companion notebooks were verified during the final prepublication review of the book.

### Installation

#### Reproducing the software environment used in the book

For consistency with the implementations and numerical results presented in the book, install the validated Qiskit versions:

```bash
python -m pip install \
    "qiskit[visualization]==2.5.2" \
    qiskit-aer==0.17.2 \
    qiskit-ibm-runtime==0.49.0 \
    jupyter
```

Python 3.13.2 should be installed separately to reproduce the original Python environment.

#### Installing the latest available versions

Readers wishing to work with the latest available software releases may use:

```bash
python -m pip install -U \
    "qiskit[visualization]" \
    qiskit-aer \
    qiskit-ibm-runtime \
    jupyter
```

#### Verifying the installed versions

```bash
python --version
python -c "import qiskit; print('Qiskit:', qiskit.__version__)"
python -c "import qiskit_aer; print('Qiskit Aer:', qiskit_aer.__version__)"
python -c "import qiskit_ibm_runtime; print('Qiskit IBM Runtime:', qiskit_ibm_runtime.__version__)"
```

As Qiskit and IBM Quantum services continue to evolve, changes to APIs, hardware backends, and cloud services may occur after publication.

The validated software versions are recommended for reproducing the implementations presented in the book. Updated computational resources may be made available through this repository when appropriate.

---

## Accessing the Computational Resources

The notebooks can be downloaded directly from this repository or obtained by cloning it:

```bash
git clone https://github.com/GueddanaAmor/Quantum-Gates-and-Circuits.git
```

To launch Jupyter Notebook from the repository directory:

```bash
cd Quantum-Gates-and-Circuits
jupyter notebook
```

The repository can also be accessed using the following QR code.

<div align="center">

<a href="https://github.com/GueddanaAmor/Quantum-Gates-and-Circuits">
  <img src="qr-code.png" alt="QR code for the official companion repository" width="160">
</a>

</div>

## Citation

If you use the notebooks, source code, or numerical simulations in academic publications, research projects, or educational materials, please cite the accompanying book:

> A. Gueddana and V. Lakshminarayanan, *Quantum Logic Gates and Circuits: An Introduction*, SPIE Press, Bellingham, Washington (2026).

### BibTeX

```bibtex
@book{GueddanaLakshminarayanan2026,
  author    = {Gueddana, Amor and Lakshminarayanan, Vasudevan},
  title     = {Quantum Logic Gates and Circuits: An Introduction},
  publisher = {SPIE Press},
  address   = {Bellingham, Washington, USA},
  year      = {2026},
  isbn      = {9781510695252}
}
```

Machine-readable citation metadata is available in the [CITATION.cff](CITATION.cff) file.

## License and Copyright

The original companion software, Jupyter notebooks, and associated software documentation in this repository are distributed under the MIT License.

**Software copyright © 2026 Amor Gueddana and Vasudevan Lakshminarayanan.**

See the [LICENSE](LICENSE) file for the complete license terms.

**Book copyright © 2026 Society of Photo-Optical Instrumentation Engineers (SPIE). All rights reserved.**

The MIT License applicable to the companion software does not extend to the accompanying book or grant permission to reproduce or distribute its copyrighted content.

## Acknowledgments

The authors gratefully acknowledge the reviewers and the SPIE Press editorial and production teams for their valuable comments, constructive suggestions, and continuous support throughout the development and publication of this book.

The authors also acknowledge the academic and research communities whose contributions continue to advance quantum science, engineering, and education.

---

<div align="center">

**Connecting mathematical foundations, computational practice, and emerging quantum technologies.**

*Advancing quantum science and engineering through education, research, and innovation.*

</div>
