# \# Industrial Automation: Closed-Loop Tank Level Control System

# 

# End-to-end industrial process control \& PLC engineering portfolio built with \*\*Allen-Bradley Micro850 (Connected Components Workbench)\*\* and \*\*Factory I/O\*\*. This repository tracks the incremental design, commissioning, and verification of an automated liquid level control system—from raw analog signal conditioning to closed-loop PID valve control and safety interlocks.

# 

# \---

# 

# \## Project Roadmap \& Architecture

# 

# | Phase | Branch / Release | Engineering Scope | Status |

# | :--- | :--- | :--- | :--- |

# | \*\*Phase 1\*\* | `v1.0-analog-io` (`main`) | \*\*Analog Measurement \& Signal Conditioning:\*\* `0–10 V` Level Transmitter tag mapping (`FLOAT\_IN\_1`) and linear scaling (`0–300 cm`) using `SCALER`. | \*\*Completed\*\* |

# | \*\*Phase 2\*\* | `feat/flow-and-valve-control` | \*\*Actuator Control \& Flow Telemetry:\*\* Scaling Flow Meter (`FLOAT\_IN\_0`) and modulating proportional Fill Valve (`FLOAT\_OUT\_0`). | \*Planned\* |

# | \*\*Phase 3\*\* | `feat/pid-and-interlocks` | \*\*Closed-Loop PID \& Alarm Management:\*\* Implementing `IPIDCONTROLLER`, setpoint tracking (`FLOAT\_IN\_2`), and High/Low level safety trips. | \*Planned\* |

# 

# \---

# 

# \## Phase 1 Summary: Analog Level Measurement (`01-analog-input-scaling`)

# 

# \### What, Why \& How

# \* \*\*What:\*\* Acquired a simulated `0–10 V` analog level sensor signal from Factory I/O into a Micro850 PLC (`2080-LC50-48QWB-SIM`) and converted it into calibrated engineering units (`0.0–300.0 cm`).

# \* \*\*Why:\*\* Raw voltage telemetry is meaningless to operators and PID blocks without linear scaling and strict `REAL` data-type alignment. Separating sensor conditioning from control logic ensures modular, maintainable PLC code.

# \* \*\*How:\*\* Mapped Factory I/O's `FLOAT\_IN\_1` terminal to a global `REAL` variable in CCW, processed the raw input through a `SCALER` block in Ladder Logic (`Prog1`), and verified linearity across empty, mid, and high tank levels.

# 

# \### Repository Artifacts

# \* \*\*PLC Source Archive:\*\* \[`01-analog-input-scaling/src/Analog\_Lab\_v1.ccwarc`](01-analog-input-scaling/src/Analog\_Lab\_v1.ccwarc)

# \* \*\*Factory I/O Scene:\*\* \[`01-analog-input-scaling/src/Level\_Control\_v1.factoryio`](01-analog-input-scaling/src/Level\_Control\_v1.factoryio)

# \* \*\*Human-Readable Ladder Logic (PDF):\*\* \[`01-analog-input-scaling/docs/Prog1\_Ladder\_Logic.pdf`](01-analog-input-scaling/docs/Prog1\_Ladder\_Logic.pdf)

# \* \*\*Commissioning \& Troubleshooting Report:\*\* \[`01-analog-input-scaling/docs/Commissioning\_Log.md`](01-analog-input-scaling/docs/Commissioning\_Log.md)

# 

# \---

# 

# \## ECSA Competency Outcomes Fulfilled

# 

# This project is structured to demonstrate engineering competency aligned with the \*\*Engineering Council of South Africa (ECSA)\*\* registration standards:

# 

# | ECSA Outcome | Evidence Demonstrated in Phase 1 |

# | :--- | :--- |

# | \*\*Outcome 1: Define, investigate and analyse engineering problems\*\* | Analysed signal conversion requirements (`0–10 V` to `0–300 cm`) in a virtualized PLC environment and systematically diagnosed OneDrive build locks, keyswitch (`REM`) states, and Ethernet/IP driver binding issues during commissioning. |

# | \*\*Outcome 2: Design or develop solutions to engineering problems\*\* | Designed a decoupled tag-based I/O architecture (`FLOAT\_IN\_1` as `REAL`) and implemented linear scaling (`SCALER`) in IEC 61131-3 Ladder Logic (`Prog1`). |

# | \*\*Outcome 6: Communicate clearly with others in the course of engineering activities\*\* | Authored structured technical documentation, I/O mapping matrices, exported PDF ladder diagrams, and a formal commissioning verification log suitable for peer and management review. |

# 

# \---

# 

# \## How to Run This Project Locally

# 1\. Open `01-analog-input-scaling/src/Analog\_Lab\_v1.ccwarc` in \*\*Connected Components Workbench (v12+)\*\* via \*\*File > Import Project\*\*.

# 2\. Launch the \*\*Micro800 Simulator\*\*, switch its mode to \*\*`REM`\*\*, and download the project to the virtual `2080-LC50-48QWB-SIM` controller (`Remote Run`).

# 3\. Open `01-analog-input-scaling/src/Level\_Control\_v1.factoryio` in \*\*Factory I/O\*\*, press \*\*`F4` (Drivers)\*\*, verify the host IP matches your simulator, and click \*\*Connect\*\*.

# 4\. Press \*\*Play\*\* in Factory I/O and modulate the `Fill valve` to observe live scaling in CCW's `Tank\_Level\_cm` tag.

