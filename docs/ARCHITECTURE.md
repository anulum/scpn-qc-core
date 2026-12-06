<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-CORE — repository foundation
-->

# Repository architecture

## Current executable tooling

**What it contains:** the repository's metadata, source-provenance, workflow, dependency-alignment, documentation, inventory and preflight controls.

**What each control does:** it inspects its fixed, declared local scope.

**What received metadata cannot do:** select another acceptance policy or grant domain authority.

Foundation qualification is in progress.

## Intended domain boundaries

| Record | Responsibility | Required evidence |
| --- | --- | --- |
| Resource budget | Limits for one computation | Memory and compile limits with units |
| Reservation | One claim against a budget | Holder, amount and release, also after cancellation |
| Runtime configuration | How a run is configured | Source and default of every setting |
| Coupling input | What the Hamiltonian is built from | Matrix, frequencies, units and ordering |
| Hamiltonian | The built operator | Ordered Pauli terms, sparse form and an independent reference check |

## Isolation

- **No research imports.** Research-specific code registers through entry points and is never imported here.
- **Bounded resources.** Every computation runs under an explicit budget and releases its reservation.
- **Dependencies.** A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.

## Planned record schemas

- `scpn_qc_core.resource_budget.v1`
- `scpn_qc_core.reservation.v1`
- `scpn_qc_core.runtime_configuration.v1`
- `scpn_qc_core.coupling_input.v1`
- `scpn_qc_core.hamiltonian.v1`

These are planned identifiers. None of them is registered or qualified here.

Read [validation tooling](validation-tooling.md) for the executable repository interfaces.
