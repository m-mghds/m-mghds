<div align="center">

# Mostafa Moghaddas

**Hardware Security and Cryptography Researcher**

PUFs · Logic Locking · Side-Channel Analysis · Lightweight Cryptography · FPGA/RTL Design

[Google Scholar](https://scholar.google.com/citations?user=53DOlF4AAAAJ&hl=en) ·
[LinkedIn](https://www.linkedin.com/in/mostafa-moghaddas) ·
[ORCID](https://orcid.org/0009-0009-6132-802X) ·
[Email](mailto:mostafa.moghaddas76@gmail.com)

</div>

## About Me

I am a hardware security and cryptography researcher with an M.Sc. in Computer Architecture Engineering from the Iran University of Science and Technology.

My work combines secure hardware design, cryptographic implementation, machine-learning-based security evaluation, and FPGA/RTL experimentation. My research has focused on Physical Unclonable Functions, logic locking, side-channel analysis, lightweight cryptography, and hardware architectures for resource-constrained systems.

I am particularly interested in:

* Hardware security and trusted computing
* Physical Unclonable Functions and machine-learning modeling attacks
* Logic locking and hardware obfuscation
* Side-channel analysis and implementation-level cryptographic security
* Lightweight and post-quantum cryptography
* FPGA and ASIC implementations of cryptographic primitives

## Featured Projects

| Project                                                                  | Description                                                                                                                                       | Technologies                    |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| [ASCON-Rust](https://github.com/m-mghds/ascon-rs)                        | A readable and testable `no_std` Rust implementation of NIST SP 800-232 Ascon-AEAD128, Hash256, XOF128, and CXOF128.                              | Rust, `no_std`, GitHub Actions  |
| [OPUF](https://github.com/m-mghds/opuf)                                  | Simulation code for the Obfuscated Physical Unclonable Function proposed in our 2025 paper, based on Arbiter PUF and Interpose PUF constructions. | Python, pypuf, machine learning |
| [CPU Fault Analysis](https://github.com/m-mghds/cpu-fault-analysis)      | A Verilog-based fault-analysis workflow involving stuck-at fault collapsing, fault injection, and golden-versus-faulty model comparison.          | Verilog, ModelSim, PLI          |
| [FPGA–DAC Interface](https://github.com/m-mghds/fpga-dac-interface-vhdl) | A VHDL controller for the AD9117 DAC, including SDIO-based register configuration and a 14-bit parallel DDR data path.                            | VHDL, FPGA, SPI/SDIO            |

## Current Work

I am currently working on:

* Side-channel evaluation of ASCON using DPA, CPA, and machine-learning-based attacks
* Hardware implementations of AES and lightweight cryptographic primitives
* Timing, cache, power, and profiling-based analysis of different AES implementations
* FPGA implementations of arithmetic architectures, including Kogge–Stone adders and Karatsuba multipliers
* Hardware-security research involving PUFs, logic locking, and implementation-level attacks

Additional research and hardware projects are being prepared for public release.

## Publications

1. **TestLock: A Testability Logic Locking Method Against Machine Learning-Based Oracle-Less Attacks**
   M. Pandi, **M. Moghaddas**, and H. Beitollahi
   *The Journal of Supercomputing*, 2025
   [DOI](https://doi.org/10.1007/s11227-025-07803-9)

2. **OPUF: Obfuscated PUF Against Machine Learning Modeling Attacks**
   **M. Moghaddas**, M. Pandi, and H. Beitollahi
   *Journal of Circuits, Systems and Computers*, 2025
   [DOI](https://doi.org/10.1142/S0218126625502457) · [Implementation](https://github.com/m-mghds/opuf)

3. **Edge-Sorter: A Hardware Sorting Engine for Area and Power Constrained Edge Computing Devices**
   H. Beitollahi, M. Pandi, and **M. Moghaddas**
   *Microprocessors and Microsystems*, 2024
   [DOI](https://doi.org/10.1016/j.micpro.2024.105006)

## Technical Background

**Programming and HDL:** Rust, C, Python, VHDL, Verilog

**EDA and Simulation:** Xilinx Vivado, Xilinx ISE, Yosys, ABC, OpenROAD, Synopsys Design Compiler, Synopsys HSPICE, ModelSim/QuestaSim, MATLAB

**Hardware:** Artix-7 FPGA, Xilinx 7-Series FPGAs, RISC-V architectures

**Security Areas:** PUFs, logic locking, side-channel analysis, fault analysis, hardware Trojans, lightweight cryptography

## Research and Collaboration

I am interested in research collaborations and Ph.D. or research opportunities involving hardware security, cryptographic engineering, side-channel analysis, secure hardware implementation, and related areas.

For research-related communication, contact me at [m_moghaddas@alumni.iust.ac.ir](mailto:m_moghaddas@alumni.iust.ac.ir).

---

> The cryptographic implementations in these repositories are primarily intended for research, education, experimentation, and reproducibility. Repository-specific security and production-use limitations are documented in their respective README files.
