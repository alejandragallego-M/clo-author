# Domain Profile

<!--
HOW TO USE: Fill this in manually OR let /discover (interactive interview) generate it.
All agents read this file to calibrate their field-specific behavior.
Delete sections that don't apply. Add sections specific to your field.
The upstream agents may default to applied economics if no field is specified.
-->

## Field

**Primary:** Theoretical and Computational Chemistry
**Adjacent subfields:** Quantum chemistry, electronic structure theory, quantum dynamics, physical chemistry, computational materials chemistry, molecular spectroscopy, computational method development, statistical mechanics, electrochemistry, molecular dynamics, and quantum technologies.

**Software:** ORCA, CP2K, Quantum ESPRESSO, Gaussian, and VMD (visualization); Python, C++, and Bash for scientific programming and automation. Select methods and software according to the project rather than assuming all are required.

---

## Target Journals (ranked by tier)

<!-- The Orchestrator uses this for journal selection. The Librarian prioritizes these in searches.
     These are indicative groups based on scope, not bibliometric rankings or a fixed submission order. -->

| Tier | Journals |
|------|----------|
| Broad / high-selectivity | JACS, Angewandte Chemie International Edition, Chemical Science, Physical Review Letters |
| Top field | Journal of Chemical Theory and Computation, The Journal of Chemical Physics |
| Strong field | Physical Chemistry Chemical Physics, The Journal of Physical Chemistry A/B/C, The Journal of Physical Chemistry Letters, Journal of Computational Chemistry |
| Specialty | Molecular Physics, Chemical Physics, Physical Review A/B, Journal of Molecular Spectroscopy, Journal of Electroanalytical Chemistry, Journal of Chemical Information and Modeling |

