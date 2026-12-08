# ProcessLab Simulator - Deterministic Discrete-Event & Virtual PLC Digital Twin

An educational industrial automation and discrete-event simulation (DES) platform combining deterministic plant physics, a virtual programmable logic controller (PLC) scan cycle, formal safety verification, and an interactive 3D digital twin. ProcessLab models modular production cells with finite buffer capacities, stochastic arrivals, quality-based sorting, and statistically reproducible paired experiments without requiring physical PLC hardware.

![ProcessLab 3D Digital Twin and Virtual PLC Control](docs/processlab-digital-twin.png)

**Key Features:**
- **Deterministic Simulation Core:** Independent seeded pseudo-random streams for arrivals, service times, and defect generation, enforcing strict item and mass conservation with finite-capacity blocking across modular plant stations.
- **Virtual PLC & Hardware Interlock Model:** Deterministic scan-cycle execution of validated boolean, comparison, timer, and counter control logic with an independent emergency-stop hardware inhibit override.
- **Formal Safety Verification:** Machine-checked mathematical proofs verifying emergency-stop output inhibition and bounded on-delay timer safety properties.
- **Interactive 3D Digital Twin:** Real-time plant visualization featuring animated conveyors, optical inspection gates, diverter pushers, status light stacks, and local operator and PLC control stations.
- **Statistical Experimentation:** Paired baseline-versus-alternative replications with warmup filtering, confidence intervals, and reproducible experimental runs.

![ProcessLab Paired Statistical Experimentation](docs/processlab-experiments.png)

**Public Scope Notice:**
This repository serves as a public architectural showcase. The simulation engine, 3D scene modules, formal proof artifacts, local server, and experimental export tools remain in the private working repository.
