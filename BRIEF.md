# Deep Research Benchmark — Project Brief

**Purpose of this document:** Captures decisions and context from a prior
planning session in the sister project (`deep-research-skill`) so the GSD
new-project workflow in THIS repo can skip re-deciding what's already
settled and focus questioning on what's still open.

**How to use this:** Read this document first, then run the full interactive
`/gsd-new-project` workflow. Treat the "Decided" section as already-settled
(do not re-question it). Treat the "Open Questions for Questioning Phase"
section as the starting agenda for the deep questioning step.

---

## What We're Building

A standardized, generalizable benchmark harness for deep research tools.

The harness takes a `(query, report)` pair as input and returns a
multi-dimensional quality score. It's designed to evaluate any deep research
tool — our own `deep-research-skill` (sister repo), Perplexity Deep Research,
Gemini Deep Research, ChatGPT Deep Research, Claude Deep Research, Feynman,
and any open-source deep research project — using a single consistent
methodology.

The benchmark is a **standalone product**, not a sub-module of the
deep-research-skill. It lives in its own repo so it can be advertised
independently as a portfolio piece, and so other deep research tool builders
can use it without pulling in the skill.

---

## Why This Exists

The sister project `deep-research-skill` has reached a point where we want to
optimize its model configuration and parallelization strategy for cost and
speed — but we have no rigorous way to measure whether a change preserves
research quality. A cheaper model that degrades synthesis quality would be a
regression disguised as an improvement.

Before running those optimization experiments, we need:

1. A measurable definition of "quality" that covers all the dimensions we
   care about
2. A reproducible harness that produces comparable scores across runs
3. A standardized test set with enough variety to stress-test different
   aspects of a deep research tool

