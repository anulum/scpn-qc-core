<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-CORE — repository foundation
-->

<p align="center">
  <img src="docs/assets/scpn_qc_core_header.png" width="1280" alt="SCPN QC Core — a weighted oscillator graph maps through matrix and frequency inputs to an ordered Hamiltonian">
</p>

# SCPN QC Core

[![Repository correctness](https://github.com/anulum/scpn-qc-core/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-qc-core/actions/workflows/ci.yml)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/anulum)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-anulum-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/anulum)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24981602.svg)](https://doi.org/10.5281/zenodo.24981602)

SCPN QC Core is being built as the shared foundation of the SCPN quantum computing repositories: the generic construction of a Kuramoto–XY Hamiltonian from explicit couplings and frequencies, and the runtime primitives every other member uses. It covers:

- memory and compile budgets and the reservations made against them;
- runtime configuration, logging, paths and physical constants;
- explicit numerical inputs: coupling matrices and natural frequencies with their units and ordering;
- the generic Hamiltonian builder, free of any research-specific constants or adapters.

SCPN QC Core is part of the **SCPN Quantum Computing Systems** group (SCPN-QUANTUM-COMPUTING-SYSTEMS). The [group and project map](https://github.com/anulum/scpn-quantum-control/blob/main/docs/ecosystem.md) shows the group's repositories, their dependencies and where this repository sits.

**What this checkout holds:** repository validation tooling and documentation only. Full foundation qualification is in progress.

There is no build or reserve command, no registered record format, and no constructed Hamiltonian, budget or reservation.

**What does not exist yet:**

- a Hamiltonian builder or its CI;
- a budget or reservation record;
- a runtime configuration record;
- a registered record schema;
- any source moved from SCPN Quantum Control.

## Boundary

**What this project owns:**

| Record | Scope |
|---|---|
| Resource budget | The memory and compile limits a computation may use, with their units |
| Reservation | One claim against a budget, its holder and its release, including after cancellation |
| Runtime configuration | Configuration, logging and path settings with their source and defaults |
| Coupling input | An explicit coupling matrix and natural-frequency vector with units and ordering |
| Hamiltonian | The generic Kuramoto–XY Hamiltonian built from a coupling input, as ordered Pauli terms and as a sparse matrix |

**Static imports:** only SCPN QC Contracts, for the shared record contracts. A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.

**Records read without importing their code:**

| Source | Records consumed |
|---|---|
| SCPN Quantum Control releases | the existing Hamiltonian output and runtime primitives at a pinned release, by digest, for parity checks |

**Downstream:** every other member of the group imports it; the group's tool repositories read its published records only.

**Explicit non-claims and operating boundaries:**

- The Hamiltonian builder is generic: research-specific constants and adapters register through entry points that SCPN QC Research owns.
- This project never imports SCPN QC Research or any member that depends on it.
- A reservation above its budget, an invalid unit or a forbidden import is refused, never adjusted.
- Source moves here from SCPN Quantum Control only through a reviewed, history-preserving extraction with a written rollback plan.

## Current tooling

Repository controls inspect:

- metadata and source attribution;
- workflows and dependency alignment;
- native documentation and repository inventory;
- preflight orchestration.

Metadata declares architecture-only maturity with empty implemented domain capability and claim inventories.

- Use the exact environment in [Contributing](CONTRIBUTING.md).
- Full CI and preflight belong in CI or in an explicitly admitted pre-push environment.
- See [Validation](VALIDATION.md) for the maintained validation scope.

## Intended evidence

Every Hamiltonian will be checked term by term and as a sparse matrix against an independent reference and against the output of SCPN Quantum Control at a pinned release, and every reservation will be shown to be released after cancellation.

None of the planned record schemas is registered or qualified by this foundation.

## Documentation and support

Read [Architecture](ARCHITECTURE.md), [support](SUPPORT.md), [security reporting](SECURITY.md) and [citation metadata](CITATION.cff).

Every release's source archive is deposited on Zenodo under the concept DOI [10.5281/zenodo.24981602](https://doi.org/10.5281/zenodo.24981602), which resolves to the newest version.

**Not claimed:**

- a hosted service or a released package;
- a public CI status;
- a constructed Hamiltonian, a budget or a reservation.

## Licence

Source is licensed under [AGPL-3.0-or-later](LICENSE). A commercial licence is available through the contact in [NOTICE](NOTICE.md).

<p align="center">
  <a href="https://www.anulum.li">
    <img src="docs/assets/protoscience_logo.png" height="44" alt="PROTOSCIENCE">
  </a>
  <br><br>
  <a href="https://www.anulum.li">
    <img src="docs/assets/brand/anulum_aaa_transparent.png" height="70" alt="ANULUM">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.anulum.li">
    <img src="docs/assets/fortis_studio_logo.jpg" height="70" alt="Fortis Studio">
  </a>
  <br>
  <em>Developed by <a href="https://www.anulum.li">ANULUM</a> / Fortis Studio under PROTOSCIENCE</em>
</p>

## Text and data mining reservation

The rightsholder, Miroslav Šotek (ANULUM), expressly reserves the use of the
works in this repository for text and data mining, including the collection of
this content for, and its use in, training, fine-tuning or evaluating machine
learning and artificial intelligence models, in accordance with Article 4(3) of
Directive (EU) 2019/790 and the national provisions transposing it.

No permission for such use has been granted beyond what the licence in
`LICENSE` grants. This reservation does not change that licence: uses the
licence permits remain permitted on its terms, including its attribution and
share-alike conditions.

Reservation made on 2026-12-02. Requests for permission: contact the
rightsholder through the contact listed in this repository.