Choose according to the scientific contribution and current journal scope, not tier alone. Publisher scope references: [ACS theoretical and computational chemistry collection](https://pubs.acs.org/theoretical-computational-chemistry), [JCTC](https://pubs.acs.org/page/jctcce/about.html), [JCC](https://onlinelibrary.wiley.com/page/journal/1096987x/homepage/productinformation.html).

---

## Common Data Sources

<!-- The Explorer prioritizes these. The explorer-critic knows their quirks. -->

| Dataset | Type | Access | Notes |
|---------|------|--------|-------|
| Project calculations | Structures, input/output files, trajectories, energies, spectra | Local or HPC; project-dependent | Preserve original files; record software versions, settings and provenance |
| NIST Chemistry WebBook | Experimental thermochemistry and spectra | Public | Check measurement conditions, phase and units |
| PubChem / Crystallography Open Database | Molecular or crystal structures | Public | Check structure identity, geometry and provenance |
| Materials Project / NOMAD | Computed materials properties and calculation records | Public or account/API-dependent | Check computational methodology and comparability |
| Published literature and supporting information | Experimental benchmarks and theoretical results | Open or subscription-dependent | Verify citations, conditions, uncertainty and reuse terms |

---

## Common Identification Strategies

<!-- The Strategist considers these first. The strategist-critic knows field-specific threats.
     In this domain, identification strategies refer to computational methodology and validation,
     not econometric causal identification. -->

| Strategy | Typical Application | Key Assumption to Defend |
|----------|-------------------|------------------------|
| HF, post-HF, DFT | Electronic structure, energies, geometries | Adequacy of correlation treatment, basis and functional |
| TDDFT and excited-state wavefunction methods | Electronic spectra and excited states | Appropriate description of state character and excitations |
| Geometry optimization and frequency analysis / DFPT | Stationary points, vibrations and response properties | Convergence and correct characterization of stationary points |
| Periodic electronic structure | Solids, interfaces and materials | Convergence with cutoff, k-points and cell size where relevant |
| Molecular dynamics and statistical sampling | Thermodynamic and time-dependent observables | Suitable potential, ensemble, sampling and integration |
| Quantum and nonadiabatic dynamics | Electronic populations, transfer and coherence | Valid Hamiltonian, dynamical approximations and state representation |
| Electrochemical and electron-transfer models | Redox processes, interfaces and kinetics | Appropriate solvation, potential reference and kinetic assumptions |
| Benchmarking and sensitivity analysis | Method development and quantum technologies | Suitable reference results and robustness to numerical/model choices |

---

## Field Conventions

<!-- The Coder and Writer follow these. The writer-critic checks for them. -->

- Report methods, software versions, relevant input parameters, charge and multiplicity, and units; include basis sets, functionals, pseudopotentials, boundary conditions or ensembles where applicable.
- Preserve raw calculation outputs and structures; make data processing and figures reproducible with scripts.
- Check convergence and physical validity; normal program termination alone does not establish scientific validity. Consult version-specific software documentation for input keywords.
- Distinguish computed results from experimental measurements, model assumptions and interpretations; report relevant uncertainties and limitations.
- Use consistent state labels, energy references and unit conversions. Match theoretical and experimental conditions before comparing results.
- Cite original methods and software papers when relevant; verify bibliographic details before inserting citations.
- Respond in the user's language (English or Spanish); scientific writing, code comments and documentation should be in English.

---

## Notation Conventions

<!-- The Writer and writer-critic enforce these. Follow established project notation when defined. -->

| Symbol | Meaning | Anti-pattern |
|--------|---------|-------------|
| $\hat{H}$, $H_{ij}$ | Hamiltonian operator and matrix element | Confusing operator and matrix representations |
| $E_i$, $\lvert\psi_i\rangle$ | Energy and quantum state | Undefined energy reference or state basis |
| $\rho$ | Density operator or electron density, as explicitly defined | Switching meanings without definition |
| $\mathbf{R}$, $Q_k$ | Nuclear coordinates and normal-mode coordinate | Mixing Cartesian, mass-weighted and dimensionless coordinates |
| $\omega_k$, $\tilde{\nu}_k$ | Angular frequency and spectroscopic wavenumber | Mixing angular frequency, frequency and cm$^{-1}$ |
| $V_{ij}$ | Coupling matrix element, when applicable | Unspecified basis, phase or sign convention |
| $k_B$, $\hbar$ | Boltzmann and reduced Planck constants | Mixing unit systems without conversion |

---

## Seminal References

<!-- The Librarian ensures these are cited when relevant. The strategist-critic knows their methods. -->

| Paper | Why It Matters |
|-------|---------------|
| Hohenberg & Kohn (1964), [Inhomogeneous Electron Gas](https://doi.org/10.1103/PhysRev.136.B864) | Ground-state density functional theory |
| Kohn & Sham (1965), [Self-Consistent Equations Including Exchange and Correlation Effects](https://doi.org/10.1103/PhysRev.140.A1133) | Kohn–Sham formulation of DFT |
| Runge & Gross (1984), [Density-Functional Theory for Time-Dependent Systems](https://doi.org/10.1103/PhysRevLett.52.997) | Foundation of TDDFT |
| Verlet (1967), [Computer “Experiments” on Classical Fluids. I](https://doi.org/10.1103/PhysRev.159.98) | Classical molecular dynamics and integration |
| Tully (1990), [Molecular dynamics with electronic transitions](https://doi.org/10.1063/1.459170) | Fewest-switches surface hopping |
| Baroni et al. (2001), [Phonons and related crystal properties from density-functional perturbation theory](https://doi.org/10.1103/RevModPhys.73.515) | DFPT and lattice dynamics |

---

## Theoretical Foundational References

<!-- The Theorist and theorist-critic default to these anchors when building or reviewing a theory section.
     Use only references relevant to the project. Do not fall back to econometric theory for chemistry questions. -->

| Topic | Anchor references |
|-------|------------------|
| Quantum mechanics and electronic structure | Szabo & Ostlund, Modern Quantum Chemistry; Hohenberg & Kohn (1964); Kohn & Sham (1965) |
| Excited-state theory and spectroscopy | Runge & Gross (1984); Atkins & Friedman, Molecular Quantum Mechanics |
| Statistical mechanics and molecular dynamics | Frenkel & Smit, Understanding Molecular Simulation; Allen & Tildesley, Computer Simulation of Liquids |
| Quantum dynamics and open systems | Tully (1990); Breuer & Petruccione, The Theory of Open Quantum Systems |
| Electrochemistry and electron transfer | Bard & Faulkner, Electrochemical Methods: Fundamentals and Applications; Marcus electron-transfer theory (select original papers appropriate to the project) |
| Periodic systems and vibrational response | Baroni et al. (2001); Martin, Electronic Structure: Basic Theory and Practical Methods |

---

## Paper Author Team

<!-- Used by the theorist-critic to calibrate respect. If the authors are themselves among the reference
     literature on a topic, the critic avoids lecturing them on their own contributions.
     List author surnames + the topics they are foundational on. -->

| Author | Foundational on |
|--------|----------------|
| [Project-specific author surname] | [Verified area of contribution, if applicable] |

---

## Field-Specific Referee Concerns

<!-- The domain-referee and methods-referee watch for these. -->

- Is the theoretical or computational method appropriate for the physical system and scientific question? Are its assumptions and limitations justified?
- Are relevant numerical parameters converged (basis, cutoff, k-points, time step, sampling, state space, etc.)?
- Are geometries, electronic states, spectra or dynamical results physically meaningful and correctly characterized?
- Are comparisons with experiments, higher-level theory or benchmarks made under compatible conditions?
- Are conclusions robust to reasonable methodological choices, and are uncertainties and limitations reported?
- Can the results be reproduced from documented inputs, software versions and analysis scripts?

---

## Quality Tolerance Thresholds

<!-- Customize for your domain's standards. Used by quality.md.
     These are project-dependent scientific checks, not changes to the existing aggregate quality gates. -->

| Quantity | Tolerance | Rationale |
|----------|-----------|-----------|
| SCF and geometry convergence | Project- and software-specific; document thresholds | Establish numerical convergence and stationary-point quality |
| Energy differences and derived observables | Demonstrate stability to relevant numerical parameters at the accuracy required for the claim | Absolute precision depends on method and observable |
| Frequency / stationary-point checks | No unexplained genuine imaginary modes for a minimum; appropriate unstable mode for a first-order saddle | Distinguish physical instabilities from numerical artifacts |
| Normalization, Hermiticity and conservation laws | Method-dependent numerical tolerance, where applicable | Check physical and mathematical consistency; do not require conservation in driven or dissipative models where it does not apply |
| Sampling and statistical uncertainty | Project-specific uncertainty target and convergence assessment | Account for finite sampling and correlated observations |
| Reproducibility | Agreement within documented numerical or statistical tolerance | Avoid arbitrary universal thresholds across methods and platforms |
