# Research artifacts for SI-HCPN runtime assurance

Companion evidence inventory for **Hierarchical Colored Petri Nets for Runtime Assurance of Intelligent Supervisory Control** (Systems Engineering manuscript).

**Publication status (21 December 2026):** The documentation in this GitHub folder identifies three curated archives, but the large source ZIP packages, trained models, datasets and execution CSV files have **not yet been transferred to this repository**. Do not cite this documentation alone as a publicly deposited dataset or complete reproduction package.

| Evidence family | Scope | Status |
| --- | --- | --- |
| [Random Forest](random-forest/README.md) | Frozen 12-minute synthetic dataset, RF model and chronological holdout predictions | Offline metrics match the manuscript; binary files pending upload |
| [Action-Value](action-value/README.md) | Terminal action-value model, fitting history and offline policy evaluations | **Candidate experimental archive only**: evaluation protocol does not yet match the manuscript; binary files pending upload |
| [Runtime evidence](runtime-evidence/README.md) | Terminal E3, RF1 and R3 run histories | Archived run/accounting witnesses match reported terminal quantities; CSV files pending upload |

The available evidence supports scoped RF qualification and SI-HCPN execution/accounting analysis, subject to provenance and trace-admission checks. It does **not** establish electrical/electrochemical feasibility, full system re-execution, or cross-controller performance ranking. Missing or unsupported indicators remain **N/A**, never zero.

Once binary files have been uploaded, update each component README with the exact relative file paths, release tag, verified SHA-256 values and permanent release links.

The [interactive Observatory](https://nmessaoudi-icosi.github.io/CAI/) is an inspection interface; its demonstration data are **not** experimental evidence for the manuscript.
