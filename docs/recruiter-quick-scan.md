# Clinical AI & Safety Verification Overview

## Research & Engineering Focus

- Deterministic evaluation harnesses for clinical and high-stakes LLM workflows
- Longitudinal psychiatric record reconciliation and medication safety gates
- Silent failure detection (ASR phonetic drift, archive completeness, prompt injection)
- Human-in-the-loop approval boundaries and fail-closed audit logging

## Proof Points

- Built 100% synthetic clinical workflow benchmarks and safety-gate services instead of publishing sensitive clinical material.
- Created care-coordination routing examples that separate operational tasks from clinician review.
- Wrote a clinical AI safety playbook with PHI boundaries, workflow intake, and model-evaluation checklists.
- Maintained automated CI and public scorecards across core evaluation repositories.

## Technical Themes

- How AI can reduce documentation burden without making autonomous clinical decisions.
- How to evaluate LLM outputs in workflows where missing context or formulation differences matter.
- How to build synthetic verification suites that prove safety properties without exposing PHI.
- How clinical domain judgment shapes deterministic guardrails in AI workflow design.
