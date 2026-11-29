# BLUEJAMMER-BLUETOOTH-DISRUPTOR

![2.4 GHz wireless systems educational banner](assets/project-banner.svg)

> **Educational documentation only — not a construction or operating guide.**

This repository discusses the ESP32, nRF24L01 family radio modules, and general concepts around the 2.4 GHz wireless environment. Its purpose is to support learning about embedded systems, RF fundamentals, wireless coexistence, and responsible security research.

**This repository does not provide instructions for building, wiring, programming, or operating a wireless jammer.** Do not use equipment or software to block, degrade, or disrupt communications.

## Table of contents

- [Project goals](#project-goals)
- [Visual gallery](#visual-gallery)
- [Documentation](#documentation)
- [Technologies discussed](#technologies-discussed)
- [Safe ways to learn](#safe-ways-to-learn)
- [Repository structure](#repository-structure)
- [Legal and safety](#legal-and-safety)
- [Contributing](#contributing)
- [Version history](#version-history)
- [Disclaimer](#disclaimer)

## Project goals

- Introduce the embedded hardware families named in the project.
- Explain basic 2.4 GHz RF and wireless coexistence concepts.
- Present a non-operational conceptual architecture.
- Encourage receive-only observation and software simulation for practical learning.
- Highlight legal, safety, and responsible-research considerations.

## Visual gallery

These visuals are conceptual illustrations for documentation. They are not photographs of a working device, a verified component bill of materials, or a guide to assembly or operation.

### Non-operational project concept

![Abstract sealed enclosure concept with no functional details](assets/project-concept.svg)

### Hardware families — conceptual view

![Separate abstract illustrations representing a generic microcontroller board and radio module, without wiring or pin details](assets/hardware-concepts.svg)

*The hardware-family illustration is intentionally schematic and non-operational. It does not show connections, component placement, antenna configuration, or functional details.*

### Submitted photo documentation

A 12-page set of hardware photographs was reviewed for documentation suitability. The set includes circuit-board views, detached accessories, and close-up photographs. Detailed hardware photographs are not reproduced in this public gallery because they may expose construction-relevant board and antenna details. The conceptual illustrations above are used instead.

## Documentation

| Document | Description |
|---|---|
| [Hardware Overview](docs/HARDWARE_OVERVIEW.md) | Educational descriptions of the ESP32 and nRF24L01 families. |
| [RF Basics](docs/RF_BASICS.md) | Frequency, the 2.4 GHz band, interference, and coexistence concepts. |
| [Conceptual Architecture](docs/ARCHITECTURE.md) | A high-level, non-operational view of the learning topics. |
| [Glossary](docs/GLOSSARY.md) | Definitions of common RF and embedded-systems terms. |
| [Legal and Safety Notice](SAFETY.md) | Safety boundaries and regulatory considerations. |

## Technologies discussed

### ESP32

A family of microcontrollers used in embedded and IoT projects. Capabilities vary by chip and development board.

### nRF24L01

A 2.4 GHz transceiver family used in low-power embedded wireless applications. This repository discusses it only at a conceptual level.

These descriptions are educational context, not a validated parts list or a recommendation to assemble a jammer.

## Safe ways to learn

- Study RF fundamentals and wireless protocol documentation.
- Use receive-only tools to observe your own devices and environment where lawful.
- Use software simulations to explore packet behavior without transmitting.
- Practice embedded development with benign sensor, telemetry, or device-monitoring projects.

## Repository structure

```text
.
├── assets/
│   ├── hardware-concepts.svg
│   ├── project-banner.svg
│   └── project-concept.svg
├── docs/
│   ├── ARCHITECTURE.md
│   ├── GLOSSARY.md
│   ├── HARDWARE_OVERVIEW.md
│   └── RF_BASICS.md
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── documentation.yml
│   │   └── safe_learning_resource.yml
│   └── pull_request_template.md
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── README.md
├── SAFETY.md
└── SECURITY.md
```

## Legal and safety

Intentional radio interference can affect devices and people beyond the immediate area, including services that are important for safety. Radio-spectrum use is regulated and requirements differ by jurisdiction.

In India, consult current guidance from the Department of Telecommunications (DoT) and the Wireless Planning & Coordination (WPC) Wing before undertaking any RF activity. Do not assume that an educational or security-testing purpose makes unauthorized interference lawful.

Read [SAFETY.md](SAFETY.md) before using this repository. This information is not legal advice.

## Contributing

Contributions that improve explanations, accessibility, citations, receive-only learning resources, or safety documentation are welcome.

Please read:
- [Contributing Guidelines](CONTRIBUTING.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Security Policy](SECURITY.md)

Issue and pull-request templates are provided in the `.github/` directory. Do not submit operational jammer code or build instructions.

## Version history

See [CHANGELOG.md](CHANGELOG.md) for documented project updates.

## Repository scope

This project is limited to high-level explanations, conceptual diagrams, and safety discussion. It intentionally excludes jammer firmware, construction steps, pin-level wiring, schematics, antenna or RF tuning guidance, and transmission/testing procedures.

## Disclaimer

The repository is provided for educational discussion. The authors do not encourage interference with wireless communications. Users are responsible for complying with applicable laws and regulations.
