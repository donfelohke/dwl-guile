# dwl-guile — build, runtime and upstream assurance

**Review date:** 2026-12-03  
**Scope:** C compositor source, Guile integration, protocols, build configuration, patches and upstream provenance.

## Documentation requirements

The README and manual should clearly identify supported platforms, prerequisites, build commands, configuration path, Guile version/API expectations, protocol dependencies, known limitations, runtime status and recovery procedure. Separate upstream behaviour from WARENA-specific changes. Keep man page and README command examples consistent.

## Reproducible build gate

- Record upstream project URL, exact base revision and local patch set.
- Record compiler, libc, wlroots/Wayland, Guile and protocol-generator versions.
- Build from a clean checkout in a documented environment.
- Treat compiler warnings as reviewable evidence; do not hide warnings indiscriminately.
- Validate generated protocol headers and build dependencies.
- Load Scheme modules and evaluate default configuration.
- Test REPL and IPC boundaries with malformed and unavailable inputs.
- Run static analysis and memory/undefined-behaviour checks where supported.
- Exercise compositor startup, shutdown, output changes, input and failure recovery in a suitable nested/test environment.

## Runtime and safety

Do not claim production compositor readiness based only on compilation. Record which display backend, protocol extensions, hardware and session conditions were tested. Document crash behaviour, configuration reload semantics, resource ownership and known limitations.

## Licence and upstream stewardship

Preserve each inherited licence and copyright notice. Document patch provenance and modifications. Do not imply that the repository's top-level licence overrides upstream files with distinct notices.

## Release evidence

Attach commit SHA, environment, exact commands, logs, test results, known failures and reviewer. A passing build proves only the tested build configuration; it does not establish full Wayland compatibility or hardware support.
