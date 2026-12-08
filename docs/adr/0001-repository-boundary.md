<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-CORE — repository foundation
-->

# Decision: keep generic Hamiltonian construction and runtime primitives in SCPN QC Core

## Context

Every member of the group builds on the same Hamiltonian and runtime primitives. Kept inside SCPN Quantum Control, they pull research-specific constants into every consumer; split across members, they drift. One small foundation with explicit inputs keeps them generic and shared.

## Decision

**What SCPN QC Core owns:**

- resource budget;
- reservation;
- runtime configuration;
- coupling input;
- hamiltonian.

**What it imports:** only SCPN QC Contracts, for the shared record contracts.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| shared record contracts | SCPN QC Contracts |
| dynamics and solvers | SCPN QC Sim |
| research-specific constants and adapters | SCPN QC Research |
| execution on quantum hardware | SCPN QC HAL |

## Consequences

**What can be qualified now:** repository governance and validation tooling, before domain code exists.

**What it cannot qualify:** unimplemented schemas, checks or records.

**Architectural consequences:**

- Research-specific constants move to SCPN QC Research and register through entry points.
- Every member reads one Hamiltonian contract and one budget contract.
- A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.
