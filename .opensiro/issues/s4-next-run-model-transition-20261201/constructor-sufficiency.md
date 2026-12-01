# Pi Go — source-native C-construction technical contract
**Canonical storage:** opensiro-contributions/pi-go:opensiro/meta:.opensiro/issues/s4-next-run-model-transition-20261201/
**Level 1 / Human decision Issue:** [issue.md](issue.md)
**Canonical decision receipt:** [roadmap.md](roadmap.md)
PLAN_ONLY · **DRAFT — NOT PUBLISHED**

## 1. Function-specific construction boundary and methodology checks
**Source and mode boundary:** dimetron/pi-go at 660b916773cf40e96b384ac8fccaccaf5ae68e7c; serial TUI /run coordinator at next admission; no worker/reviewer/global config changes.
**Target transition:** S4=— -> S4=C
**Six-function dependencies (S1/S2/S3/S3*/S4/S5):** S1 runs work; S2 schedules; S3 owns current commitment; S3* independently checks output; S4 prospective model adaptation only; S5 human envelope remains unchanged.
**Function witness:** Developer-composed autonomous adaptation actor processes dated external lifecycle/compatibility evidence, chooses retain or authorized alternative, changes actual future coordinator spawn, receives actual outcome.
**Counterfactual owner test:** Without actor, native operator manually inspects and changes role config; actor must own bounded autonomous decision rather than emit advice.
**Possible methodological negative control:** Deterministic retry after error is current operational control, not future adaptation.
**Contributor / maintainer priorities:** NOT_STATED.

## 2. Source-pinned baseline and parallel native Track A / on-top Track B
**Original native workflow:** internal/tui/run.go handleRunCommand and SpawnWithInput(task); internal/subagent/orchestrator.go ResolveRole and SpawnOpts.Model; internal/subagent/spawner.go emits --model.
**Closest existing solution:** internal/provider/list_models.go model metadata and manual TUI switch, config ResolveRole, manual evaluation. Lifecycle metadata declaration does not prove population.
**Relevant original Issues/PRs:** #383 typed judgment excludes wiring; #390 gateway parsing, #391 provider options, #364 safety/visibility; #492 catalog refresh and #491 gateway routing checked by changed-file inspection only. Pinned URLs in roadmap.md.
| Native mechanism | Proposed missing mechanism |
|---|---|
| Provider listing and model picker | Dated external evidence and autonomous adaptation actor |
| Role resolver and actual child spawn | Scoped trusted override with immutable pin |
| Gate/run result and eval | Actual selected model/outcome feedback |
**On-top distinctness:** Retain native resolver and spawn; add scoped decision/effect/feedback, not a generic model selector or global switch.
**Source ambiguity / rights blockers:** Provider lifecycle population, actual route and child attribution require proof; DORMANT/PAUSE after initial metadata bootstrap; fork Issues disabled.

## 3. Minimal complete S4 first-party C construction
**Required property:** Developer-composable autonomous prospective decision within operator-granted scope, effect at actual next admission and actual outcome before later decision.
| Proposed port | Source-native integration | Contract |
|---|---|---|
| Evidence and decision | provider model listing + trusted /run admission | Dated evidence, expiry, allowed candidates, retain/replace or explicit defer |
| Enforcement | ResolveRole / Orchestrator.Spawn / SpawnOpts.Model | Validate same provider, actual model identity, immutable retry pin; fail closed |
| Feedback | Run terminal result/gates | Record selected and actual model, outcome, decision ID; deliver before next adaptation |
**Architectural C-sufficiency argument:** If all three ports close with autonomous developer-selected owner, function can be constructed for this bounded runtime. Not proof of existing C.
**Explicit non-goals:** No provider credential or policy change, no global role switch, no in-flight model swap, no worker/reviewer changes, no automatic quality or cost claims.
**Implementation dependency graph:** Verify evidence and route -> decision envelope -> trusted run-specific override -> actual spawn pin -> terminal receipt -> next adaptation; tests first.
## 4. Priorities, optional alternative and stopping rules
**P0 and P1:** P0 opt-in future transition for next serial /run task coordinator; developer-composed autonomous actor chooses retain or preauthorized same-provider candidate from dated external evidence, actual spawned model pinned, outcome returned before later run. P1 verify lifecycle evidence, provider routing and actual child attribution; enforce allowlist, expiry and immutable run/retry pin; native tests and matched evaluation.
**P2:** NONE
**Alternative path:** Manual model selection is lower complexity; retain if autonomous benefit cannot be shown.
**Stop:** Equivalent native closure, missing reliable external evidence, unauthorized route, no actual spawn/feedback, or no matched value.

## 5. Future source-native acceptance — derive tests, do not copy a matrix
**Native test commands and entry points:** Makefile make test-unit, targeted Go tests near TUI/subagent packages; make eval-run only with separate live-provider authorization. Not executed.
**Positive functional closure:** Fixture with dated lifecycle disturbance, two legal choices, actor selects alternate, child launch sees exact selected --model, terminal outcome delivered before later admission. Also test retain.
**Independent alternative (where applicable):** Manual native config change/restart; matched pinned task and evidence.
**Negative authority and compatibility (where applicable):** Missing actor, unknown/stale evidence, revoked choice, cross-provider mismatch, unsupported route all fail closed; immutable retry pin and unchanged worker/reviewer/global config.
**Matched native alternative:** Same spec and provider/model set, compare human interventions, accepted task, terminal result, latency, cost; report noninferiority or stop; no proven benefit.

## 6. Proposal verdict, falsification, evidence ownership and handoff
**Proposal-stage decision:** GO
**Research disposition:** NEEDS_EVIDENCE
**Primary falsifier:** Equivalent native C closure or no actual effect on spawn/outcome feedback.
**Validation state:** NOT_RUN
**Ownership of truth:** Accepted assessment remains Index; original source remains dimetron/pi-go; proposal stored in fork metadata only.
**Cost status:** NOT_MEASURED
**Next permitted action:** Owner RESUME before further effects; then native proof and separate exact public approval if desired.
**Human backlink:** [issue.md](issue.md)
**case receipt:** [roadmap.md](roadmap.md)
**AI disclosure:** AI-assisted research; source-native test and independent review pending.
