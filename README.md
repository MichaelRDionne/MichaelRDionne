# Michael R Dionne

**Board-Certified Psychiatric Nurse Practitioner | Clinical AI workflow automation | Healthcare ops tooling | Human-in-the-loop AI systems**

![Board-Certified Psychiatric NP](https://img.shields.io/badge/BOARD--CERTIFIED_PSYCHIATRIC_NP-0F766E?style=for-the-badge&labelColor=134E4A)
![Clinical AI](https://img.shields.io/badge/Clinical_AI-1D4ED8?style=for-the-badge&labelColor=1E3A8A)
![Healthcare Ops](https://img.shields.io/badge/Healthcare_Ops-9A3412?style=for-the-badge&labelColor=7C2D12)
![No PHI in Any Repo](https://img.shields.io/badge/No_PHI_in_Any_Repo-15803D?style=for-the-badge&labelColor=166534)
![Human in the Loop](https://img.shields.io/badge/Human_in_the_Loop-B45309?style=for-the-badge&labelColor=92400E)

I'm a psychiatric nurse practitioner who writes code. By day I see patients. The rest of the time I build the tools I wish my workday came with: a script that accounts for every archive entry and identifies files that could not be processed, a canary that catches an AI transcript quietly swapping "clozapine" for "close a pin," and a test harness that scores prompt edits the way a test suite scores code edits.

Canonical clinical-AI research mirrors live under **[ReforgePsychiatry](https://github.com/ReforgePsychiatry)** (Reforge Clinical AI Research).

The thread through all of it is simple. AI should carry the busywork, and the human keeps the final call. Most of what I publish here is about making that rule enforceable instead of aspirational.

Every README in this portfolio opens in plain language and gets more technical as you scroll.

## Start here

Seven repos carry most of the signal:

- **[psychbench](https://github.com/MichaelRDionne/psychbench)** — longitudinal psychiatric record reconciliation benchmark (`v0.2.0`): 20 fully fictional 5-artifact synthetic charts (`10` public `dev` + `10` private SHA-256-committed `held_out`) testing stale MAR drift, ASR phonetic substitution, monitoring prerequisites, abstention, and prompt injection under fail-closed safety gates.

- **[prompt-eval-harness](https://github.com/MichaelRDionne/prompt-eval-harness)** — tests for prompts. Edit a prompt and a fixed set of checks tells you whether the output got worse, before anyone has to eyeball a diff. In the demo, an AI answer that *reads better* than the correct one scores 9%, because it dropped an error code, invented a cause, and blurred the one number that mattered. A weekly job scores a live model and publishes the results, untouched, to a [public dashboard](https://michaelrdionne.github.io/prompt-eval-harness/).

- **[caption-canary](https://github.com/MichaelRDionne/caption-canary)** — catches machine transcripts that fail silently: fluent output with the domain vocabulary quietly replaced by phonetic soundalikes ("close a pin" for clozapine). Scores output against the domain vocabulary its topic predicts, with collision shields for sibling drug classes and strict non-zero exits for unhandled acoustic drift. Stdlib only.

- **[tremor-ruler](https://github.com/MichaelRDionne/tremor-ruler)** — experimental smartphone-video tremor quantification with coin calibration (US quarter) and explicit refusal gates when footage cannot support a number. Not a medical device; no diagnostic or screening claims.

- **[aims-ruler](https://github.com/MichaelRDionne/aims-ruler)** — sibling to `tremor-ruler` for irregular movement across the seven AIMS anatomical domains (Items 1–7, `v0.1.3`). Runs full-FPS MediaPipe kinematics with hard-cut/fade masking, rhythmic-tremor flagging, and strict `not_visible` gates for off-camera anatomy, paired with an optional high-FPS peak-burst VLM observer (`gemini-2.5-pro` / `gpt-4.1` gated by `AIMS_RULER_PUBLIC_DIRS` + `--attest-public-non-phi`, plus offline `Qwen3-VL-8B` via `llama.cpp`).

- **[clinical-agent-skills](https://github.com/MichaelRDionne/clinical-agent-skills)** — generalized, pseudonymized agent rulebook and change-control patterns for human-supervised workflows. Every hard rule ships with the incident pattern that motivated it. MIT — fork and adapt.

- **[clinical-note-eval](https://github.com/MichaelRDionne/clinical-note-eval)** — gold-label extraction eval for psych visit notes. A wrong dose is a fail. 40 synthetic notes (cases 1–10 authored by a board-certified PMHNP; cases 11–40 synthetic expansion), formulation- & depot-aware dose guardrail, no real patients.

## Selected writing

**[When Not to Use a Model](when-not-to-use-a-model.md)** — Most writing about AI in healthcare argues over which model to reach for. The judgment that has paid off most for me is knowing when to take the model out of a step entirely. Three cases from my own workflow where I replaced an LLM with a deterministic local script — [records intake](https://github.com/MichaelRDionne/intake-manifest), batch registration, and the silent-transcript problem behind [caption-canary](https://github.com/MichaelRDionne/caption-canary) — with an honest account of what that cost, where it was the wrong call, and where the model stayed. The decision rule: prompts express intent, scripts express contracts.

## Proof it runs

[![prompt-eval-harness tests](https://github.com/MichaelRDionne/prompt-eval-harness/actions/workflows/tests.yml/badge.svg)](https://github.com/MichaelRDionne/prompt-eval-harness/actions/workflows/tests.yml)
[![caption-canary tests](https://github.com/MichaelRDionne/caption-canary/actions/workflows/tests.yml/badge.svg)](https://github.com/MichaelRDionne/caption-canary/actions/workflows/tests.yml)
[![tremor-ruler tests](https://github.com/MichaelRDionne/tremor-ruler/actions/workflows/tests.yml/badge.svg)](https://github.com/MichaelRDionne/tremor-ruler/actions/workflows/tests.yml)
[![aims-ruler tests](https://github.com/MichaelRDionne/aims-ruler/actions/workflows/tests.yml/badge.svg)](https://github.com/MichaelRDionne/aims-ruler/actions/workflows/tests.yml)

- Runnable Python demos with public unit tests and GitHub Actions checks.
- A [weekly automated eval with a public results dashboard](https://michaelrdionne.github.io/prompt-eval-harness/), a static-site build, and consulting-review visuals.
- Public safety boundary: **no PHI in any repo** — see **Data provenance & safety boundary** below.
- Fast review path: [`docs/portfolio-overview.md`](docs/portfolio-overview.md) · Walkthrough: [`docs/portfolio-walkthrough.md`](docs/portfolio-walkthrough.md) · Status: [`docs/portfolio-status.md`](docs/portfolio-status.md) · Learning shortlist: [`docs/repo-learning-shortlist.md`](docs/repo-learning-shortlist.md)

## Visual showcase

<a href="https://github.com/MichaelRDionne/prompt-eval-harness">
  <img width="31%" src="https://raw.githubusercontent.com/MichaelRDionne/prompt-eval-harness/HEAD/assets/demo.gif" alt="Prompt eval harness demo" />
</a>
<a href="https://github.com/MichaelRDionne/ai-site-build-showcase">
  <img width="31%" src="https://raw.githubusercontent.com/MichaelRDionne/ai-site-build-showcase/HEAD/assets/site-build-dashboard-preview.svg" alt="Static-site build dashboard preview" />
</a>
<a href="https://github.com/MichaelRDionne/medical-ai-consulting-playbook">
  <img width="31%" src="https://raw.githubusercontent.com/MichaelRDionne/medical-ai-consulting-playbook/main/assets/consulting-review-matrix.svg" alt="Medical AI consulting playbook visual" />
</a>

## The rest of the shelf

- **[claude-commands](https://github.com/MichaelRDionne/claude-commands)** — seven general-purpose Claude Code slash commands, the domain-neutral layer to clinical-agent-skills. Captain-mode delegation: the root stays mechanical on whatever model the session is on, and a judge subagent writes the plan and the verdict. Lacuna prompting, which hunts for the structurally missing option instead of asking a model to "be creative." Lean-by-default effort control that spikes when the task gets hard and comes back down after. Pre-flight red-teaming. Authenticated-session relay prompts for work that has to happen inside a real logged-in browser. Report-first workspace housekeeping. No-execution quarantine vetting of untrusted repos. MIT — copy the files you want.

- **[intake-manifest](https://github.com/MichaelRDionne/intake-manifest)** — prove every file in an archive was accounted for, or fail loudly. One explicit status per file — processed, flagged, or failed — and a tripwire that refuses any manifest whose record count doesn't match the archive. `--strict` turns a silent gap into a non-zero exit. The deterministic-intake case from *When Not to Use a Model*.

- **[ai-site-build-showcase](https://github.com/MichaelRDionne/ai-site-build-showcase)** — case-study gallery of AI-assisted website and app builds, including two live shipped sites (deliberately unnamed) and a synthetic operations dashboard.

- **[medical-ai-consulting-playbook](https://github.com/MichaelRDionne/medical-ai-consulting-playbook)** — checklists and templates for deciding whether an AI workflow belongs in a clinic at all: PHI safety, human-review design, model evaluation, and sanitized examples of the clinic-day automation suite I run in my own practice.

## Work you can verify

- [Longitudinal benchmark](https://github.com/MichaelRDionne/psychbench)
  — `v0.2.0` pilot: 10 public 5-artifact `dev` charts + 10 private SHA-256-committed `held_out` charts with Wilson 95% CIs and paired McNemar exact tests.

- [AI evaluation](https://github.com/MichaelRDionne/prompt-eval-harness)
  — Compare baseline and hardened prompts against deterministic checks,
  including the 30-case `frontier_v2.jsonl` suite (offline/on-demand) and
  critical-failure gating. Weekly automated live CI tracks the 10-case `v1` series.

- [Clinical evaluation](https://github.com/MichaelRDionne/clinical-note-eval)
  — 40 entirely synthetic psychiatric notes (`20 dev`, `20 held_out`)
  scoring dose errors, omissions, and hallucinations with offline CI.

- [Agent safeguards](https://github.com/MichaelRDionne/clinical-agent-skills)
  — Inspect the approval rules, escalation boundaries, and executable
  `reference/approval_gate.py` behind human-supervised AI workflows.

- [Consulting assessment](https://github.com/MichaelRDionne/medical-ai-consulting-playbook)
  — Reproducible fictional vendor assessment with automatic **NO-GO**
  enforcement on any critical failure or dose error.

- [Clinical FHIR triage service](https://github.com/MichaelRDionne/clinical-fhir-triage-service)
  — Containerized FastAPI service enforcing ASR canary, dose-range,
  prompt-injection, and operator-approval gates on synthetic FHIR R4
  Bundles, with OpenAPI schema and latency benchmarks.

- [Movement analysis](https://github.com/MichaelRDionne/tremor-ruler)
  — Experimental measurement of rhythmic movement with explicit
  signal-quality checks. No diagnostic or screening claims.

- [Irregular movement analysis](https://github.com/MichaelRDionne/aims-ruler)
  — Multi-region AIMS Items 1–7 kinematics with cut/fade masking,
  off-camera `not_visible` gating, rhythmic-tremor separation, and
  optional high-FPS burst VLM observer. No diagnostic claims.

Roadmap detail: [`docs/current-build-roadmap.md`](docs/current-build-roadmap.md) · automated weekly maintenance rules: [`docs/weekly-portfolio-maintenance.md`](docs/weekly-portfolio-maintenance.md)

## How I work

- I know the clinical workflow from the inside, which helps me spot where AI should support judgment rather than replace it.
- I build small proof-of-concept tools first, then evaluate whether they reduce ambiguity, save time, or create new risk.
- I treat synthetic data, auditability, and escalation rules as product requirements, not afterthoughts.
- I like small tools that turn messy work into clear queues, summaries that show their uncertainty, and lightweight prototypes that prove an idea before a team overbuilds it.
- I am especially interested in AI systems for healthcare operations, clinician productivity, and workflow evaluation.

## Data provenance & safety boundary

- **No PHI in any repository:** Zero patient data, private clinical records, production credentials, private operational exports, or vendor-specific internal workflows appear anywhere in this portfolio or in [`ReforgePsychiatry`](https://github.com/ReforgePsychiatry).
- **Synthetic & fictional datasets (`psychbench`, `clinical-note-eval`, `clinical-fhir-triage-service`, `prompt-eval-harness`, `caption-canary`, `intake-manifest`):** Written from scratch with fictional records and transcripts.
- **Public non-PHI research media & self-recording (`aims-ruler`, `tremor-ruler`):** No videos or frames are committed to GitHub. Local exploratory runs used publicly available clinical-trial demonstration clips (`aims-ruler`, gitignored) and a single author self-recording (`tremor-ruler`, unversioned). Neither repository is a medical device or clinical validation study.
- **Generalized workflow patterns (`clinical-agent-skills`, `medical-ai-consulting-playbook`):** Pseudonymized engineering patterns and educational checklists — not legal/HIPAA advice or a BAA. Full internal versions stay private.
