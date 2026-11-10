# Architecture: the `src/gleipnir/` subsystems

This page is orientation only. Requirements are owned by
`gleipnir_specification_v0_3_12.md`, settled choices by the records under
`.gleipnir/decisions/`, and what a given module does by that module's own
docstring; this map never overrides any of the three (the precedence rule itself
is stated in `docs/README.md`). How to build, test and lint lives in
`docs/development.md`.

Each package section below states its responsibility, its anchor, its public
entry points as the module files that exist in the checkout, and the fail-closed
property that package enforces.

## verify/

- **Responsibility.** Keyed verification evidence: mint a signed marker for a
  test run and re-validate it against a recomputed tree hash, so the skip token
  can only be produced by the process that actually ran the tests.
- **Anchor.** Spec `G-3.1` in `gleipnir_specification_v0_3_12.md`; the verifier's
  own design record is `src/gleipnir/verify/README.md`.
- **Entry points.** `src/gleipnir/verify/marker.py`,
  `src/gleipnir/verify/__main__.py`.
- **Fail-closed.** An invalid, missing, stale, or non-tree-bound marker fails
  validation with a non-zero exit, which means "run the tests" — never "assume
  green".

## engine/

- **Responsibility.** Deterministic G-5 orchestration: the pipeline states, the
  `Judge` interface, sequencing as data in `TRANSITIONS`, revert budgets, the
  blocking human-question gate, and the attestation-only GATE edge.
- **Anchor.** Spec `G-5` in `gleipnir_specification_v0_3_12.md`; the full design
  record, including why the structural absences are load-bearing, is
  `src/gleipnir/engine/DESIGN.md`.
- **Entry points.** `src/gleipnir/engine/__init__.py`,
  `src/gleipnir/engine/driver.py`, `src/gleipnir/engine/bridge.py`,
  `src/gleipnir/engine/judges.py`, `src/gleipnir/engine/allow_table.py`.
- **Fail-closed.** Nothing but a `Judge` verdict routed through `TRANSITIONS`, an
  answered human question, or an `Attestation` moves the engine, so an unjudged,
  non-green, or out-of-table step raises (`NoSuchTransition`,
  `AttestationNotGreen`, `HumanGateBlocked`) instead of improvising a move.

## bus/

- **Responsibility.** The G-4 typed event bus: the `Envelope`/`EventKind`/payload
  schema plus the per-session append-only JSONL emitter that stamps sequence and
  timestamp so no caller invents provenance ordering.
- **Anchor.** Spec `G-4` in `gleipnir_specification_v0_3_12.md` (its `G-4a`
  no-prose-parsing clause is the one the schema is built to satisfy).
- **Entry points.** `src/gleipnir/bus/events.py`, `src/gleipnir/bus/emit.py`.
- **Fail-closed.** A reader reconstructs typed payloads by `EventKind` dispatch
  and never parses a message string, while an unwritable Tier-1 logs directory
  degrades to an explicit, counted `EmitResult(ok=False)` rather than raising or
  silently pretending the event landed.

## ledger/

- **Responsibility.** The G-4d metrics ledger: the discriminated honesty types
  (`Measured`/`Estimated`/`Gap`), a pure reduction over one session's bus JSONL,
  a self-consistency reconciliation of the reduced numbers, and the keyed
  rate-table loader.
- **Anchor.** Spec `G-4d` in `gleipnir_specification_v0_3_12.md`.
- **Entry points.** `src/gleipnir/ledger/metric.py`,
  `src/gleipnir/ledger/reduce.py`, `src/gleipnir/ledger/reconcile.py`,
  `src/gleipnir/ledger/ratetable.py`.
- **Fail-closed.** An `Estimated` metric raises at construction without a
  calibration band, and a missing rate table, missing key, or digest mismatch
  returns a `Gap` with a specific reason, so the ledger never publishes a
  fabricated zero, a guessed rate, or a cost number it cannot back.

## preflight/

- **Responsibility.** The out-of-framework preflight an operator runs before a
  session starts: it decides whether the S-2/G-1 boundary is closed by dropping
  privilege and actually attempting the reads and writes, and it also hosts the
  config-scoping scan, the pipeline advance entrypoint, the CI attestation fetch,
  and operator-only bridge recovery.
- **Anchor.** Spec `S-3` in `gleipnir_specification_v0_3_12.md` (a guard on the
  guards, verified from outside before any in-framework session).
- **Entry points.** `src/gleipnir/preflight/boundary.py`,
  `src/gleipnir/preflight/config_scan.py`, `src/gleipnir/preflight/advance.py`,
  `src/gleipnir/preflight/fetch_attestation.py`,
  `src/gleipnir/preflight/bridge_recovery.py`,
  `src/gleipnir/preflight/__main__.py`.
