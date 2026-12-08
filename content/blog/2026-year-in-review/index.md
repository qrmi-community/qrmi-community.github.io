---
title: "QRMI in 2026: a year in review"
description: "Looking back on 2026: QRMI became workload-manager agnostic, the community grew from 11 to 21 organizations, and we shipped 47 releases."
date: 2026-12-08
authors: [Munetaka Ohtani]
---

2026 was an exciting year for the QRMI Community, and also a challenging one.
Personally, it was one of the most demanding years I've had, and I'm not sure
I'd want to do it all again. :-)

The Quantum Resource Management Interface (QRMI) exposes quantum processors as
schedulable resources alongside CPUs and GPUs, independent of vendor or
workload manager. Over the year, it went from a Slurm-focused integration layer
to a workload-manager-agnostic interface. It now runs on PBS, IBM LSF, Open
Cluster Scheduler (OCS) and Flux, and supports a growing list of quantum
vendors. We also put a lot of work into making it production-ready: packaging,
[documentation](https://qiskit-community.github.io/qrmi/), testing, typed
errors, logging and new language bindings.

The community itself grew a lot too. [Alice & Bob](https://alice-bob.com/),
[OQTOPUS](https://oqtopus-team.github.io/) and
[Qoro Quantum](https://qoroquantum.net/) joined us, and membership went from 11 organizations at the start of the year
to 21 today. This year also saw the launch of the
[QRI workstream](https://github.com/openQSE/wg-qri) in
[openQSE](https://github.com/openQSE), led by Yoonho Park and Claudio Carvalho,
and many QRMI members are now taking part in it.

None of this would have been possible without all of you.

## Conferences

- **SCA/HPCAsia 2026**: tutorial
  [Workload and workflow management in quantum-classical HPC]({{< relref "/tutorials/sca-hpcasia-2026" >}}),
  by Munetaka Ohtani and Yoonho Park.
- **ISC 2026**: Quantum and Hybrid Quantum/Classical Computing Approaches
  workshop, with Emre Sahin, Oscar Wallis and Aurelien Nober.
- **openQSE Days**: Yoonho Park organized the QRI workstream, and Munetaka
  Ohtani spoke on nomenclature and QRMI.
- **SC26**: tutorial
  [Workload-Manager-Agnostic QPU Integration with QRMI]({{< relref "/tutorials/sc26" >}}),
  by Munetaka Ohtani, Aleksander Wennersteen, Yoonho Park, Vanessa Sochat,
  Kevin Kissell, Jamie Machin, Thomas Badts, Elisabeth Ortega and Konepalli
  Venkateswarlu.

## Papers

- [Examining QRMI as a Unified Interface for Quantum-HPC Integration](https://arxiv.org/abs/2607.19591)
- A peer-reviewed paper by Yoonho Park, presented at the 2nd International
  Workshop for Software Frameworks and Workload Management on Quantum-HPC
  Ecosystems

## Awards

- [HPCwire Readers' Choice Award: Best QC Integration with HPC/AI](https://www.hpcwire.com/2026-readers-editors-choice-best-qc-integration-with-hpc-ai/)

## What we delivered

### Q1

Q1 was about getting QRMI into more hands, on new platforms and through
standard packaging.

- Pasqal's CUDA-Q integration and the Cineca deployment
- Package distribution through PyPI, with CI, and significant improvements to
  our automation and delivery

### Q2

Q2 was about breaking out of Slurm and adding new quantum vendors.

- Workload-manager-agnostic QRMI, running on PBS, IBM LSF, OCS and Flux
- IQM support for evaluations by ORNL and openQSE
- Alice & Bob support
- Resource discovery (evaluated with LSF)
- An accounting prototype, to gather feedback at ISC 2026
- Renaming for the IBM Quantum System API

### Q3

Q3 was about making QRMI production-ready: logging, tests, documentation,
clearer errors and APIs, and a new language binding.

- Enhancements for IBM, Pasqal and IQM
- Python logging
- Lua binding
- Python tests and coverage measurement
- [Sphinx documentation](https://qiskit-community.github.io/qrmi/)
- Build and version information embedded in the binary
- QRMIService in Rust and C as well as Python
- openQSE: typed error handling (`QrmiError`)
- New `status()` and `from_config()` APIs
- openQSE: default implementations for the API
- The [qrmi-community](https://github.com/qrmi-community/) GitHub organization

### Q4

Q4 brought more backends and more ways to run QRMI: a new Slurm plugin,
interactive jobs, and packages for Windows and macOS.

- [OQTOPUS](https://oqtopus-team.github.io/) support
- [Qoro Maestro](https://docs.qoroquantum.net/maestro/) local support
- IBM Executor support
- [QRMI plugin for Slurm HRES 26.11](https://github.com/qrmi-community/slurm-hres-plugins),
  which lets Slurm schedule QRMI quantum resources alongside CPUs and GPUs
- PyPI distributions for Windows and macOS
- Interactive job support in the SPANK plugin
- A [logo](https://github.com/qrmi-community/community-logos)

## By the numbers

Over the year, we shipped 47 QRMI releases (v0.11.0 to v0.28.3) and merged 373
pull requests into main:

| Repository | Merged PRs |
| --- | ---: |
| qiskit-community/qrmi | 237 |
| qiskit-community/spank-plugins | 44 |
| qrmi-community (all repositories) | 92 |
| **Total** | **373** |

The 92 pull requests under qrmi-community break down as follows:

| Repository | Merged PRs |
| --- | ---: |
| slurm-hres-plugins | 31 |
| simulated_quantum_resource | 21 |
| lsf-integration | 14 |
| pbs-integration | 8 |
| qrmi-community.github.io | 6 |
| SC26 | 5 |
| slurm_poller_daemon_example | 4 |
| flux-shell-integration | 3 |

## Looking ahead to 2027

The momentum keeps growing. At SC26, we learned that two more quantum hardware
vendors have started implementing QRMI for their systems, and that another
vendor and a major HPC center are also interested in QRMI. I'm excited to see
the community and the ecosystem expand even further in 2027.

## Thank you

A huge thank you to everyone who contributed this year. That includes the
people who wrote code, reviewed pull requests, filed issues, tested on real
systems, presented at conferences and joined the Open Calls. Thanks as well to
our partners across vendors and HPC centers. Your support and collaboration are
what keep this community moving forward, and I'm really grateful to work with
all of you.
