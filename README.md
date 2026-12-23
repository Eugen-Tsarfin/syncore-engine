# syncore-engine
SynCore: Dynamic idiomatic graph engine for synergic human–AI co-thinking and Context Rot suppression.
**SynCore** is a neuro-symbolic dialogue telemetry and co-thinking engine designed to suppress **Context Rot** and protect human creative agency in long-horizon human–AI sessions.

Instead of relying on subjective semantic parsing, SynCore constructs a dynamic directed graph of idiomatic expressions, filters out conversational noise ("trash sinks" and "foothills"), protects critical cross-domain bridges ("passes"), and measures the dialogue's transition from a fragmented list of theses into a cohesive synergic system.

 **Paper:** E. L. Tsarfin (2026). *SynCore: Synergic Optimization of Human–AI Dialogue Against Context Rot*.
 
 (Preprint on Zenodo — 10.5281/zenodo.25558863)

Markdown
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25558863.svg)](https://doi.org/10.5281/zenodo.25558863)

---

## Key Features

* **Topological Noise Filtering:** Automatically isolates terminal sinks (\(k_{out} = 0\)) and weak peripheral nodes ("foothills"), reducing informational noise by 25–60%.
* **Control & Bridge Detection:** Identifies external initiative impulses via **Liu–Barabási structural controllability** (`drivers`) and protects critical semantic bottlenecks via **Tarjan articulation points** (`passes`) and **Louvain community detection** (`driver_passes`).
* **Synergetic Telemetry:** Computes real-time Core Density (ρ), Effective Entropy (\(\eta_{\text{eff}}\)), and Integral Synergy (\(\sigma_{\text{total}} = 1 - \eta_{\text{eff}}\)) grounded in **V. B. Vyatkin's Synergetic Information Theory** and **Tsarfin's network complexity method (2017)**.
* **Pilot–Navigator Ergonomics:** Tracks session rhythm, adapts to multi-hour reflection pauses without conversational filler ("anti-flood"), and uses humor/metaphors as a dual trigger for cross-domain entry or fatigue relief.

---

## Repository Structure

```text
syncore-engine/
├── syncore_engine.py       # Standalone Python topological & synergetic analysis engine
├── prompt_pro.md           # System prompt for "Pro" Mode (analytical & research radar)
├── prompt_socrates.md      # System prompt for "Socrates" Mode (cognitive coach & tutor)
├── requirements.txt        # Minimal dependency list (networkx)
├── LICENSE                 # MIT License
└── README.md               # Documentation
