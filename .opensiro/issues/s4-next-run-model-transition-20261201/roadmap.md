# Pi Go — prospective coordinator model transition

## Identity and pins
- Receipt contract: proposal-gate
- Original repository: dimetron/pi-go
- Original HEAD: 660b916773cf40e96b384ac8fccaccaf5ae68e7c
- Observed at: 2026-12-01
- Accepted Index assessment: https://github.com/opensiro/vsm-harness-index/blob/964a49b562d3a075e129d9f5853b5dd2e4eb01b8/assessments/di/dimetron-pi-go.md
- Accepted assessment blob SHA: bdc07291761fbea769444d0f5015d1a29d07becc
- Accepted review ref: 660b916773cf40e96b384ac8fccaccaf5ae68e7c
- Accepted reviewed at: 2026-11-30
- System in focus: Installed TUI planned coding delivery run, root coordinator and delegated workers, local repo and configured providers; adaptation across successive serial /run admissions.
- Accepted VSM vector: S1=A · S2=A · S3=A · S3*=A · S4=— · S5=—
- Index catalog: https://github.com/opensiro/vsm-harness-index/blob/964a49b562d3a075e129d9f5853b5dd2e4eb01b8/data/catalog.psv ; one day old, source HEAD equals review ref.
- Profile / Skills: 0.2.4 / 0.3.8, accepted record; https://github.com/opensiro/vsm-harness-profile/tree/v0.2.4 ; https://github.com/opensiro/vsm-harness-skills/tree/v0.3.8
- Protocol: https://github.com/opensiro/upstream/blob/6281adbff6ba8303f9b17db55c7166e02ac21bf6/PROTOCOL.md
- Repository-wide source map: cmd/pi, internal/agent, tui, cli, acp, a2a, subagent, provider, config, palace, memory, extension, guardrail, eval, session, tools, SOP, docs, CI, specs. Directory survey and targeted decision paths, not exhaustive line-by-line proof.

## Rights and authority
MIT https://github.com/dimetron/pi-go/blob/660b916773cf40e96b384ac8fccaccaf5ae68e7c/LICENSE ; CONTRIBUTING licenses contributions under MIT; no explicit CLA/DCO or AI ban found in inspected root contribution docs/workflows, not legal certification. Original allows forks. Matching fork verified parent and push permission, initial meta absent. DORMANT/PAUSE outside #58 grant; initial bootstrap only. Fork has_issues=false. No further writes/publication without owner RESUME, no product changes.

## Existing work / overlap
Native https://github.com/dimetron/pi-go/blob/660b916773cf40e96b384ac8fccaccaf5ae68e7c/internal/provider/list_models.go (lifecycle fields may be unknown), https://github.com/dimetron/pi-go/blob/660b916773cf40e96b384ac8fccaccaf5ae68e7c/internal/tui/model_switch.go manual picker, https://github.com/dimetron/pi-go/blob/660b916773cf40e96b384ac8fccaccaf5ae68e7c/internal/config/config.go role resolver, https://github.com/dimetron/pi-go/blob/660b916773cf40e96b384ac8fccaccaf5ae68e7c/internal/tui/run_preflight.go spec validation, https://github.com/dimetron/pi-go/blob/660b916773cf40e96b384ac8fccaccaf5ae68e7c/internal/eval/eval.md manual evaluator. https://github.com/dimetron/pi-go/blob/660b916773cf40e96b384ac8fccaccaf5ae68e7c/ROADMAP.md lists switching models for plan/run. Original open #383 typed judgment explicitly excludes wiring; #390 gateway parsing, #391 provider options, #364 safety/visibility. Open PR #492 ad90a92220e51c0c2e4fbb4e1ea2573600e5f1d5 changes catalog/MODELS.md; #491 416532baecf555f708aa522986a7530609c6bf52 changes gateway route/test (changed-file evidence, not full behavioral proof). No equivalent C traced. Self-improvement article documents maintainer dogfood outside runtime boundary.

