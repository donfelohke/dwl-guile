# dwl-guile

A Guile-configurable fork of the dwl dynamic tiling Wayland compositor, integrating GNU Guile and a REPL for programmable configuration.

**Maintainer:** Felix Lwova · Don Feloh · [@donfelohke](https://github.com/donfelohke)  
**Ecosystem role:** Supporting WARENA engineering project — not a separate brand or commercial service.

## Project scope

This repository explores a Scheme-programmable compositor built on dwl and libguile. It is a supporting systems-engineering project within WARENA's GNU/Linux and reproducible-computing work.

The project is not a standalone desktop distribution, a supported production desktop release or a promise of compatibility with every wlroots/Wayland stack. Verify the exact source revision and dependency versions on the target system.

## Build

The checked-in Makefile uses `pkg-config` and `wayland-scanner`. The current package modules include:

- `wlroots`
- `wayland-server` and `wayland-client`
- `xkbcommon`
- `libinput`
- `guile-3.0`
- `pixman-1`

A build environment also needs a C compiler, GNU Make, `pkg-config`, Wayland protocols data and `wayland-scanner`. Optional XWayland support is disabled in the checked-in `config.mk`; enabling it changes the dependency set.

Inspect the configuration and source revision before building:

```sh
make
```

The default target builds `dwl`. The Makefile does not currently define a test target. A successful compile therefore does not establish a working compositor session, runtime stability, input/display compatibility or a validated Guile REPL workflow.

The Makefile's `install` target renames the built binary before installing it under the configured prefix. Review the target and destination before installation; the command above does not install.

## Validation record

For each build or runtime report, record:

- commit SHA and any local patches;
- distribution, kernel and architecture;
- compiler, wlroots, Wayland, Guile and protocol versions;
- exact build command and complete output;
- compositor launch/session outcome;
- input, output, keybinding and REPL tests;
- known limitations and recovery procedure.

Do not report a build or runtime result without the environment and evidence that produced it.

## Upstream and provenance

This repository derives from dwl and related upstream components. Preserve their licences, copyright notices and attribution. Treat this repository as a fork/configuration effort, not as ownership of upstream work. Record the exact upstream base and local delta in the provenance documentation before describing compatibility or claiming a clean rebase.

See [asset and documentation provenance](docs/ASSET-AND-DOCUMENTATION-PROVENANCE-2026-11-24.md).

## WARENA relationship

- [WARENA](https://github.com/donfelohke/WARENA) owns the CAPABILITY systems-engineering context and technical policy.
- [home-service-dwl-guile](https://github.com/donfelohke/home-service-dwl-guile) provides a separate GNU Guix Home integration.
- [FELOH Corpus](https://github.com/donfelohke/feloh-corpus) governs shared identity, evidence and provenance.

WARENA is libre-first, local-first and human-controlled. GNU is foundational but not an exclusive technology boundary. **Freedom Is a System.**

**ONLY NAKEBUSEN TRANSACTS.** This repository is not a commercial checkout or booking interface.

## Documentation and contribution

- [Documentation index](docs/README.md).
- [GNU Guix Home integration](https://github.com/donfelohke/home-service-dwl-guile).

Preserve upstream history and document each material local change. Prefer a small, reviewable patch over a wholesale replacement of upstream code.

## Canonical alignment · 27 November 2026

See [dwl-guile ecosystem alignment](doc/ECOSYSTEM-ALIGNMENT-2026-11-24.md) for the dated cross-project definitions, evidence boundaries and repository-specific responsibilities.


## Software freedom and licence provenance

The ecosystem's binding software-freedom baseline is recorded in the [FELOH Corpus Software Freedom and GPL Governance Decision](https://github.com/donfelohke/feloh-corpus/blob/main/docs/decisions/DEC-2026-11-29-002-GPL-SOFTWARE-FREEDOM-GOVERNANCE.md). This project must preserve its upstream licence notices, imported component licences and local modification provenance. Do not replace the mixed upstream licence files or assume that the repository-level licence overrides component-level terms. See the decision for compatibility and release checks.


## Beauty × Movement ecosystem architecture · 2 December 2026

- [Canonical Beauty × Movement — Ecosystem Architecture](https://github.com/donfelohke/feloh-corpus/blob/main/docs/BEAUTY-MOVEMENT-ECOSYSTEM-ARCHITECTURE-2026-12-02.md) — shared domain matrix, practice responsibilities, research and business boundaries, content/events, governance and R&D roadmap.

## Portfolio-wide quality and navigation

Use the [FELOH GitHub Portfolio — Experience, Documentation and Assurance Standard](https://github.com/donfelohke/feloh-corpus/blob/main/docs/FELOH-GITHUB-PORTFOLIO-QUALITY-AND-ASSURANCE-STANDARD-2026-12-02.md) for shared requirements covering navigation, design, copy, accessibility, working interactions, links, engagement, security and evidence-based release claims. This standard complements this repository's specialist README and documentation; it does not override the owning project's technical or commercial authority.

## Project-specific quality and assurance

- [Quality, documentation and release assurance review](docs/QUALITY-AND-ASSURANCE-2026-12-03.md) — current project-specific standards, priorities and evidence required for trustworthy publication or release.

## Portfolio technology and tooling · 6 December 2026

See the [FELOH Technology & Tooling Execution Register](https://github.com/donfelohke/feloh-corpus/blob/main/docs/FELOH-TECHNOLOGY-AND-TOOLING-EXECUTION-REGISTER-2026-12-06.md) for the cross-pursuit capability map, technology candidates, repository ownership, adoption gates and evidence requirements. This register does not override this repository's domain-specific source of truth.
