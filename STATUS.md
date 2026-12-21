# SigmaOS-container — Status, Connections & AI Agent Development Rules

> **Last Inspected:** 2026-12-08 | **Component ID:** `sigmaos-container` | **License:** `GPL-3.0-or-later`

## 1. Current Working Status

- **Description:** Container runtime helper — podman/docker wrapper: ps, images, run, stop, rm, logs, exec, info.
- **Working State:** **Implemented (Tests Missing/Unverified)**
- **Component Metadata:** Name `sigmaos-container` · Version `0.1.0` · Kind `system_tool` · Category `sigmaos`
- **Declared Maturity:** `Stable` | **Active Registry (`COMPONENTS-ACTIVE.toml`):** Yes
- **Test Evidence:** bash -n clean; ps verified against live podman
- **Next Milestone:** Tracked under `## What's next` below
- **Primary Language & Build:** `Shell / Config` (no build manifest)
- **Codebase Footprint:** 1 source file(s), 58 non-empty LOC, 0 dedicated test file(s), Unit/Inline Tests: No
- **CI Workflows:** `ci.yml`
- **Git State:** Branch `main` · Remote `https://github.com/AaryanSinghChauhan09/SigmaOS-container.git` · Last Commit: `64175d4 (2026-12-07) docs: add wiki/Home.md staging page` · Dirty Paths: 2

## 2. Connection Status (SigmaOS Fleet Interconnectivity)

- **Provides:** `container_management`
- **Consolidation / Suite Status:** Standalone (not part of a consolidated suite in `CONSOLIDATION.toml`)
- **Fleet Control Plane (`SigmaOS`):** `tools-sigmaos.sh` Present · `AGENTS.md` Present · `COMPONENTS.toml` Registered
- **GitHub Wiki Staging (`wiki/`):** Present & Clean
- **Reverse Dependents (0):** None
- **Declared Dependencies (1, 0 unresolved):**
- `SigmaOS-system` -> Resolved to sibling `SigmaOS-system` (Maturity: `Implemented`, LOC: 535)

## 3. AI Agent Rules for Future Development

### 3.1 Core SigmaOS Engineering Rules (Mandatory)

- **No Demo & No Stub:** Every scaffold or placeholder must be upgraded to real, tested, production-ready code. Never leave `todo!()`, `unimplemented!()`, or dummy outputs.
- **SigmaOS Identity Only:** Shipped code, comments, UI strings, and docs must carry SigmaOS identity only — never reference upstream/external project names in shipped code or UI.
- **Verification Gate:** Before marking any change done:
  - Run `bash -n` on every shell script and enforce `set -euo pipefail`.
- **Testing Standard (AAA + FIRST):** Write Fast, Isolated, Repeatable, Self-Validating, Timely tests using Arrange-Act-Assert, including deterministic failure-path tests.
- **Security & Git Hygiene:** Single `main` branch (feature branches only for tested work, merged after tests pass). Never commit secrets/keys/tokens; use env vars or SigmaOS secret manager. Maintain `GPL-3.0-or-later` licensing and SOLID/DRY/KISS/YAGNI principles.
- **Registry Sync:** Keep `COMPONENT.toml` truthful and run `make verify` in `SigmaOS` when changing `[contract]` `provides` or `depends_on`.

### 3.2 Domain-Specific Rules (Containers, Virtualization, Cloud & Observability)

Architectural and reliability patterns inspired by mature open-source components in this domain:

- **Comparable Open-Source Inspirations:** Podman & QEMU/KVM (rootless OCI containers & VM isolation); Kubernetes (declarative reconciliation loops); Prometheus, OpenTelemetry & Vector (metrics & structured logs).

- Default to rootless execution, cgroups v2 resource limits, and minimal container/VM attack surfaces.
- Implement idempotent reconcile loops that converge toward declared state without leaking resources.
- Emit structured logs and bounded-cardinality metrics with correlation IDs.
- Test lifecycle cleanup (tear-down on error), quota enforcement, and telemetry serialization.

## 4. Future Development Plan (Open-Source Inspired Roadmap)

### 4.1 Immediate Actions (Stabilize & Verify)

- [ ] Add AAA + FIRST unit and failure-path tests so working state advances to `Implemented & Tested`.

### 4.2 Architecture & Feature Roadmap (Containers, Virtualization, Cloud & Observability)

1. Support rootless OCI/QEMU isolation, cgroups v2 quotas, and idempotent state reconciliation (Podman/Kubernetes pattern).
2. Emit OpenTelemetry-compatible structured traces and bounded-cardinality metrics.
3. Add lifecycle tear-down, quota-breach, and telemetry serialization tests in CI.

<!-- sigmaos-whats-next:begin -->

## What's next

- **Declared maturity:** `Stable`
- **Test evidence:** bash -n clean; ps verified against live podman
- Regression-watch: keep parity audits green, respond to fleet issues, and document behavior changes in `wiki/`.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

<!-- sigmaos-whats-next:end -->
