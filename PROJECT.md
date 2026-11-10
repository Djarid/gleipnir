# Project

Gleipnir is an enforcement framework: it binds the agents that act within it, so the
pipeline's guarantees hold no matter how well or badly any one agent behaves. It rests on
two axioms — reliability lives where it can be tested, and a guard must not be
reachable, forgeable or blindable by the population it guards. The canonical authority
for requirements is `gleipnir_specification_v0_3_12.md`; the prior version
`gleipnir_specification_v0_3_11.md` is retained alongside it. `docs/README.md` is the
index, `docs/architecture.md` and `docs/development.md` carry orientation and workflow,
and this file states conventions and nothing else.

## Conventions

### Layout

| Directory | Purpose |
|---|---|
| `src/` | The Python enforcement core, src-layout: packages under `src/gleipnir/` |
| `tests/` | Test suites: Python `test_*.py`, plus `.mjs` cross-language conformance suites and a `.sh` hook suite |
| `bin/` | Entry-point shims: `bin/gleipnir-sandbox`, `bin/gleipnir-preflight`, `bin/gleipnir-launch`, `bin/gleipnir-approval-server` |
| `hooks/` | `hooks/pre-commit`, the local gate that mirrors the CI exit-code contract |
| `.gleipnir/` | This project's own framework config and record surface (below) |
| `.hierax/` | The agent harness's config and session surface, operator-owned (below) |
| `.github/` | CI; `.github/workflows/config-scan.yml` attests config integrity only, never artifact correctness |
| `pi-package/` | The pi.dev replatform slice (TypeScript) |
| `ansible/` | Caged host setup |
| `docs/` | Orientation documents: `docs/README.md`, `docs/architecture.md`, `docs/development.md` |

### Language and dependencies

The enforcement core is Python >=3.11 and **stdlib-only**: `pyproject.toml` declares
`dependencies = []`. Dev tooling (pytest, pytest-cov) exists only inside the sandbox
image — see `Containerfile` — and is never a runtime dependency of the core. The
governing record is `.gleipnir/decisions/runtime-and-deps.md`; it also scopes the policy
(the opencode plugin/hook layer is TypeScript by virtue of the runtime).

### Commands

| Task | Canonical form |
|---|---|
| Test | `bin/gleipnir-sandbox test` |
| Lint | `bin/gleipnir-sandbox lint` |
| Build the sandbox image (operator/bootstrap) | `bin/gleipnir-sandbox image-build` |

`test` and `lint` take `--profile <name>`; profiles are declared in
`.gleipnir/sandbox/profiles.toml`, whose `default_profile` is the agent-facing default.
`make test` and `make lint` are working equivalent wrappers around the two canonical
verbs.

**Hard rule:** test execution goes through `bin/gleipnir-sandbox`. Never host `pytest`,
and never make-driven host pytest; running agent-authored tests on the host is exactly
what the sandbox exists to prevent.

### Import shape

`pyproject.toml` sets `pythonpath = ["src"]`. A package at `src/gleipnir/<package>/` is
imported as `gleipnir.<package>`; nothing imports across a package boundary by relative
filesystem path.

### Fail-closed posture

Every edge refuses rather than degrades. No CRI, an unready machine, a missing sandbox
image, a bad config, a bad verification marker or a bad attestation all produce a REFUSE,
never a fallback, a default, or a "best effort" proceed.

### Sequencing is data

Pipeline order lives in `src/gleipnir/engine/` as data (`TRANSITIONS`), not in prose. Do
not add prose-orchestration logic — no code path may decide stage order by inspecting
text.

### Module docstrings

Every module docstring carries its spec anchor (for example `G-3.1`, `S-3`, `T-2`) and
the path of the originating plan under `.gleipnir/plans/` that produced it. Subsystem
depth lives beside the code, as in `src/gleipnir/engine/DESIGN.md` and
`src/gleipnir/verify/README.md`.

### Where records live

- `.gleipnir/` is the project's own framework config and record surface: the agent
  roster, skills, goals, decisions (`.gleipnir/decisions/`), plans (`.gleipnir/plans/`)
  and the four-tier trust model (tiers, writers and authority, tabulated in
  `docs/architecture.md`). Start at `.gleipnir/AGENTS.md`.
- `.hierax/` is the agent harness's config and session surface (`.hierax/agents/`,
  `.hierax/args/`, `.hierax/plans/`, `.hierax/run/`). It is operator-owned, it is **not**
  a project record surface, and an agent never edits it.

## Out of scope

- No third-party runtime dependency in the enforcement core.
- No agent-side minting of verification markers, approval tokens or attestations.
- No prose-parsed telemetry.
- No force-push and no hook bypass in the git broker.
- No cage on the operator's built-in `/plan` and `/build` escape hatch.
- Python does not resolve into the TypeScript hook layer or `pi-package/`.
