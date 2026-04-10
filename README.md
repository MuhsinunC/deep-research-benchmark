# deep-research-benchmark

A standardized benchmark harness for evaluating deep research tools.

**Status:** Early development. Planning phase in progress.

## What this is

A tool for scoring the quality of a research report produced by any deep
research tool — our own [deep-research-skill](https://github.com/MuhsinunC/deep-research-skill),
Perplexity Deep Research, Gemini Deep Research, ChatGPT Deep Research, Claude
Deep Research, and open-source alternatives.

The benchmark measures research reports across five dimensions:

1. **Factual accuracy** — claims are true and verifiable
2. **Source quality** — sources are authoritative and primary
3. **Completeness** — topic covered thoroughly
4. **Synthesis quality** — ideas connected, patterns identified
5. **Actionability** — reader can make decisions from the report

## How it works (planned)

The benchmark takes a `(query, report)` pair and returns a multi-dimensional
quality score. The scoring combines programmatic checks (needle-in-haystack
matching, citation verification, source credibility) with LLM-as-judge
evaluation for open-ended dimensions.

## Why it exists

There's no standardized way to compare deep research tools quantitatively.
Without rigorous measurement, claims about which tool is "better" are just
opinions. This repo aims to fix that.

## Planning docs

See `BRIEF.md` for the current project brief and `.planning/` (once
generated) for requirements, roadmap, and research.

## Not yet implemented

Everything. This repo is in the planning phase.