This benchmark delivers all three. Once it exists, we can use it to compare
model configurations in the sister repo (a separate phase of work, tracked
in the sister repo's roadmap) AND to compare our tool against competitors.

---

## Scope

**In scope (Phase A — this repo):**

- Research existing deep research benchmarks to determine what's reusable
- Design a scoring methodology covering factual accuracy, source quality,
  completeness, synthesis quality, and actionability
- Build the benchmark harness: input format, test query set, scoring
  modules, single entry point, report aggregation
- Validate the harness on at least one real deep research tool output
  (most likely `deep-research-skill` since we have full access to it)

**Out of scope for Phase A (deferred to Phase B, tracked in sister repo):**

- Using the harness to optimize `deep-research-skill` model configurations
- Running head-to-head benchmarks of our skill vs competitors
- Task decomposition and parallelization experiments in the skill

Phase B cannot start until Phase A is complete, because Phase B depends on
the harness this repo produces.

---

## Decided

These are locked decisions from the prior session. Do not re-question them
unless the user explicitly reopens a topic.

### Quality dimensions (all measured, priority listed)

1. **Factual accuracy** — claims in the report are true and verifiable.
   This is the highest priority. A report that fabricates facts is
   worthless regardless of how well-written it is.
2. **Source quality** — sources are authoritative and primary. No Reddit
   posts, no AI-generated blog spam, no low-credibility aggregators.
3. **Completeness** — the report covers the topic thoroughly. Missing
   major perspectives or angles is a failure.
4. **Synthesis quality** — ideas are connected across sources, patterns
   are identified, the report adds value beyond a source dump. The whole
   point of deep research is that the researcher synthesizes; if the
   output is just a list of findings, the researcher has failed their job.
5. **Actionability** — the reader can make decisions based on the report.
   Lowest priority of the five, but still important. When evidence is
   split, the report should say so and quantify the split rather than
   punt.

All five dimensions must be measured. An "improved" configuration is one
that improves some without regressing any.

### Input format

The benchmark accepts `(query, report)` pairs.

- `query` — the research question posed to the tool being benchmarked
- `report` — the tool's output, normalized into a standardized report
  format (schema TBD in questioning phase)

If a tool doesn't natively output a clean report, the USER is expected to
write a thin wrapper that converts the tool's raw output into the
standardized format. That wrapper is the user's responsibility — it is
NOT the benchmark's job to adapt to arbitrary tool outputs. This keeps
the benchmark simple and tool-agnostic at the interface layer.

### Tools to benchmark

The benchmark must produce comparable scores for reports from:

- `deep-research-skill` (sister repo — our own tool)
- Perplexity Deep Research
- Gemini Deep Research
- ChatGPT Deep Research
- Claude Deep Research
- Feynman (open source)
- Other open-source deep research projects discovered during research phase

Actually running these other tools is an ongoing concern — most are web
UIs without public APIs. Handling that is an open question (see below).

### Test query types

The benchmark includes at least three categories of test queries:

1. **Needle-in-haystack** — niche, specific facts that can only be found
   through real deep research. This category distinguishes genuine deep
   research from LLM training-data regurgitation.
2. **Known-good answer** — queries with reference answers for exact or
   semantic matching against the report's claims.
3. **Open-ended** — queries with no single correct answer; compared
   qualitatively and quantitatively across tools using LLM-as-judge with
   a rubric.

### Scoring approach

- **LLM-as-judge** for the open-ended dimensions: synthesis quality,
  completeness, actionability, source quality. These require reasoning
  over long-form text against a rubric. Traditional code can't do this.
- **Programmatic scoring** for the dimensions that have clean
  measurements: needle-in-haystack exact/semantic match, source URL
  credibility checks, citation verification.
- Where applicable, reuse proven patterns from the sister repo's Phase
  7.5 VERIFY citation verification logic.

### Architecture principles

- **Single entry point.** One command or function runs the full benchmark
  suite end-to-end.
- **Ensemble of modules.** Multiple scoring modules compose into the
  final result, not one monolithic scorer.
- **Parallelize independent work, pipeline sequential work.** The
  architecture should cleanly separate what can run in parallel from
  what must run sequentially.
- **No external paid APIs.** The benchmark runs on Claude Code's native
  model access using the user's existing Claude subscription quota.
  End users should not need API keys for anything external.
- **No agent teams.** Use parallel Claude Code instances via `claude -p`
  subprocesses if multi-agent parallelism is needed. Agent teams were
  unreliable in prior testing.
- **Standalone repo.** This repo is a self-contained product. It does
  not depend on the sister `deep-research-skill` repo.

### Installation and usage model

- User clones this repo
- User runs the benchmark via Claude Code in the repo directory
- The user's own Claude Code subscription quota powers any LLM judging
- No paid APIs, no external services, no additional setup steps beyond
  cloning

---

## Open Questions for Questioning Phase

These are NOT decided. The GSD questioning phase should explore these
before moving to requirements definition.

1. **Implementation language/stack.** Python? Node.js? Bash? A
   Markdown-defined Claude Code skill like the sister repo? The sister
   uses Python validation scripts plus Markdown methodology plus Bash
   deploy tooling — that hybrid works but is unusual. What's the right
   stack for a benchmark harness?

2. **Invoking competitor tools.** Most deep research tools are web UIs
   without public APIs. Options:
   - Manual input (user runs the tool, pastes the report into the
     benchmark)
   - Browser automation (Playwright / Chrome MCP)
   - Official APIs where they exist (Perplexity has one, Gemini has one)
   - A mix of the above
   What's the right starting approach? Can we defer this decision and
   start with manual input only?

3. **Which LLM to use as judge.** Claude, obviously, but which model?
   Opus 4.6 for best judgment quality? Sonnet 4.6 for cost? Haiku 4.5
   for rapid iteration? This is itself a benchmarkable question — the
   benchmark could test its own judge models. How should we approach
   the circularity?

4. **Specific benchmark queries.** What's the v1 starter set? This
   depends heavily on the research phase findings — we may be able to
   reuse queries from existing academic benchmarks (LongBench, FreshQA,
   BrowseComp, HotpotQA, etc.).

5. **Research existing benchmarks first.** This is the highest-priority
   question for the research phase. Possibilities:
   - Good existing deep research benchmark already exists → we build on
     top of it
   - Existing benchmarks are partially useful → we extend / extract
     what's reusable
   - No good existing benchmark → we design from scratch using research
     papers as guidance
   The research phase should figure out which of these is true.

6. **Standardized report format.** What's the schema? Markdown with
   specific sections? JSON with typed fields? How strict? What fields
   are required vs optional? How do we handle citations?

7. **Reproducibility and determinism.** LLM-as-judge is inherently
   non-deterministic. How do we handle run-to-run variance? N trials
   with averaging? Seeded sampling? What's acceptable variance?

8. **Statistical validity.** How many trials per benchmark to be
   confident in results? Inter-rater reliability between judge models?
   Confidence intervals on reported scores?

9. **Cost model.** Running the full benchmark suite will consume Claude
   tokens. What's the expected cost per run, and is that acceptable for
   end users on typical subscriptions?

10. **UI/reporting.** How does the benchmark present results? Plain
    Markdown? JSON? A terminal dashboard? A static HTML report?

---

## Relationship to Sister Repository

This repo is developed alongside `MuhsinunC/deep-research-skill`
(local path: `~/Documents/Muhsinun/Projects/GitHub/deep-research-skill`).

**Why they're separate repos:**

- The benchmark is a standalone product with independent value
- Separating concerns keeps each repo focused
- Two repos = two portfolio pieces with independent visibility
- The benchmark can be used by third parties who don't use our skill

**What we can reuse from the sister repo:**

- `skill/reference/methodology.md` — Phase 7.5 VERIFY citation
  verification logic is a proven, working starting point for the
  factual-accuracy scoring module
- `notes/benchmarks/model-ab-test/analysis.md` — prior small-scale
  Opus vs Sonnet A/B test (not a full benchmark, but informs our
  expectations)
- Testing and validation patterns in `skill/scripts/`

**What the sister repo is waiting on us for:**

The sister repo's `notes/ROADMAP.md` lists Phase B (model optimization
and parallelization experiments) as blocked until this benchmark repo
delivers a working harness. Phase B consumes this repo's output, not
the other way around.

---

## Workflow Expectations

This repo follows the same Claude Code + GSD workflow as the sister:

- `CLAUDE.md` in the repo root for workflow rules and gotchas (to be
  generated at end of `/gsd-new-project`)
- `.planning/` directory for GSD state (PROJECT.md, REQUIREMENTS.md,
  ROADMAP.md, config.json, research outputs)
- Public repo, no license file yet, atomic commits, main branch

---

## Last Updated

Initial draft: 2026-04-10, captured from prior session in the sister
repo (`deep-research-skill`). Updated as the project progresses through
GSD phases.