## Function ownership
- S1 disposition: NO_TARGET — ADK and worker model owns tool loop; https://github.com/dimetron/pi-go/blob/660b916773cf40e96b384ac8fccaccaf5ae68e7c/internal/agent/agent.go
- S2 disposition: DEFER — coordinator disjoint scope/scheduling; https://github.com/dimetron/pi-go/blob/660b916773cf40e96b384ac8fccaccaf5ae68e7c/internal/tui/run.go#L230-L296
- S3 disposition: DEFER — corrective work commitments/checklist; https://github.com/dimetron/pi-go/blob/660b916773cf40e96b384ac8fccaccaf5ae68e7c/internal/tui/run.go#L953-L1007
- S3* disposition: DEFER — separately spawned reviewer verdict, relay trust caveat; same run source.
- S4 disposition: P0 — external future model change, not current failure; native listing, manual switching and eval do not trace autonomous future-role closure.
- S5 disposition: NO_TARGET — user preflight override/config not ultimate identity loop; intended omission UNKNOWN.
- Priority rationale: S4 has concrete prospective disturbance and real spawn/outcome seams. A functions already agent owned; S5 lacks in-boundary authority.

## Capability priority
- Target transition: S4=— -> S4=C
- P0: Opt-in future transition for next serial /run task coordinator; developer-composed autonomous actor chooses retain or preauthorized same-provider candidate from dated external evidence, actual spawned model pinned, outcome returned before later run.
- P1 dependencies: Verify lifecycle evidence, provider routing and actual child attribution; enforce allowlist, expiry and immutable run/retry pin; native tests and matched evaluation.
- P2 optional: NONE
- Proposed C construction: Dated provider evidence or explicit source notice; configured decision actor; trusted run-scoped override via actual SpawnOpts.Model; terminal outcome receipt consumed at next adaptation decision. No global config mutation, worker/reviewer scope unchanged.
- C sufficiency falsifier: Already shipped equivalent owner/effect/feedback path, or selected model not actually spawned or outcome not returned.
- Scenario basis: HYPOTHETICAL
- Proposal-stage decision: GO
- Research disposition: NEEDS_EVIDENCE
- Proposed validation: Native fixtures with alternate lawful choices, missing actor, revoked/stale evidence, actual child model and terminal feedback, retry pin and unchanged global config; later matched eval.
- Validation state: NOT_RUN
- Proposal falsifier: Actor cannot change actual later coordinator or receive terminal result, or equivalent existing C is verified.

## Parallel contribution-on-top review
- Evaluation object: Prospective model compatibility and lifecycle transition for next serial /run task coordinator only.
- Existing-work overlap: Catalog refresh, role resolver, manual selection, spec preflight, manual eval; #383 excludes decision wiring.
- Our on-top contribution: Developer-composable prospective actor, validated run-scoped model override and actual returned outcome.
- Incremental benefit: HYPOTHETICAL — continuity before retirement, no silently changed defaults.
- Decision scope: GO design only; no empirical superiority or adoption.

## Implementation options
Manual warning/config switch baseline; fixed retry fallback is current recovery; proposed scoped transition enables autonomous owner. No extra service. Native /run, config and subagent tests; make test-unit, later make eval-run with budget.

## Specification and domain alternatives
No semantic change proposed; human dogfood and generic memory are not automatically S4. MIT fork research only after RESUME and separate implementation instruction.

## Cost experiment
- Cost status: NOT_MEASURED
Matched pinned spec/manual vs constructor with same notice and model set; record actual spawn, gate verdict, quality, latency, cost and human interventions, integration and maintenance.

## Delivery and publication
- Result: NEEDS_EVIDENCE
- External issue: DRAFT — NOT PUBLISHED
- Working fork: opensiro-contributions/pi-go
- Case: .opensiro/issues/s4-next-run-model-transition-20261201/
No public proposal ready: owner PAUSE, fork Issues disabled, history/native payload gates unrun. No implementation or grade change; AI-assisted, no independent review.
