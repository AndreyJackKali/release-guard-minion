# ReleaseGuard Minion

[![ReleaseGuard Minion CI](https://github.com/AndreyJackKali/release-guard-minion/actions/workflows/ci.yml/badge.svg)](https://github.com/AndreyJackKali/release-guard-minion/actions/workflows/ci.yml)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](./LICENSE)

An inspectable, permission-gated **Repository & Web3/OSS Release Readiness Auditor Agent** built directly on **OpenMinion 0.1 (`openminion` Python SDK)** for **Cortensor Hackathon #5**.

- **Live Interactive Showcase (GitHub Pages):** [andreyjackkali.github.io/release-guard-minion](https://andreyjackkali.github.io/release-guard-minion/)
- **78s HD Demo Video (1280×720 H.264):** [`docs/demo.mp4`](https://andreyjackkali.github.io/release-guard-minion/demo.mp4)
- **1-Page Printable Judge Brief & Rubric Scorecard:** [`judge-brief.html`](https://andreyjackkali.github.io/release-guard-minion/judge-brief.html)
- **Building Blocks Tested & OpenMinion `0.1.24` Findings:** [`FINDINGS.md`](./FINDINGS.md) — **4 original upstream issues** ([#881](https://github.com/openminion/openminion/issues/881), [#882](https://github.com/openminion/openminion/issues/882), [#883](https://github.com/openminion/openminion/issues/883), [#884](https://github.com/openminion/openminion/issues/884)) + **2 upstream bug-fix PRs** ([PR #885](https://github.com/openminion/openminion/pull/885), [PR #886](https://github.com/openminion/openminion/pull/886))!

## What It Does

ReleaseGuard Minion audits any local Git repository for release readiness across documentation, licensing, CI/CD & tests, and secret hygiene — then emits a structured `ReleaseAuditReport`, optionally writes a signed-off `RELEASE_BRIEF.md` artifact, and blocks destructive git tagging unless explicitly approved.

Every step runs through OpenMinion's canonical local-first runtime with full operator visibility:

- **Risk-tiered `@tool` contracts** (`openminion.tool`):
  - `inspect_repo_manifest` (`min_scope="READ_ONLY"`, `idempotent=True`) — auto-allowed under default policy
  - `inspect_ci_and_tests` (`min_scope="READ_ONLY"`, `idempotent=True`) — auto-allowed under default policy
  - `scan_secret_hygiene` (`min_scope="READ_ONLY"`, `idempotent=True`) — auto-allowed under default policy
  - `write_release_brief` (`WRITE_SAFE`, `idempotent=True`) — policy-gated; requires approval via `approval_callback`
  - `create_release_tag` (`dangerous=True`) — destructive; denied by default unless `--allow-tag` is explicitly enabled
- **Approval Gate + Decision Ledger**: Every policy confirmation is intercepted by `ReleaseApprovalGate` and logged with tool name, arguments, approval ID, decision, and reason.
- **Durable Sessions**: Uses deterministic per-repository `session_id` (`release-guard-<repo-slug>`) stored in OpenMinion's SQLite state store so follow-up audits preserve context.
- **Portable Memory (`openminion.MemoryBundle`)**: Exports audit findings and check outcomes as a versioned `MemoryBundle` JSON snapshot alongside the brief.
- **Bounded Delegation (`openminion.subagent`)**: Supports a read-only security-hygiene child subagent with explicit timeout and tool allowlist (with a documented workaround for OpenMinion's `subagent()` `agent_id` inheritance bug).
- **Runtime Diagnostics & Streaming**: Exposes `APIRuntime.runtime_posture()`, `capability_report()`, `runtime_self_model()`, `submit_turn()` streaming chunks, and per-turn token/tool telemetry (`result.stats`).

## Provider-Neutral Setup

ReleaseGuard Minion never hardcodes a provider or API key. Configure any supported OpenMinion provider (e.g., Cortensor Portal, Groq, Gemini, OpenRouter, Ollama, OpenAI, or a custom OpenAI-compatible endpoint):

```bash
# Example: Cortensor Portal
export CORTENSOR_API_KEY="..."
openminion setup --provider cortensor-portal --model oss-20b --no-chat

# Example: Groq / Gemini / OpenRouter (free tiers available)
export GROQ_API_KEY="..."
openminion setup --provider groq --model llama-3.3-70b-versatile --no-chat

# Verify provider readiness
openminion doctor --check-turn
```

## Quick Start

```bash
pip install -e .

# Audit a repository (read-only tools auto-run; write brief requires approval; tag denied)
release-guard audit /path/to/repo --output-brief ./RELEASE_BRIEF.md --memory-out ./audit-memory.json

# Inspect OpenMinion runtime posture, capabilities, and self-model
release-guard diagnostics

# Run the full test suite (includes real OpenMinion 0.1.24 SDK integration + bug repros)
pytest -v
```