- **Fail-closed.** Every ambiguous, missing, or erroring condition maps to
  `NOT_CLOSED` and a top-level `REFUSE`, and a `--mode caged` request that does
  not reach `CLOSED` refuses outright, because the mode selector is never allowed
  to manufacture a `CLOSED` verdict.

## sandbox/

- **Responsibility.** Containerised build/test/lint execution: container-runtime
  detection and machine readiness, the run argv (no network egress, read-only
  source mount, a separate writable scratch directory), and config-driven
  profile dispatch read from `.gleipnir/sandbox/profiles.toml`.
- **Anchor.** Spec `S-2` in `gleipnir_specification_v0_3_12.md`, whose execution
  half is the bounded-blast-radius sandbox (the spec's `T-6` is folded into
  `S-2`, not a separate component).
- **Entry points.** `src/gleipnir/sandbox/runtime.py`,
  `src/gleipnir/sandbox/profiles.py`, `src/gleipnir/sandbox/__main__.py`.
- **Fail-closed.** No runtime, an unready machine, a missing image, or any
  profile-config defect refuses with exit 3 and an actionable message, never a
  fallback to host execution, an automatic image build, or a silent
  default command; the image itself is built by the operator, off the agent
  allowlist, with `bin/gleipnir-sandbox image-build`.

## approval/

- **Responsibility.** Tier-3 signed approval: mint and validate content- and
  identity-bound HMAC tokens, expose the fail-closed write-gate choke point, run
  the loopback approval listener that resolves the approver's identity, and wrap
  that listener as a local MCP server.
- **Anchor.** No spec anchor — this package's authority is the decision record
  `.gleipnir/decisions/tier3-signed-approval.md`, not a `G-`/`S-` requirement.
- **Entry points.** `src/gleipnir/approval/token.py`,
  `src/gleipnir/approval/gate.py`, `src/gleipnir/approval/server.py`,
  `src/gleipnir/approval/mcp_server.py`,
  `src/gleipnir/approval/__main__.py`.
- **Fail-closed.** A missing, malformed, stale, content-mismatched,
  identity-mismatched, or key-unavailable token all yield `REFUSE` (a distinct
  exit when the signing key itself is unreachable), so the gate allows only a
  fresh token bound to exactly this change and this identity, and the MCP wrapper
  is structurally unable to mint one.

## broker/git/

- **Responsibility.** The git broker: an MCP server that is the roster's only
  sanctioned git surface (status/diff reads, commit, push of the current branch),
  the stdlib-only guards it applies to branch names and diff text, and the
  deterministic diff-hunk content handler registered at its composition root.
- **Anchor.** Spec `T-2` in `gleipnir_specification_v0_3_12.md` — the broker
  capability, sole holder of push and API credentials, with the single-holder
  grant specified at `S-1.3.1` (exactly one role holds it, denied to all others).
- **Entry points.** `src/gleipnir/broker/git/guards.py`,
  `src/gleipnir/broker/git/mcp_server.py`,
  `src/gleipnir/broker/git/diff_hunk_handler.py`.
- **Fail-closed.** No force flag exists anywhere in the tool surface and
  `--no-verify`, `-n`, and `-c core.hooksPath` are refused at the single git
  choke point, while a secret finding in the staged diff unstages and refuses
  instead of committing.

## broker/pm/

- **Responsibility.** The PM broker: a stateless MCP server for the issue and
  PR/MR lifecycle verbs that detects the platform from the repository's origin
  remote and performs the REST call in its own GitHub/GitLab client.
- **Anchor.** Spec `T-2` in `gleipnir_specification_v0_3_12.md` — same broker
  capability as the git broker: sole credential holder, outside the S-2
  boundary, single-holder grant at `S-1.3.1`.
- **Entry points.** `src/gleipnir/broker/pm/mcp_server.py`,
  `src/gleipnir/broker/pm/platform.py`.
- **Fail-closed.** With no platform token configured the server returns a
  structured error and never raises, and `pr_merge` is a plain merge that exposes
  no force or admin-override argument, so an unauthenticated or escalated action
  has no path through it.

## How the pieces connect

There are two launch paths into the same runtime, and neither is the only way in.

- **Uncaged daily path (the default).** `OPENCODE_CONFIG_DIR=.gleipnir opencode`
  — the invocation documented in the header of `opencode.jsonc` and reiterated in
  `.gleipnir/AGENTS.md`. opencode then reads its agent, skill and plugin
  surfaces out of `.gleipnir/`, exactly as it would read a standard project
  config directory.
