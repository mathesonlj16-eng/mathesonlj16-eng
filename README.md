# Lucas Matheson

**Security, systems and data** · BSc Computer Science, Minor in Data Analytics, Wilfrid Laurier University (January 2027) · Ontario, Canada

I build and test software where trust and correctness matter: proving which CI job is asking before a release ships, measuring what compilers and GPUs actually do, and keeping data honest about what it can and can't show.

## Security work

- **[Approval Autopsy — OIDC Lab](https://github.com/mathesonlj16-eng/approval-autopsy-oidc-lab)**: checks which GitHub Actions job is asking before a build or release can run. It has a threat model, offline verifier tests, CodeQL and OpenSSF Scorecard. Across three recorded runs, every attack case (replay, wrong audience, cross-role, swapped artifact) was refused.
- **[Linux Detection Lab](https://github.com/mathesonlj16-eng/linux-detection-lab)**: runs Atomic Red Team techniques against auditd and eBPF telemetry with Sigma detection rules, then measures coverage. Caught 41 of 47 techniques; the misses and the reasons are written up and mapped to MITRE ATT&CK.
- **[PLC Attack-and-Defence Lab](https://github.com/mathesonlj16-eng/plc-security-lab)**: a closed-loop ICS lab that simulates a factory tank controller — a Python soft PLC and the OpenPLC runtime running the same IEC 61131-3 program — attacks it over Modbus/TCP (reconnaissance, unauthorised commands, setpoint tampering, replay, flooding, low-and-slow drift), and scores three detectors against each. Every attack is mapped to MITRE ATT&CK for ICS, an independent safety interlock prevents the overflow attacks, and there were zero false alarms on a held-out normal run.
- **[LLVM fix for Intel CET instructions (merged)](https://github.com/llvm/llvm-project/pull/245739)**: llvm-mca treated ENDBR, the branch-target marker used by Control-flow Enforcement Technology, as an expensive system instruction, so it overestimated the cost of hardened code by about 3.6x. The patch corrects how ENDBR is scheduled and adds tests across five x86 CPU models.

## Selected work

- **[GovTrace — AI Governance Research Prototype](https://github.com/mathesonlj16-eng/GovTrace-Research)** — Independent research prototype that traces how a policy amendment affects registered AI systems, obligations and prior assessments, and turns those changes into human-reviewed reassessment work. Full-stack TypeScript (React, Express/Node.js, PostgreSQL, Docker Compose, Playwright) with a deterministic, versioned policy-control engine. Historical replays of Directive on Automated Decision-Making amendments matched 386/386 and 218/218 expected per-system changes across fictional systems; the expected changes were developer-defined, with no independent answer key. Public repo holds documentation, methodology and screenshots; source code is private.
- **[llama.cpp Speculative Rollback Study](https://github.com/mathesonlj16-eng/llama-speculative-rollback-study)** — Reproducible GPU inference investigation on a GTX 1650. Profiled speculative decoding, prototyped recurrent-state rollback optimizations, and validated greedy correctness on CPU reference kernels with mutation tests. Target checkpoint-free rollback reduced two-slot median wall time by 15.3% in the original experiment and 20.4% in a clean rerun under a different restore-count mode; plain decoding remained fastest for the tested model pair. [Verified release v1.0.0](https://github.com/mathesonlj16-eng/llama-speculative-rollback-study/releases/tag/v1.0.0).
- **[LLVM Performance Investigator](https://github.com/mathesonlj16-eng/llvm-performance-investigator)** — Compiler investigations covering loop vectorization, aliasing, machine code, and measured runtime behavior, plus a small verified LLVM pass. Reports include reproducibility instructions and limitations.
- [**llama.cpp CUDA compatibility fix (merged upstream)**](https://github.com/ggml-org/llama.cpp/pull/33064) — Corrected outdated CUDA compiler guidance for dp4a MMQ, addressing CUDA 13 architecture compatibility and CMake configuration. Compiled and validated using CUDA 13.2 on an NVIDIA GTX 1650 (SM75).
- **[AgencyFlow AI](https://github.com/mathesonlj16-eng/AgencyFlow-AI)** — Local-first AI workflow application using FastAPI, Ollama, n8n, and SQLite, with evaluation and human-controlled execution.
- **[Athlete Performance Intelligence](https://github.com/mathesonlj16-eng/athlete-performance-intelligence)** — Time-ordered ML evaluation against simple baselines, using synthetic athlete data and stress tests.
- **[Notice Atlas](https://github.com/mathesonlj16-eng/notice-atlas-demo)** — Procurement intelligence demo that handles conflicting evidence and excludes unverified deadlines from reporting.
- **[Community Resource Workflow](https://github.com/mathesonlj16-eng/community-resource-workflow-demo)** — WordPress plugin for moderated community resource submissions and publication.

## How I work

I prefer small reproducible experiments, measurable results, and explicit limitations. In research-oriented work, I distinguish an observed effect from a proven cause; in product work, I focus on delivering a functional end-to-end system.

## Currently

- Finishing my BSc in Computer Science, Minor in Data Analytics (January 2027)
- Exploring compiler and GPU performance, AI infrastructure, and security while continuing full-stack development
- Open to security, data and systems roles, including government and defence work that requires a security clearance

## Contact

- [LinkedIn](https://www.linkedin.com/in/lucas-matheson-251521349/)
- mathesonlj16@gmail.com
