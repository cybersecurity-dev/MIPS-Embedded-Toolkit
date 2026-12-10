<div align="center">

# **`MbEDT`** | MIPS based Embedded Device Toolkit
</div>

[![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?style=for-the-badge&logo=YouTube&logoColor=white)]()
[![Reddit](https://img.shields.io/badge/Reddit-FF4500?style=for-the-badge&logo=reddit&logoColor=white)]()

The **MIPS** (_Microprocessor without Interlocked Pipeline Stages_) architecture is a RISC (_Reduced Instruction Set Computer_) instruction set architecture (ISA) initially developed by MIPS Computer Systems in the early 1980s. It's known for its clean, simple design and has been influential in computer architecture education.
<p align="center">
    <a href="https://github.com/cybersecurity-dev/"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/github.svg" alt="GitHub"></a>
    &nbsp;
    <a href="https://www.youtube.com/@CyberThreatDefense"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/youtube.svg" alt="YouTube"></a>
    &nbsp;
    <a href="https://cyberthreatdefence.com/my_awesome_lists"><img height="20" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/blog.svg" alt="My Awesome Lists"></a>
    <img src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/bar.gif">
</p>

```mermaid
timeline
    title MIPS Architecture Timeline

    1981 : Stanford MIPS research begins
         : Led by John L. Hennessy
         : Explores simple RISC instructions
         : Software manages pipeline hazards

    1984 : MIPS Computer Systems founded
         : Stanford research moves toward commercialization
         : MIPS processor and toolchain development expands

    1985 : MIPS I and R2000
         : First commercial MIPS implementation
         : 32-bit load-store architecture
         : 32 general-purpose registers
         : Fixed 32-bit instruction encoding
         : Branch-delay slots

    1988 : R3000
         : Improved cache organization
         : Integrated memory-management unit
         : Shared-memory multiprocessing support
         : Widely adopted commercial MIPS processor

    1989 : MIPS II and R6000
         : Load-linked and store-conditional introduced
         : Branch-likely instructions added
         : Improved double-precision floating-point transfers
         : Designed primarily for servers

    1991 : MIPS III and R4000
         : First 64-bit MIPS architecture
         : 64-bit registers and integer operations
         : Integrated floating-point unit
         : Used in workstations, servers and embedded systems

    1992 : Silicon Graphics acquires MIPS
         : MIPS technology becomes central to SGI systems
         : High-performance workstation development continues

    1994 : MIPS IV and R8000
         : Conditional-move instructions
         : Floating-point enhancements
         : Designed for high-performance computing

    1994 : MIPS V specified
         : Extends floating-point capabilities
         : No processor fully implements MIPS V
         : Later MIPS64 incorporates its direction

    1995 : R10000 generation
         : Out-of-order superscalar execution
         : High-performance 64-bit implementation
         : Used in advanced SGI workstations and servers

    1998 : MIPS Technologies formed
         : MIPS is spun out of Silicon Graphics
         : Strategic focus shifts toward embedded processors

    1999 : MIPS32 and MIPS64 introduced
         : Architecture reorganized into 32-bit and 64-bit families
         : Replaces the earlier cumulative MIPS I-V model
         : Supports embedded and licensed processor implementations

    2000s : Embedded and consumer adoption
          : Routers and networking equipment
          : Set-top boxes and consumer electronics
          : Game consoles and embedded controllers
          : Broad system-on-chip licensing

    2002 : MIPS32 and MIPS64 Release 2
         : Improved symmetric multiprocessing support
         : PAUSE and additional memory barriers
         : Improved interrupt and translation support

    2006 : MIPS32 Release 2 embedded era
         : Wider adoption in network and consumer systems
         : DSP and compressed-instruction extensions expand

    2010 : microMIPS and Release 3
         : Compressed instruction encoding
         : Improved code density
         : TLB and memory-management enhancements
         : Better fit for embedded devices

    2012 : MIPS acquired by Imagination Technologies
         : Architecture and processor licensing continue
         : Aptiv processor families target embedded markets

    2013 : MIPS32 and MIPS64 Release 5
         : Hardware-assisted virtualization
         : MIPS SIMD Architecture
         : Improved security and memory-management features

    2014 : MIPS32 and MIPS64 Release 6
         : Major instruction-set modernization
         : Branch-delay slots removed from new compact branches
         : Updated arithmetic and control-flow instructions
         : Improved virtualization and SIMD support

    2018 : MIPS acquired by Wave Computing
         : MIPS intellectual property changes ownership
         : AI and dataflow strategies become organizational priorities

    2021 : MIPS organization shifts toward RISC-V
         : New processor-development direction announced
         : Active proprietary MIPS ISA development winds down

    2020s : MIPS legacy continues
          : Existing embedded and networking deployments
          : Computer-architecture education
          : Emulation, operating-system and compiler support
          : Historical influence on later RISC designs
```



## 📖 Contents
- [My Awesome Lists](#my-awesome-lists)
- [Contributing](#contributing)
- [Contributors](#contributors)




<details>

<summary>Install required tools on Linux</summary>

### For Ubuntu 18.04, 20.04, 22.04

```bash
sudo apt-get update
```
</details>


<details>

<summary>Install required python libs</summary>

### pip install
```bash
pip install -r requirements.txt
python3 setup.py install
```

### conda install
```bash
conda config --add channels conda-forge
conda install --file requirements_conda.txt
python3 setup.py install
```

</details>

| Feature             | MIPS (Microprocessor without Interlocked Pipeline Stages) | ARM (Advanced RISC Machines) |
|----------------------|---------------------------------------------------------|-----------------------------|
| **Instruction Set** | Primarily 32-bit fixed length, load-store architecture | Variable length (mostly 32-bit, with 16-bit Thumb) |
| **Instruction Format**| Fewer formats (R, I, J types)                          | More complex and numerous formats |
| **Registers** | 32 general-purpose registers                           | Up to 32 general-purpose registers (32-bit or 64-bit) |
| **Addressing Modes** | Simpler addressing modes                               | More complex and flexible addressing modes |
| **Execution** | Focus on single-cycle execution for most instructions   | Emphasis on low power consumption and efficiency |
| **Branching** | Delayed branches                                        | Conditional execution of many instructions |
| **Data Alignment** | Strict data alignment requirements                      | More flexible data alignment |
| **Endianness** | Configurable (Big or Little Endian)                     | Bi-endian (configurable, often Little Endian by default) |
| **History & Usage** | Historically used in embedded systems, networking, workstations; popular for teaching RISC concepts | Dominant in mobile devices, embedded systems, and increasingly in servers and desktops |
| **SIMD Extensions** | MIPS-3D, MDMX                                           | NEON, SVE, SVE2               |
| **Power Consumption** | Generally higher                                        | Generally lower                 |
| **Complexity** | Simpler instruction set and architecture               | More complex instruction set and architecture |

##

### My Awesome Lists
You can access the my awesome lists [here](https://cyberthreatdefence.com/my_awesome_lists)

### Contributing

[Contributions of any kind welcome, just follow the guidelines](contributing.md)!

### Contributors

[Thanks goes to these contributors](https://github.com/cybersecurity-dev/MIPS-Embedded-Toolkit/graphs/contributors)!

[🔼 Back to top](#mips-based-embedded-device-toolkit)
