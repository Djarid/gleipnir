# Development: prerequisites, commands and the change checklist

This page is orientation only. Requirements are owned by
`gleipnir_specification_v0_3_12.md`, settled choices by the records under
`.gleipnir/decisions/`, and what a given module does by that module's own
docstring; this page never overrides any of the three (the precedence rule is
stated in `docs/README.md`). The binding conventions — dependency policy, import
shape, fail-closed posture, where records live — are stated once in `PROJECT.md`
and linked from here. Subsystem responsibilities are in `docs/architecture.md`.

What follows is workflow only: what must be on the machine, how the sandbox is
dispatched, where tests live, how coverage is reported, the one exit-code
contract, and the checklist for adding a module or a subsystem.

## Prerequisites

**A container runtime.** `podman` is preferred and `docker` is the fallback; with
neither present the sandbox refuses, and it never falls back to running anything
on the host. On macOS with podman the machine must be running — an
existing-but-stopped machine is started, a missing one is initialised then
started, and a machine that cannot be confirmed running refuses with an
actionable message rather than a raw connection error. Detection order, the
machine-readiness decision and the run-argv construction are all in
`src/gleipnir/sandbox/runtime.py`; its module docstring is the authority for the
exact refusal behaviour.

**A `./.venv`.** Three entry seams exec the checkout's `.venv/bin/python` with
the repository's `src/` on `PYTHONPATH`, so they are thin shims with no decision
logic of their own:

| Shim | Execs |
|---|---|
| `bin/gleipnir-sandbox` | `-m gleipnir.sandbox` |
| `bin/gleipnir-preflight` | `-m gleipnir.preflight` |
| `bin/gleipnir-approval-server` | `-m gleipnir.approval.server` |

`bin/gleipnir-launch` is the exception — it does **not** exec
`.venv/bin/python`. It sources `.gleipnir/agent-identity.env` (the single
source for the drop target), runs the fail-closed **caged** preflight through
`bin/gleipnir-preflight`, and only then drops privilege and
`exec sudo -u#<uid> … exec opencode`. It is the operator-owned caged launch path
(`sudo bin/gleipnir-launch`), not a general-purpose test runner; read the
script's own header before invoking it.

## First run: build the sandbox image once

Test and lint execute inside a container image, so the image must exist before
the first run. Build it deliberately, once:

```
bin/gleipnir-sandbox image-build
```

That verb is operator/bootstrap only and is **off the agent allowlist**: it
builds `gleipnir-sandbox:latest` from `Containerfile`. `test` and `lint` never
auto-build — with the image missing they fail closed (exit 3) with an actionable
instruction and never fall back to host execution. The orchestration that
enforces this is `src/gleipnir/sandbox/__main__.py` on top of
`src/gleipnir/sandbox/runtime.py`.

The other profiles run in their own images (built from `Containerfile.broker`,
`Containerfile.node` and `Containerfile.pi`) declared digest-pinned in
`.gleipnir/sandbox/profiles.toml`. That file is the authority for which image,
argv and coverage configuration a profile carries — read it, do not copy it.

## The three sandbox subcommands

Dispatch is config-driven: the profile config's `default_profile` (that is
`python` in `.gleipnir/sandbox/profiles.toml`) is resolved on every call, and the
command that runs is always the profile's declared argv head. The dispatch and
the fail-closed handling are in `src/gleipnir/sandbox/__main__.py`; profile
loading and validation are in `src/gleipnir/sandbox/profiles.py`.

| Verb | What it runs |
|---|---|
| `bin/gleipnir-sandbox test` | The resolved profile's `test` argv plus that profile's coverage args. For the `python` profile: pytest with `-p no:cacheprovider` and `--cov=src/gleipnir --cov-branch --cov-report=term-missing`. |
| `bin/gleipnir-sandbox lint` | The resolved profile's `lint` argv. For the `python` profile: `python -m compileall -q src`, with `PYTHONPYCACHEPREFIX` redirected into the writable scratch mount because the source is mounted read-only. |
| `bin/gleipnir-sandbox image-build` | Builds the sandbox image; operator/bootstrap only (above). |

These argv values are owned by `.gleipnir/sandbox/profiles.toml`, which is the
authority — read it rather than relying on this table.

Rules that hold across profiles:

- `test` and `lint` accept `--profile <name>`; `image-build` does not.
- Extra passthrough tokens after `--` are test **selectors** only, and are
  refused outright on a profile that does not declare `test_selector_prefix =
  true`. The agent may influence *which* tests run, never *what command* runs.
- An unknown profile name fails closed (exit 3) — there is no silent fallback to
  the default.

### Profiles worth knowing

`.gleipnir/sandbox/profiles.toml` declares which suites each profile collects, so
only the profile scope is named here:

- `bin/gleipnir-sandbox test --profile broker` is how the MCP-dependent broker
  and approval suites are collected. Those modules sit behind
  `tests/conftest.py`'s `collect_ignore` unless the `mcp` package is importable,
  and only the broker image carries `mcp` — under the lean `python` image they
  are skip-collected rather than aborting the whole run.
- `bin/gleipnir-sandbox test --profile pi` runs the TypeScript slice
  (`pi-package/test/*.test.ts`) in the pi image.
- `bin/gleipnir-sandbox test --profile node` runs the `.mjs` cross-language
  conformance suites.

