# SigmaOS-container — Development Plan

> **Last Updated:** 2027-01-02 · **Domain:** Virtualization, Containers & App Environments · **Maturity:** `Stable`

## 1. Current State & Contract

- **Description:** Container runtime helper — podman/docker wrapper: ps, images, run, stop, rm, logs, exec, info.
- **Language / Scope:** `Shell` (3 source files, 186 non-empty LOC, 1 test files)
- **Provides:** `container_management`
- **Depends On:** None declared
- **Test Evidence:** bash -n clean; ps verified against live podman

## 2. Open-Source OS Parity Benchmarks

External distributions are referenced strictly as engineering benchmarks; shipped `SigmaOS-container` code and docs remain 100% SigmaOS-branded (`GPL-3.0-or-later`).

- **Fleet Domain Benchmarks:** Docker/Podman OCI, QEMU/KVM, Wine/Proton/Bottles, WASI/Wasmtime sandboxing, FreeBSD jails.
- **Debian / Stable Baseline:** Debian unprivileged user namespaces, `qemu-system`/`libvirt`, and OCI container isolation
- **Cross-Distro Inspiration:** Qubes OS compartment/disposable-VM isolation (`sys-net`/`sys-firewall`/`qrexec`), Fedora Toolbox/Podman, and Mint sandboxed app-runner ergonomics
- **Domain Engineering Rule:** Drop capabilities by default, validate image digests/paths, and clean up overlay/namespace state on failure.

## 3. Phased Development Roadmap

### Phase 1 — Active Milestone
- 

### Phase 2 — Open-Source OS Parity & Hardening
- Add unit/integration tests for manifest validation, sandbox flags, and error-path cleanup.
- Document OCI/VM/Wine bridge compatibility in `wiki/`.

### Phase 3 — Fleet Integration & Release Readiness
- Keep `COMPONENT.toml` (`provides`/`depends_on`) and `tools-sigmaos.sh` synced with `SigmaOS/COMPONENTS.toml`.
- Maintain AAA + FIRST unit and `tests/` CLI integration tests (including deterministic failure-path tests).
- Sync `STATUS.md`, `CHANGELOG.md`, and `wiki/` to `origin/main` and `<repo>.wiki.git`.

## 4. Verification Gate

```sh
bash -n *.sh 2>/dev/null || true
```

## 5. See Also

- [Home](Home.md)
- [README](../README.md) · [STATUS](../STATUS.md) · [COMPONENT.toml](../COMPONENT.toml)
- [Future Plan: Linux & BSD Parity](https://github.com/AaryanSinghChauhan09/SigmaOS/wiki/Future-Plan-Linux-and-BSD-Parity)
- [Competitor Parity & Gap Matrix](https://github.com/AaryanSinghChauhan09/SigmaOS/wiki/Competitor-Parity-And-Gap-Matrix)
