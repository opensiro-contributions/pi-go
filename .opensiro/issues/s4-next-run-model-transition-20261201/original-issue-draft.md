# Proposal: Optional prospective coordinator model transition for Pi Go — Opensiro VSM architecture review

## Proposal in the project's own terms

Could Pi Go support an optional, developer-composable decision actor that prepares the model for the next serial `/run` task coordinator when a provider announces a future lifecycle or compatibility change?

**What exists today:** Pi Go has [model listing](https://github.com/dimetron/pi-go/blob/660b916773cf40e96b384ac8fccaccaf5ae68e7c/internal/provider/list_models.go), [manual model switching](https://github.com/dimetron/pi-go/blob/660b916773cf40e96b384ac8fccaccaf5ae68e7c/internal/tui/model_switch.go), configured [role resolution](https://github.com/dimetron/pi-go/blob/660b916773cf40e96b384ac8fccaccaf5ae68e7c/internal/config/config.go#L310-L335), and a [task coordinator spawn](https://github.com/dimetron/pi-go/blob/660b916773cf40e96b384ac8fccaccaf5ae68e7c/internal/subagent/orchestrator.go#L417-L491).
**What may be missing:** A prospective, authorized retain-or-transition decision whose choice is applied to the actual next coordinator and whose outcome is returned to the decision actor.
**Closest existing project-native solution:** Inspect the model catalog and change the role configuration manually before starting another run.
**Existing discussion:** The [roadmap](https://github.com/dimetron/pi-go/blob/660b916773cf40e96b384ac8fccaccaf5ae68e7c/ROADMAP.md) mentions plan/run model switching. Open [#383](https://github.com/dimetron/pi-go/issues/383) proposes a typed judgment interface but excludes decision wiring. Open [#492](https://github.com/dimetron/pi-go/pull/492) updates model catalogs; [#491](https://github.com/dimetron/pi-go/pull/491) fixes gateway model routing. These are useful building blocks, not evidence that the proposed loop already exists.

## How we reached this proposal — Opensiro VSM assessment

The Viable System Model (VSM) assessment describes organizational functions and decision ownership, not product quality.

**Historical assessment:** [Accepted Index assessment](https://github.com/opensiro/vsm-harness-index/blob/964a49b562d3a075e129d9f5853b5dd2e4eb01b8/assessments/di/dimetron-pi-go.md); Index commit `964a49b562d3a075e129d9f5853b5dd2e4eb01b8`, assessment blob `bdc07291761fbea769444d0f5015d1a29d07becc`, reviewed 2026-11-30; original review_ref `660b916773cf40e96b384ac8fccaccaf5ae68e7c`; Profile 0.2.4, Skills Methodology 0.3.8.
**Boundary:** Installed Pi Go TUI planned coding delivery run, including coordinator and delegated workers, local repository and configured providers; adaptation across successive serial /run admissions. Provider internals and maintainer governance are outside this boundary.
**Current original HEAD:** [660b916773cf40e96b384ac8fccaccaf5ae68e7c](https://github.com/dimetron/pi-go/commit/660b916773cf40e96b384ac8fccaccaf5ae68e7c), checked 2026-12-01; unchanged from assessment.

| Key | Organizational function | Historical state | Evidence or limitation |
|---|---|---|---|
| **S1 · Operations** | Performing work | A | [ADK agent and tool loop](https://github.com/dimetron/pi-go/blob/660b916773cf40e96b384ac8fccaccaf5ae68e7c/internal/agent/agent.go) |
| **S2 · Coordination** | Preventing interference among units | A | [Coordinator worker scope](https://github.com/dimetron/pi-go/blob/660b916773cf40e96b384ac8fccaccaf5ae68e7c/internal/tui/run.go#L230-L296) |
| **S3 · Current management** | Managing present commitments and resources | A | [Run verdict and checklist](https://github.com/dimetron/pi-go/blob/660b916773cf40e96b384ac8fccaccaf5ae68e7c/internal/tui/run.go#L953-L1007) |
| **S3* · Independent audit** | Independent corrective evidence | A | Separate reviewer role; coordinator-relayed verdict |
| **S4 · Future adaptation** | External/future changes and adaptation decisions | — | Model listing, manual switching and eval; no evidenced closed future decision loop |
| **S5 · Identity and policy** | Ultimate authority and purpose | — | User configuration and preflight do not establish an in-boundary identity loop |

States: `A` = autonomous agent owns closure; `C` = first-party function-specific construction path for developer-composed autonomous ownership; `P` = supported parent-governed S3/S4/S5 mode; `A(P)` and `C(P)` = independently evidenced additional parent mode; `—` = bounded absence of evidenced function path; `?` = insufficient evidence. These are ownership categories, not quality ranks. Missing local functions are not necessarily defects.

## Why this particular construction?

**Whole-repository prioritization:** S1–S3* already have evidenced agent owners; S5 has no evidenced in-boundary ultimate-policy owner. S4 has concrete prospective model-change evidence and native spawn seams. Maintainer interest in this exact proposal is not established.
**Construction hypothesis:** S4=— → S4=C. This is a proposed future construction, not a new assessment or a claim that C is shipped.
**Native building blocks:** ModelInfo, ResolveRole, handleRunCommand, Orchestrator.Spawn, SpawnOpts.Model and native run outcome.
**Minimal proposed addition:** An opt-in actor with dated external evidence, a bounded choice set, trusted run-scoped model application and a returned terminal receipt.
**Scope exclusions:** No global role change, new provider credentials, worker/reviewer changes, in-flight switch, parallel run extension or change to ultimate policy.

## Proposed approach and validation

1. Before serial /run admission, provide the configured adaptation actor with dated provider evidence, an authorized same-provider candidate set and prior outcome receipts. Treat missing lifecycle metadata as unknown.
2. Let the actor choose retain or transition; validate authority and freshness. Thread the approved model through the trusted coordinator spawn and preserve its pin for retries. Record the actual model and terminal run outcome for the next decision; reject invalid or unsupported choices.
3. Add native tests for alternate lawful choices, missing actor, revoked or stale evidence, actual child model and feedback, unchanged global config and retry pin. Compare with manual configuration on the same pinned spec using the existing evaluation path. Tests have not been run.

**Hypothesized benefit:** Prepare future runs before a model becomes unsuitable while keeping the operator's permissions and current work intact.
**How to falsify:** An existing equivalent autonomous decision/effect/feedback path, or failure of the proposed actor to change actual coordinator execution and consume its outcome, invalidates the C hypothesis.
**Cost status:** NOT_MEASURED. No claim of cost or quality improvement until matched evaluation.

## Feedback requested

Would this bounded next-run capability fit Pi Go's architecture? Would extending its existing role resolution and run admission be preferable to another interface, or is an existing issue or path already sufficient? We welcome corrections to the assessment boundary and would prefer reuse over duplication. No obligation to adopt VSM or implement the proposal.

## Three independent ways to participate

- Improve the harness through a focused native construction if maintainers consider it useful.
- Challenge the function mapping or ownership methodology through Opensiro Profile/Skills.
- Explore the hypothesis in a legally permitted experimental fork without requiring original adoption.

## Research attribution and AI disclosure

[Opensiro Upstream](https://github.com/opensiro/upstream) · [VSM Profile](https://github.com/opensiro/vsm-harness-profile/tree/v0.2.4) · [VSM Skills](https://github.com/opensiro/vsm-harness-skills/tree/v0.3.8) · [VSM Index](https://github.com/opensiro/vsm-harness-index)

**AI involvement:** This proposal and evidence map were prepared with AI assistance. No independent human validation, maintainer endorsement, implemented constructor, new Index grade or measured improvement is implied.