The `pi` and `node` profiles declare coverage deliberately unavailable, each with
a recorded justification; both are stated in `.gleipnir/sandbox/profiles.toml`.

## Test layout

- Python suites are `test_<module>.py` files directly under `tests/`.
- Cross-language conformance suites live beside them under `tests/` as
  `tests/test_sequence_gate.mjs`, `tests/test_git_guard.mjs`,
  `tests/test_tier3_gate.mjs` and `tests/test_advance_hook.mjs`, plus the shell
  suite `tests/test_precommit_hook.sh`. Shared fixtures are under
  `tests/fixtures/`.
- The `node` profile's declared test argv is `tests/test_sequence_gate.mjs`,
  `tests/test_git_guard.mjs` and `tests/test_tier3_gate.mjs`.
- `tests/test_advance_hook.mjs` and `tests/test_precommit_hook.sh` are
  **host-run** conformance suites, not routed through a sandbox profile. The
  hook test needs a real git index and repository, so it is run as
  `sh tests/test_precommit_hook.sh` on the host; the advance-hook suite is run
  on the host with `node --experimental-strip-types --test` against
  `tests/test_advance_hook.mjs` (each file's header states its invocation).
- There is **no one-to-one mapping** between a `src/gleipnir/` module and a test
  file: some modules have more than one suite, and several suites span modules.
  Find the owning suites by grepping the test tree for the module path.
- `tests/conftest.py` registers the shared markers — `@pytest.mark.hostonly`
  marks real-OS-permission tests that are meaningful only off-root and
  self-skip under root — and skip-collects the MCP-dependent modules when `mcp`
  is absent.

This page deliberately carries no counts. For the current figure, run
`bin/gleipnir-sandbox test` and read the summary it prints; for the current set
of files, list `tests/`.

## Coverage

Coverage is reported on every run, line **and** branch, with branch the
authoritative number; 85% is a reported-and-justified **target**, not yet a hard
fail (it is soft during bootstrap). This rule is restated here only to point at
its owner: `.gleipnir/decisions/coverage-gate.md` is the authority, and the
record's dated snapshot numbers are not copied into this page.

## One exit-code contract, three mirrors

`hooks/pre-commit` (always-on secret scan plus always-on config scan) and
`.github/workflows/config-scan.yml` mirror the same contract as
`.gleipnir/plugins/git-guard.ts`:

| Code | Meaning |
|---|---|
| `0` | `CLOSED` |
| `1` | `REFUSE` |
| `2` | `PROCEED_UNCLOSED` |
| anything else, or a CLI that cannot run | fail closed |

Both halves of the exit-2 divergence, in one breath: the hook and the plugin
treat exit `2` as warn-and-proceed because exit `2` can only arise from a live,
interactive operator deliberately typing `--override-ack`, while CI treats the
same exit `2` as a hard **FAIL** because a CI run is non-interactive, has no
operator in the loop, and never passes `--override-ack` — the divergence is
deliberate and recorded, not a bug to reconcile. Exit `0`, `1` and fail-closed
behaviour are mirrored unchanged.

`.github/workflows/config-scan.yml` attests **config integrity only**, never
artifact correctness: it never runs the test suite, so a green run there says the
agent roster and `opencode.jsonc` are well-scoped, and nothing about the code.
The reasoning for the scope and for the divergence is recorded in
`.gleipnir/decisions/config-scoping-preflight.md`; the workflow header and
`hooks/pre-commit` carry their own statements of the contract.

## Change checklist

Adding a module or a subsystem, in order:

1. **Stdlib only** in the enforcement core, and no new runtime dependency. The
   governing record is `.gleipnir/decisions/runtime-and-deps.md`; dev tooling
   lives in the sandbox image, never in the core.
2. **Fail closed at every new edge.** A new input, file, key, attestation or
   subprocess boundary refuses rather than degrading, and the refusal is a
   non-zero exit with an actionable message — never a fallback or a default.
3. **Docstring first.** The module docstring carries its spec anchor (for
   example `G-3.1`, `S-3`, `T-2`) and the path of the originating plan under
   `.gleipnir/plans/`. The convention itself is stated in `PROJECT.md`.
4. **Tests under `tests/`**, and run them through `bin/gleipnir-sandbox test` —
   never host pytest. Agent-authored tests running on the host is exactly what
   the sandbox exists to prevent.
5. **A record when a choice is settled for good.** Add it to
   `.gleipnir/decisions/` (one record per settled choice; there is no README —
   read the register itself) instead of leaving the rationale in a diff, a
   commit message or this page.
6. **Link, do not copy.** A fact that already lives in the spec, a decision
   record, a subsystem `README.md`/`DESIGN.md` or `.gleipnir/sandbox/profiles.toml`
   gets one orienting sentence plus a repo-relative link. `.gleipnir/plans/`
   shows the pattern this project has converged on for recording work.

## Documentation rule

Documentation is verified against the file it cites, never invented. Every path,
file and command a document names must exist in the checkout at authoring time,
and every statement of fact points at its owning source — the spec for
requirements, a `.gleipnir/decisions/` record for settled choices, and the module
docstring for what code does. A doc that restates an owned fact in full is a
second copy that will drift; link it instead. The one inline restatement this
page is permitted (coverage, above) carries its owning citation so the copy is
visibly subordinate.