- **Caged path (opt-in).** `bin/gleipnir-launch`: it sources
  `.gleipnir/agent-identity.env`, runs the caged preflight through
  `bin/gleipnir-preflight` (a caged request that is not `CLOSED` aborts the
  launch), then `sudo -u#<uid>` drops to the agent account and execs `opencode`.

The spine, in order:

```
operator
  → preflight            S-3, src/gleipnir/preflight/ — the S-3 guard on the guards;
                         the caged launcher (`bin/gleipnir-launch`) runs it inline
                         before dropping privilege, and
                         `.gleipnir/decisions/operating-posture.md` records that it
                         labels the state at every launch (the uncaged default gets
                         a neutral label plus an informational reasons list)
  → launch               OPENCODE_CONFIG_DIR=.gleipnir opencode   (uncaged, default)
                         bin/gleipnir-launch                      (caged, opt-in)
  → opencode with OPENCODE_CONFIG_DIR=.gleipnir
  → agent tool calls
  → guards               .gleipnir/plugins/ (Tier-3 TypeScript hooks in the runtime)
  → bus                  src/gleipnir/bus/ (per-session JSONL telemetry)
  → ledger               src/gleipnir/ledger/
```

and, in parallel, the orchestration side:

```
engine state (src/gleipnir/engine/__init__.py)
  → driver (src/gleipnir/engine/driver.py)
  → bridge (src/gleipnir/engine/bridge.py)  — HMAC over the state payload
  → preflight advance (src/gleipnir/preflight/advance.py)
```

The bridge is the joint between the two halves. `driver.py` owns an `Engine`,
steps it on a mechanically observed clean completion, and publishes the current
state plus the allowed-agents projection as one MAC-protected payload
(`src/gleipnir/engine/allow_table.py` derives that projection from the engine's
own states and the role binding). Before every publish the driver loads the
verifier key, so an unreachable key raises and no bridge file is written. On the
other side, the advance entrypoint rehydrates the driver from the bridge's
current state and drives exactly one step through the real judge factories in
`src/gleipnir/engine/judges.py` — a state it cannot judge raises rather than
being silently advanced — and the `GIT` state is intercepted and answered with a
genuine fetched `Attestation` via `Driver.attempt_gate` instead of a verdict.

Where the two languages live: the TypeScript hook layer is `.gleipnir/plugins/`
and runs inside the opencode runtime (advance trigger, sequence gate, git guard,
Tier-3 write gate, compaction survival). The enforcement core is Python under
`src/gleipnir/`. The Python packages do not resolve into that layer — no import
crosses between them, and they meet only at the recorded boundaries (the bridge
payload, the gate CLI, the bus JSONL stream), never as a shared call stack.

About the pipeline gate: the GATE state is only reachable from a fetched
attestation, and the only CI surface it can query today is
`.github/workflows/config-scan.yml` via `src/gleipnir/preflight/fetch_attestation.py`
— that workflow attests **config integrity only, never artifact correctness**: it
checks that the enforcement roster and `opencode.jsonc` are well-scoped, not that
the tests pass (the honest tradeoff D3(a) stated in that module's docstring).

## Trust tiers

`.gleipnir/` is layered by trust, not by "config versus data". Authority
decreases as writability increases, and nothing in a lower tier may alter
anything in a higher tier.

| Tier | Name | What lives there | Authority |
|---|---|---|---|
| 3 | `POLICY` | per-agent permission maps, skills and goals, the stage-role map, decision records, keys and approved digests | highest — governs everything below |
| 2 | `USER_REVIEWED` | long-term memory concept graph, graduated lessons | influences facts and lessons; never tool permissions or safety policy |
| 1 | `RETRIEVED` | session logs / bus output | observation only; no authority over planning or tool use |
| 0 | `TEMPORARY` | transient plan artifacts, scratch | none; disposable |

Owning record: `.gleipnir/decisions/gleipnir-layout-and-memory-model.md`, which
carries a **superseded-in-part** banner — its Tier-3-agent-unwritable invariant
describes the opt-in caged mode, not the default posture (see below). The table
above is a subordinate copy; the record is the authority.

## Caged versus uncaged posture

`.gleipnir/decisions/operating-posture.md` is the **GOVERNING** record. Uncaged
is the default: the single human at the terminal is the trusted owning principal,
and an agent acting under operator instruction may write even Tier-3 config. The
default is not "everything open" — it carries a key-protected floor, because
`.gleipnir/keys/marker.key` stays owner-only (mode 600) in **both** modes; the
G-3 evidence chain's compromise would be silent and cross-session. Caged mode is
the opt-in higher-assurance mode, and the same record makes it a requirement
(not a suggestion) for unattended or long-running sessions, for any session
ingesting untrusted external content, and for higher-assurance contexts such as
producing attested artifacts others rely on or multi-agent operation.
