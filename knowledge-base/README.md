# LLC Knowledge Base

A self-contained knowledge base for LLC resonant converters in 400 V-class data-center and server PSU stages.

**Live:** https://warayutmachima007-hash.github.io/llc-deadtime-zvs/knowledge-base/

| Path | Contents |
|---|---|
| `index.html` | Fundamentals, Vcr deep dive (calculation methods, state-plane method, mind map, video), design procedure with a worked 390 V → 12 V, 300 W example, formula sheet, troubleshooting playbooks, glossary |
| `lab/` | LLC Vcr Lab: live time-domain simulator with state plane, waveforms (incl. v_Lr), live half/full-bridge schematic and eight experiments |
| `graph/` | LLC Knowledge Graph: 46 concepts, ~80 cause-and-effect links, guided learning paths (D3 from cdnjs) |
| `why-vcr-matters.mp4` | 85 s explainer built from simulation output |

Simulation results come from an ideal, lossless time-domain model (no Coss, ideal rectifier). Confirm real designs with full simulation and bench measurement.
