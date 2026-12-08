<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-CORE — repository foundation
-->

# Architecture

## Current executable surface

The checkout contains:

- repository validation tooling;
- dedicated tests;
- workflow definitions;
- native documentation.

No domain component of SCPN QC Core is implemented yet. The metadata keeps domain capabilities, claims and qualified record formats empty.

## Intended data flow

1. **Configure.** Runtime configuration, paths and constants are read with their source and defaults.
2. **Reserve.** A computation reserves memory and compile budget; a reservation above the budget is refused.
3. **Build.** The generic Hamiltonian is built from an explicit coupling input with ordered terms and units.
4. **Release.** Every reservation is released, including after cancellation or failure.

## Ownership

**This project owns** the planned SCPN QC Core records and their boundary rules.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| shared record contracts | SCPN QC Contracts |
| dynamics and solvers | SCPN QC Sim |
| research-specific constants and adapters | SCPN QC Research |
| execution on quantum hardware | SCPN QC HAL |

## Interpretation

- **Explicit inputs.** A Hamiltonian is defined by its coupling input alone; nothing is read from hidden defaults.
- **Order is part of the result.** Term order, qubit order and the sparse index layout are recorded with every output.

Read [the documentation architecture](docs/ARCHITECTURE.md) for the planned records, domain rules and schema identifiers.
