# LEO

Code for our LEO satellite systems papers. Each repository below is in the [GTkernel](https://github.com/GTkernel) organization.

| Repository | Paper | Venue |
|---|---|---|
| [krios](https://github.com/GTkernel/krios), [krios-emulator](https://github.com/GTkernel/krios-emulator) | Krios: Scheduling Abstractions and Mechanisms for Enabling a LEO Compute Cloud | SoCC 2024 (Best Paper) |
| [COMET](https://github.com/GTkernel/COMET) | Toward Trainable AI Agents for Satellite Operations | SmallSat 2026 |
| [augur](https://github.com/GTkernel/augur) | An Adaptive Telemetry Probe for Resource-Constrained Spacecraft Using F Prime | AIAA SciTech 2027 |

## Krios

Vaibhav Bhosale, Ada Gavrilovska, Ketan Bhardwaj. ACM Symposium on Cloud Computing (SoCC), 2024. **Best Paper Award.**
[DOI](https://doi.org/10.1145/3698038.3698566)

A satellite in LEO is visible from a given spot on the ground for only a few minutes, so an application running on one satellite soon loses its users. Earlier work avoids this by running a copy on every satellite. By our estimate, continuous coverage of one location takes at least 475 copies.

Krios lets an application name a geographic region, called a LEO zone, where it needs to be reachable. A zone is a center and a radius of up to 100 km, given as two labels on the pod. Krios modifies the Kubernetes scheduler to place the application on a satellite over that zone, preferring the one that will stay overhead longest. A controller uses SGP4 orbit predictions to start the next instance on the next satellite just before the current one leaves.

In our experiments Krios kept applications reachable with about one instance at a time instead of 475, at the same latency. It also handed over about 6x less often than Starlink's 15-second schedule.

`krios-emulator` is the testbed used in the paper. Six VMs stand in for about 300 Starlink satellites over a 100-minute run. The emulator relabels the VMs as satellites move and sets link latencies with `tc`.

## COMET

Haley Calderon, Vaibhav Bhosale, Ketan Bhardwaj, Ada Gavrilovska. Small Satellite Conference (SmallSat), 2026.
[Paper](https://digitalcommons.usu.edu/smallsat/2026/all2026/179)

University and small-operator missions have few people watching telemetry, and one missed anomaly can end a mission. COMET is a ground-side tool that helps such a team find and explain anomalies.

An LSTM autoencoder, trained on the mission's own telemetry, flags windows it cannot reconstruct well. For each flagged window, a local language model reads the relevant parts of the mission's documentation, such as telemetry dictionaries and anomaly response guides, and drafts an explanation for an operator to review. COMET only advises the operator and never sends commands. Each output links back to the telemetry and documents it came from.

On the CATS benchmark of simulated telemetry, the detector caught 185 of 200 labeled anomalies, with many false alarms (precision 0.27). We tested the diagnosis step on only one example so far.

## Augur

Atilla Saadat, Vaibhav Bhosale, Ketan Bhardwaj, Ada Gavrilovska. AIAA SciTech Forum, 2027.
To appear in January 2027. Please reach out for early access to the paper.

Diagnosing a fault onboard needs detailed statistics of the telemetry around it, but computing them all the time wastes processor time on a small flight computer. Augur is an F Prime component that computes detailed statistics only when needed.

Augur has four levels of detail and measures its own processor time. Between faults, it lowers its level to stay within a processor budget. When a limit check or a fault detector fires, it raises only the affected group of channels to full detail. It also saves a summary of that group's telemetry from before the fault. Limit checks and detectors run on every sample at every level, so a lower level never hides a fault.

We replayed telemetry from the ESA Anomaly Detection Benchmark on a PYNQ Z2 board, which has the same processor as the Xiphos Q7S CubeSat flight computer. Augur used 55% less processor time than computing everything all the time. Raising only the affected group brought the saving to 66%. Requiring two alarms in a row before raising the level brought it to 85%, but fewer real faults were then escalated. The repo includes eight published detectors that can be plugged into Augur.
