# llm-eval

A command-line tool for systematically evaluating and comparing LLM responses across multiple providers.

## Purpose

Most AI engineers evaluate LLM output by feel — running a prompt, reading the response, and making a judgment call. This project replaces that with a repeatable, measurable process.

The goal is a CLI tool that:

- Accepts a suite of prompts (defined in a config file)
- Runs each prompt against one or more LLM providers (e.g. OpenAI, Anthropic, a locally-hosted model)
- Scores each response using a defined rubric — semantic similarity, factual accuracy via a judge prompt, response length, latency, and estimated cost
- Outputs a structured Markdown or JSON report comparing providers side-by-side

## Intended Use Cases

- Comparing model quality across providers before committing to one
- Regression testing prompts when upgrading a model version
- Benchmarking a locally-hosted model against a hosted API
- Building intuition for how prompt changes affect output quality

## What This Project Is Meant to Demonstrate

- Understanding of LLM evaluation beyond subjective review
- Prompt engineering and structured judge-prompt design
- Provider abstraction and multi-model reasoning
- CLI tooling and developer-facing tooling design
- Evaluation methodology as an engineering discipline

## Status

Work in progress. See issues and project board for planned milestones.
