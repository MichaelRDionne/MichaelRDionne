# Current Build Roadmap

Near-term public build targets.

## PsychBench (Longitudinal Clinical Reconciliation)

- Expand `psychbench` from `v0.2.0` pilot (`10 dev` / `10` private SHA-256-committed `held_out` charts) to `v0.3` (`50+` charts) after publishing initial GA multi-provider `single-pass` vs `gated-loop` results.
- Keep all charts written from scratch with zero real-patient composites and zero PHI.

## Prompt Eval Harness

- harden the frontier suite so the baseline lands in a discriminating range, then settle the provisional 0.75 gate. The hardened prompt sits one test case from the ceiling: the live series clusters at 0.9615, with one run at 1.0. A suite where one test case separates a good run from a perfect one has little room left to show a regression or an improvement, and this item is the fix for that. Current rows, each with the baseline it ran against, are in `benchmarks/results.jsonl`.
- keep the weekly live eval and dashboard current (automated; watch for drift)

## AI Site Build Showcase

- add more visual examples
- add before/after iteration notes for each case study ([tracked in issue #1](https://github.com/MichaelRDionne/ai-site-build-showcase/issues/1))
- add one richer app-like workflow page

## Medical AI Consulting Playbook

- add more sample case reviews
- package a short executive briefing format

## Shipped since the last revision

- `aims-ruler` (`v0.1.3`): shipped multi-region irregular-movement kinematics across AIMS Items 1–7 with cut/dip-to-black masking, strict `not_visible` gates, rhythmic-tremor separation, peak-burst windowing, two-layer cloud-egress guard (`AIMS_RULER_PUBLIC_DIRS` + `--attest-public-non-phi` plus storage-location/device checks), streak-based head-ROI hysteresis, optional cloud/local VLM observer (`gemini-2.5-pro`, `gpt-4.1`, `local-qwen3-vl`, optional unbenchmarked `local-qwen4-moe`), 46 unit tests, and exploratory engineering evaluation on `n=6` public clinical-trial pairs (videos strictly excluded).

- `psychbench` (`v0.2.0`): shipped longitudinal 5-artifact psychiatric reconciliation benchmark (`10` public `dev` + `10` private SHA-256-committed `held_out` charts), parameterized clinical invariant gates, `verify_model_output()` closed-loop verifier, Anthropic/OpenAI/Gemini `eval` CLI, and Wilson 95% CIs + paired McNemar exact tests.
- `clinical-fhir-triage-service`: added brand-name, oral formulation-specific (`IR`/`SR`/`XL`/`ER`/`DR`), and fail-closed depot/LAI guardrail parity.
- `prompt-eval-harness`: shipped 30-case `frontier_v2.jsonl` (`15 dev`, `15 held_out`), critical-failure gating, mock-history isolation, and `docs/rejected-prompt-optimization.md`.
- `clinical-note-eval`: expanded to 40 synthetic notes (`20 dev`, `20 held_out`), added `omissions`/`hallucinated_meds`/`passed_safety_gate`, `--offline-demo`, and offline pytest CI.
- `clinical-agent-skills`: shipped executable `reference/approval_gate.py` with fail-closed JSONL decision trace and 10 unit tests.
- `medical-ai-consulting-playbook`: shipped reproducible fictional vendor assessment (`examples/fictional-vendor-assessment/VENDOR-ASSESSMENT.md`) with automatic NO-GO gate.
- The weekly eval broke and was repaired. A 1.0 release of the model SDK dropped `temperature` from the client signature, and an unpinned install picked it up mid-series, so the job raised a `TypeError` before any request went out. The setting moved to `extra_body` rather than being deleted — every live row in the results series was measured at temperature 0, and dropping it would have kept the job green while silently changing the measurement. The install is now pinned to the major version. The eval has produced a live row every week since, with no further breaks.
- The eval and test workflows moved to Node 24 action versions.
- Five agent skills and a session-handoff command were re-synced from their private originals, and the change-control skill gained a regression-harness gate.
- The captain command retracted its read-only-sandbox claim. A worker dispatched read-only edited three files in the live tree, twice reproduced, so the text now asks for structural containment and treats every dispatch as write-capable. That one was a correctness fix to advice other people are running.
- The site showcase's static gallery is live on GitHub Pages — linked from [portfolio status](portfolio-status.md).
- The consulting playbook's vendor-review template shipped as [`templates/vendor-review.md`](https://github.com/MichaelRDionne/medical-ai-consulting-playbook/blob/main/templates/vendor-review.md), closing the issue that tracked it. It had been sitting in the target list above for a month after the work was done.

## Removed from this roadmap

- The two workflow sandboxes (clinical queue triage, care-coordination routing) went private and are no longer public build targets.

## Portfolio Goal

Ship real increments to the public work. Each roadmap entry should end as inspectable commits in one of the repos above.
