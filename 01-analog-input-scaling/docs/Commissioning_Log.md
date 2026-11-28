# \# Phase 1: Technical Commissioning \& Verification Log

# 

# \*\*System:\*\* Tank Level Measurement \& Analog Signal Conditioning  

# \*\*Controller:\*\* Allen-Bradley Micro850 Simulator (`2080-LC50-48QWB-SIM`, Firmware v12)  

# \*\*IDE / Simulation:\*\* Connected Components Workbench (CCW) + Factory I/O (`Level Control` Scene)  

# \*\*Date:\*\* November 2026  

# 

# \---

# 

# \## 1. Engineering Objective ("What" \& "Why")

# Industrial process controllers receive raw electrical signals (such as `0–10 V` or `4–20 mA`) from field instruments. Before implementing closed-loop control (PID) or safety interlocks, raw telemetry must be conditioned into physical engineering units so operators and control algorithms work with accurate process values.

# 

# \* \*\*Why Tag-Based Mapping (`REAL`) Instead of Hardware I/O (`\_IO\_EM`):\*\* Factory I/O communicates directly with the Micro850 controller memory over Ethernet/IP using symbolic global tags. Leaving physical addresses unassigned decouples simulation telemetry from hardware slot dependencies.

# \* \*\*Why Linear Scaling (`SCALER`):\*\* The virtual ultrasonic/capacitance level transmitter outputs `0.0–10.0 V` proportional to a `0.0–300.0 cm` tank height. Using CCW's `SCALER` function block isolates sensor calibration parameters (`InMin`/`InMax`) from downstream control logic.

# 

# \---

# 

# \## 2. I/O \& Tag Architecture ("How")

# 

# | Factory I/O Terminal | Field Device | CCW Global Tag | Data Type | Raw Range | Scaled Tag | Engineering Units |

# | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

# | `FLOAT\_IN\_0` | Flow Meter \*(Reserved)\* | `FLOAT\_IN\_0` \*(Phase 2)\* | `REAL` | `0.0 – 10.0 V` | — | `L/min` |

# | `FLOAT\_IN\_1` | Level Meter | `FLOAT\_IN\_1` | `REAL` | `0.0 – 10.0 V` | `Tank\_Level\_cm` | `0.0 – 300.0 cm` |

# | `FLOAT\_IN\_2` | Setpoint Potentiometer \*(Reserved)\* | `FLOAT\_IN\_2` \*(Phase 2)\* | `REAL` | `0.0 – 10.0 V` | — | `cm` |

# 

# \### Linear Scaling Formula Implemented (`SCALER\_1`)

# $$\\text{Tank\\\_Level\\\_cm} = \\left( \\frac{\\text{FLOAT\\\_IN\\\_1} - 0.0}{10.0 - 0.0} \\right) \\times (300.0 - 0.0) + 0.0$$

# 

# \---

# 

# \## 3. Verification \& Linearity Test Results

# During commissioning, the `Fill Valve` was manually modulated in Factory I/O with the `Discharge Valve` closed (`0.0 V`) to verify linearity across the sensor's operating span:

# 

# | Test Point | Tank Condition | Raw Input (`FLOAT\_IN\_1`) | Expected Level (`cm`) | Actual CCW `Tank\_Level\_cm` | Status |

# | :--- | :--- | :--- | :--- | :--- | :--- |

# | \*\*TP-01\*\* | Empty Tank (0%) | `0.00 V` | `0.0 cm` | `0.0 cm` | \*\*PASS\*\* |

# | \*\*TP-02\*\* | Low-Mid Level (\~30%) | `3.00 V` | `90.0 cm` | `90.0 cm` | \*\*PASS\*\* |

# | \*\*TP-03\*\* | Mid Level (50%) | `5.00 V` | `150.0 cm` | `150.0 cm` | \*\*PASS\*\* |

# | \*\*TP-04\*\* | High Level (\~90%) | `9.00 V` | `270.0 cm` | `270.0 cm` | \*\*PASS\*\* |

# 

# \---

# 

# \## 4. Commissioning Issues Resolved (Diagnostics Log)

# 1\. \*\*Windows OneDrive Build Lock (`CCWPreCompileTask` failure):\*\* Resolved file-locking conflicts during compilation by relocating the CCW project workspace from a cloud-synced directory to a dedicated local path (`C:\\CCW\_Projects`).

# 2\. \*\*Controller Mode State (`RUN` vs. `REM`):\*\* Switched the virtual Micro850 keyswitch from hard `RUN` to `REM` (Remote) mode to allow CCW to transition the controller into Program mode for project download and back to `Remote Run`.

# 3\. \*\*Ethernet/IP Driver Binding:\*\* Synchronized the Factory I/O Micro800 driver host (`127.0.0.1`) and RSLinx Classic Ethernet station mapping so live telemetry updated smoothly without packet drops.

