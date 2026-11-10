# Documentation: what to read, and when

This directory is the orientation layer for the Gleipnir checkout: a map of the
documentation surfaces that already exist, who each one is written for, and the
moment it is worth opening. Everything here — this index, `docs/architecture.md`,
`docs/development.md` — is orientation only. It exists so a reader stops guessing
which of many surfaces answers a question, and it yields to the primary sources
whenever they disagree (see [Precedence](#precedence-primary-sources-win)).

## Index

Exactly one table, deliberately: the documentation surface, its audience, and the
trigger for reading it. Rows are link-only — the fact lives in the cited file, never
in a copy here.

| Surface | Audience | When to read it |
|---|---|---|
| `docs/README.md` (this file) | Any reader, agent or human, entering the checkout for the first time | Before reading anything else here, so you know which surface owns the answer you need |
| `docs/architecture.md` | `@hierax-code`, `@gleipnir-code`, and a human maintainer reviewing a design choice | Before touching a subsystem, or when you need to know which package owns a behaviour and how the pipeline spine runs end to end |
| `docs/development.md` | `@hierax-code`, `@hierax-test`, `@gleipnir-code`, and a human maintainer setting up the checkout | Before a first test or lint run, and before adding a module or a subsystem |
| `PROJECT.md` | Every agent — `@hierax-code`, `@hierax-test`, the `@gleipnir-*` roster — and a human maintainer | Before the first edit of a session: it states the binding conventions (layout, dependency policy, commands, record locations) |
| The four orientation documents together — `PROJECT.md`, `docs/README.md`, `docs/architecture.md`, `docs/development.md` | A reviewer or a new reader who wants the orientation layer as a whole rather than one answer | When orienting from scratch, or when auditing whether the orientation layer still agrees with the sources it cites |
| `AGENTS.md` | Every agent on the hierax harness — `@hierax-code`, `@hierax-test`, `@hierax-build` | As the first action in any session: it sets the delegation loop and the task routing, and defers project specifics to `PROJECT.md` |
| `.gleipnir/AGENTS.md` | The `@gleipnir-*` roster, `@hierax-code`, and a human maintainer reviewing the roster | Before acting in a role: it is the roster index and the `.gleipnir/` layout, with each role's capability skeleton |
| `.gleipnir/goals/manifest.md` | `@gleipnir-brainstorm`, `@gleipnir-plan`, and a human maintainer writing a process rule | When starting a brainstorm or a plan — check it first for a goal that already governs the work |
| `.gleipnir/decisions/` (the register directory itself). There is one record per settled choice and **no README exists in it**, so read the register record by record — nothing else summarises it | `@gleipnir-code`, the quality-reviewer role, `@hierax-code`, and a human maintainer reviewing why something is the way it is | Whenever a choice is already settled: before re-litigating a design, and before recording a new choice, so you extend the register instead of duplicating it |
| `.gleipnir/stage-role-map.md` | The orchestrator role, `@gleipnir-plan`, and a human maintainer reviewing pipeline roles | When you need the pipeline-stage-to-role binding that the orchestrator follows |
| `.gleipnir/plans/README.md` | `@gleipnir-brainstorm`, `@gleipnir-plan` | When writing a plan: it states the lifecycle rule — what stays transient, and what must be promoted into a decision record |
| `.gleipnir/plans/` (directory) | `@gleipnir-plan`, `@gleipnir-brainstorm`, and a human maintainer reviewing prior work | When you need the plan record behind an existing behaviour, or when your plan supersedes one already there |
| `src/gleipnir/engine/DESIGN.md` | `@gleipnir-code` and the quality-reviewer role | Before changing engine sequencing, `TRANSITIONS`, revert budgets, or the human-question gate |
| `src/gleipnir/verify/README.md` | `@gleipnir-code`, `@hierax-test` | Before changing marker minting or validation, or when a verification marker fails and you need to know what fail-closed means for this verifier |
| `pi-package/README.md` | `@gleipnir-code`, and a human maintainer reviewing the pi.dev slice | Before changing anything under `pi-package/`. It carries its own dated status figures — take them from that file, never from this index |
| `ansible/README.md` | The human operator, and the git-ops role when provisioning is in scope | Before provisioning or re-running a caged host setup, and before editing any playbook |
| `gleipnir_specification_v0_3_12.md` | Every agent and every human — it is the canonical requirements authority | Whenever a requirement, an axiom, or a spec anchor (`G-*`, `S-*`, `T-*`) is in question, and before arguing about what the system must do |
| `gleipnir_specification_v0_3_11.md` | A human maintainer, and the quality-reviewer role when comparing spec wording across versions | When you need the prior version's exact wording. It is retained for comparison, not as authority |
| `opencode.jsonc` | The human operator launching a session, and `@hierax-code` when agent, skill, command, or plugin wiring is in scope | Before launching, or before changing what opencode loads from `.gleipnir/` |

## Precedence: primary sources win

When two surfaces disagree, the primary source wins and `docs/` loses. Resolve a
conflict in this order:

1. **Requirements** — `gleipnir_specification_v0_3_12.md` is the authority for what
   the system must do. `gleipnir_specification_v0_3_11.md` is the prior version,
   retained for comparison; the canonical version supersedes it wherever they differ.
2. **Settled choices** — the record for the choice under `.gleipnir/decisions/` is the
   authority for why a thing is the way it is. Read the record itself; there is no
   summary of the register anywhere, including here.
3. **What a module does** — the docstring in the module itself, or the design record
   that sits beside it, is the authority for that module's behaviour.

`docs/` — this file, `docs/architecture.md`, `docs/development.md` — is orientation
only and never overrides those three. `PROJECT.md` states the binding conventions and
links to the sources above rather than replacing them. So a reader facing a conflict
does not adjudicate it: open the cited primary source, act on what it says, and treat
the orientation text as the thing that is wrong. A record that has been superseded
says so in its own text, which is one more reason to read the record rather than a
description of it.
