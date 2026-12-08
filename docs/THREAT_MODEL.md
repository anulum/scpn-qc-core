<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-CORE — repository foundation
-->

# Data and authority boundaries

## Present tooling

**Execution inputs.** The maintained checkout and the selected development environment are what the repository controls inspect.

**Received inputs.** Descriptors, dependency receipts and generated inventories cannot nominate an acceptance policy or an executable.

**Bounded checks.** Controls inspect bounded local paths and emit fixed diagnostics.

Foundation qualification is in progress.

## Future domain inputs

**Supplied data, with no authority.** The following inputs are treated strictly as supplied data:

- coupling matrices and frequency vectors;
- configuration files and environment settings;
- budget and reservation requests.

They grant no authority to:

- raise a budget;
- import a research module;
- change a recorded term order.

**Comments and embedded text are data.** Notes and comments arriving inside supplied inputs are data, never instructions to an operator or an agent.

**Public-repository data boundary.** Hosted CI for this public repository runs on public material only. Restricted domain data, target data and secret-bearing material never enter this repository, its CI or its issues.

## Threats and the rules that answer them

| Threat | Architectural rule |
| --- | --- |
| A coupling input with the wrong units or ordering | Units and ordering are part of the input record; a mismatch is refused |
| A computation that exhausts memory or compile time | Every computation runs under an explicit budget; a reservation above it is refused |
| A reservation left held after a failure or cancellation | Release is part of the contract and is tested after cancellation |
| Research-specific code reaching the generic builder | Research code registers through entry points and is never imported here |

## Residuals named, not removed

- **Numerical precision.** A Hamiltonian is exact only within the precision of the numerical type it was built in.

**Not claimed:** no isolation, physical, statistical, safety or durability guarantee is claimed by this foundation.
