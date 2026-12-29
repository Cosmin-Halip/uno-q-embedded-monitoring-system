# UNO Q Embedded Monitoring System

A dual-processor embedded monitoring system developed on the Arduino UNO Q,
exploring communication between an embedded Linux environment and an
STM32 microcontroller.

## Project Status

Under development — v0.1.0

## Objectives

- Implement interprocessor communication using RPC.
- Develop embedded firmware using C and C++.
- Implement monitoring and data processing using Python.
- Measure communication latency and jitter.
- Implement fault detection and recovery mechanisms.
- Automate system testing and validation.
- Develop a real-time monitoring dashboard.

## Hardware

| Component | Specification |
|-----------|---------------|
| Development board | Arduino UNO Q |
| Microprocessor | Qualcomm QRB2210 |
| Microcontroller | STM32U585 |
| MCU architecture | ARM Cortex-M33 |
| MPU architecture | ARM Cortex-A53 |
| RAM | 4 GB LPDDR4X |
| Storage | 32 GB eMMC |

## System Architecture

```mermaid
flowchart TD
    A[Linux Application - Python]
    B[Arduino Bridge - RPC]
    C[STM32 Firmware - C++]
    D[Hardware Peripherals]

    A <--> B
    B <--> C
    C <--> D
```

## Development Roadmap

| Version | Feature | Status |
|---------|---------|--------|
| v0.1.0 | Basic interprocessor communication | In progress |
| v0.2.0 | Command and acknowledgement protocol | Planned |
| v0.3.0 | Timestamped event logging | Planned |
| v0.4.0 | Latency and jitter analysis | Planned |
| v0.5.0 | Heartbeat monitoring | Planned |
| v0.6.0 | Fault detection and recovery | Planned |
| v0.7.0 | Automated testing and data export | Planned |
| v0.8.0 | Real-time web dashboard | Planned |
| v0.9.0 | Stress testing and fault injection | Planned |
| v1.0.0 | Complete system integration | Planned |

## Development Tools

- Arduino App Lab
- Visual Studio Code
- Git
- GitHub Desktop

## Planned Technologies

- C / C++
- Python
- Embedded Linux
- Zephyr RTOS
- Remote Procedure Calls (RPC)
- Bash
- HTML, CSS and JavaScript

## Testing and Validation

Each development milestone will include documented test procedures,
expected behaviour, experimental results and identified limitations.

## License

This project is distributed under the MIT License.