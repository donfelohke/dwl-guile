# dwl-guile

**A Guile-configurable fork of the dwl dynamic tiling Wayland compositor.**

This project explores programmable compositor configuration by integrating GNU Guile Scheme and a REPL with dwl. It is a supporting WARENA systems-engineering repository—not a desktop distribution, commercial service or claim of general wlroots compatibility.

**Maintainer:** Don Feloh · [@donfelohke](https://github.com/donfelohke)

## Project scope

The repository contains a compositor implementation based on dwl and related upstream components. Its build and runtime behavior depend on the exact source revision, compiler, wlroots, Wayland protocols, Guile and system environment.

Do not infer production readiness, session stability or compatibility from a successful compile alone.

## Build and inspect

The checked-in Makefile uses pkg-config and wayland-scanner. The package modules include wlroots, wayland-server, wayland-client, xkbcommon, libinput, guile-3.0 and pixman-1.

A build environment also needs a C compiler, GNU Make, pkg-config, Wayland protocol data and wayland-scanner. Optional XWayland support is disabled in the checked-in config.mk; enabling it changes the dependency set.

Inspect the configuration and source revision before building:

```sh
make
```

The default make target builds dwl; it does not install it. The Makefile does not currently define a test target. Review the install target and destination before use.

## Validation record

A meaningful build/runtime report records:

- commit SHA and local patches;
- distribution, kernel and architecture;
- compiler, wlroots, Wayland, Guile and protocol versions;
- exact commands and complete output;
- compositor launch, session, input, output and keybinding results;
- REPL behavior, known limitations and recovery procedure.

Keep compile, launch, session and functional validation as separate outcomes.

## Upstream and licensing

Preserve upstream licences, copyright notices and attribution. This repository is derived from dwl and related components; it is not a claim of ownership over upstream work. Record the exact upstream base and local delta before asserting compatibility or a clean rebase. Do not replace mixed component licence terms with an assumed repository-wide licence.

See [asset and documentation provenance](docs/ASSET-AND-DOCUMENTATION-PROVENANCE-2026-11-24.md), the [documentation index](docs/README.md) and the [FELOH Corpus software-freedom decision](https://github.com/donfelohke/feloh-corpus/blob/main/docs/decisions/DEC-2026-11-29-002-GPL-SOFTWARE-FREEDOM-GOVERNANCE.md).

## Related work

- [WARENA](https://github.com/donfelohke/WARENA) — systems-engineering policy and infrastructure context.
- [home-service-dwl-guile](https://github.com/donfelohke/home-service-dwl-guile) — separate GNU Guix Home integration.
- [FELOH Corpus](https://github.com/donfelohke/feloh-corpus) — shared governance and provenance.

**ONLY NAKEBUSEN TRANSACTS.** This repository is not a checkout or booking interface.

---

**WARENA · CAPABILITY · GRIT**  
**Freedom Is a System.**
