# Building Blocks Tested & What We Learned — OpenMinion `0.1.24`

Prepared for **Cortensor Hackathon #5** (tested against `openminion==0.1.24`, commit `9204d66`, Python `3.12.3`).

## 1. OpenMinion Building Blocks Tested

| Building Block | SDK Surface Used | Outcome |
|---|---|---|
| **Runtime Lifecycle & Config** | `APIRuntime.from_config_path(...)`, `close()` | Works cleanly once `default_channel: "console"` is explicitly set (see Finding #4). |
| **Agent Execution & Structured Output** | `Agent(..., output_type=ReleaseAuditReport, forced_tools=...)` | Works for clean schemas; collides with raw-tool-markup heuristics if schema contains `status`+`summary` (Finding #1) and crashes on policy pause/denial (Finding #2). |
| **Risk-Tiered `@tool` Contracts** | `@tool(min_scope="READ_ONLY" \| "WRITE_SAFE", dangerous=True, idempotent=True)` | Strong, clear ergonomics; read-only tools auto-run while write/destructive tools reliably trigger policy enforcement. |
| **Policy & Human Approval Gates** | `approval_callback` (`ReleaseApprovalGate`) | Fail-closed single-use approval callback works reliably for gating `write_release_brief` and denying `create_release_tag`. |
| **Durable SQLite Sessions** | `session_id="release-guard-<repo-slug>"` | Persists across turns in isolated `.openminion/state/openminion.db`. |
| **Portable Memory** | `MemoryBundle`, `save_bundle()`, `load_bundle()` | Clean export/reload round-trip for versioned audit memory snapshots. |
| **Bounded Delegation** | `subagent(parent, tools=[...], timeout_seconds=...)` | Scoped tools + timeout work once `agent_id` is manually re-attached; fails silently on non-default profiles out of the box (Finding #3). |
| **Typed Streaming Turns** | `APIRuntime.submit_turn()` -> `RuntimeTurnHandle.stream()` + `result()` | Clean typed streaming events and structured telemetry (`result.stats`). |
| **Runtime Diagnostics & CLI** | `runtime_posture()`, `capability_report()`, `runtime_self_model()`, `openminion doctor --json` | Rich introspection data; CLI piping triggers `BrokenPipeError` and `--json` emits noisy `INFO` stderr logs (Finding #5). |

---

## 2. Reproducible Bugs & Rough Edges Found (Upstream Issues, Fix PRs & Automated Pytest Repros)

### Upstream Contributions Filed on `openminion/openminion`

| Finding | Upstream Issue | Upstream Bug-Fix PR | Verification |
|---|---|---|---|
| **#1 (High)** Raw-tool-markup false positive on `status`+`summary` JSON | [openminion/openminion#884](https://github.com/openminion/openminion/issues/884) | — (minimal repro + fix design) | `pytest -v tests/test_openminion_findings.py -k test_finding_1` |
| **#2 (High)** `Agent(output_type=BaseModel)` crashes on policy confirmation pause/denial | [openminion/openminion#883](https://github.com/openminion/openminion/issues/883) | — (minimal repro + fix design) | `pytest -v tests/test_openminion_findings.py -k test_finding_2` |
| **#3 (High)** `subagent()` silently drops `parent.agent_id` | *(tracked upstream)* | [openminion/openminion#732](https://github.com/openminion/openminion/pull/732) *(existing community PR)* | `pytest -v tests/test_openminion_findings.py -k test_finding_3` |
| **#4 (Medium)** Missing `default_channel` breaks minimal configs | [openminion/openminion#874](https://github.com/openminion/openminion/issues/874) | [openminion/openminion#864](https://github.com/openminion/openminion/pull/864) *(existing community PR)* | `pytest -v tests/test_openminion_findings.py -k test_finding_4` |
| **#5a (Medium)** CLI `BrokenPipeError` caught as internal error (`exit 1`) | [openminion/openminion#881](https://github.com/openminion/openminion/issues/881) | **[openminion/openminion#885](https://github.com/openminion/openminion/pull/885)** *(36/36 tests PASS)* | `openminion tools list \| head -n 5` |
| **#5b (Medium)** `openminion doctor --json` emits ~10 KB `INFO` stderr logs | [openminion/openminion#882](https://github.com/openminion/openminion/issues/882) | **[openminion/openminion#886](https://github.com/openminion/openminion/pull/886)** *(29/29 tests PASS)* | `openminion doctor --check-turn --json` |

Every SDK finding below (#1–#4) has an automated deterministic reproduction test in [`tests/test_openminion_findings.py`](./tests/test_openminion_findings.py) passing against `openminion==0.1.24`:

```bash
pytest -v tests/test_openminion_findings.py
```

### Finding #1 (High) — Structured JSON Output Misclassified as Raw Tool Markup
- **Location:** `src/openminion/modules/brain/loop/tools/postprocess/rules.py:117-135` and `src/openminion/modules/brain/loop/tools/no_tool.py:487-522`
- **Actual behavior:** `_looks_like_unexecutable_tool_payload_text()` flags **any** JSON object containing `"status"` + `"summary"` (or `"ok"` + `"summary"`) as raw tool-result markup. After a successful tool call, `_repair_raw_tool_payload_final_text()` discards the valid structured JSON response, injects a retry prompt demanding plain text, exhausts retries, and returns `"result: the model emitted raw tool markup..."`, breaking `Agent(output_type=BaseModel)`.
- **Repro:** `pytest -v tests/test_openminion_findings.py -k test_finding_1`
- **Recommended fix:** Narrow raw-tool-envelope detection to OpenMinion-specific envelope keys (`tool_name`, `tool_call_id`, `bytes_written`, `returned_length`) and/or skip raw-markup stripping when structured `output_type` is active.

### Finding #2 (High) — `Agent(output_type=BaseModel)` Crashes on Policy Confirmation Pause & Denial
- **Location:** `src/openminion/api/agent.py:362-382` (line `370`)
- **Actual behavior:** When an `Agent` with `output_type=BaseModel` invokes a policy-gated tool:
  - Without `approval_callback` (documented `thread_id` resume flow), the runtime returns `metadata["respond_kind"] == "policy_confirmation_prompt"` with plain-text `"Policy confirmation required..."`. Line `370` runs `self._coerce_output(reply_text)` unconditionally and raises `AgentOutputValidationError`, preventing the caller from receiving `result.thread_id` to resume!
  - When `approval_callback` returns `False`, `"Confirmation denied. The action was not run."` also raises `AgentOutputValidationError`.
- **Repro:** `pytest -v tests/test_openminion_findings.py -k test_finding_2`
- **Recommended fix:** Bypass `_coerce_output()` when `metadata.get("respond_kind") in {"policy_confirmation_prompt", "policy_confirmation_denied"}` (or return `output=None` with `confirmation_required=True` and `thread_id` preserved).

### Finding #3 (High) — `subagent(parent, ...)` Silently Drops `parent.agent_id`
- **Location:** `src/openminion/api/handoff.py:299-307`
- **Actual behavior:** `subagent()` builds the child `Agent(...)` without forwarding `agent_id=parent.agent_id`. Any parent bound to a non-default profile silently delegates to `default_agent`, inheriting the wrong provider, model, instructions, and `action_policy`. This also affects `examples/sdk/delegation.py --mode subagent --agent <non-default>`.
- **Repro:** `pytest -v tests/test_openminion_findings.py -k test_finding_3`
- **Recommended fix:** Forward `agent_id=parent.agent_id` in `subagent()` with an optional explicit `agent_id: str | None = None` override.

### Finding #4 (Medium) — Omitting `default_channel` Breaks Minimal Per-Agent Configs (Including `README.md` Example)
- **Location:** `src/openminion/base/config/core.py:124` and `src/openminion/base/config/parser/profiles.py:77`
- **Actual behavior:** `AgentConfig.default_channel` defaults to `""` instead of `"console"`, causing minimal configs (including OpenMinion's own `README.md:189-198` snippet) to fail with `RuntimeError: inbound authenticity denied (reason=invalid_channel, mode=warn)`. *(Tracked upstream in `openminion/openminion#874`.)*
- **Repro:** `pytest -v tests/test_openminion_findings.py -k test_finding_4`

### Finding #5 (Medium) — CLI `BrokenPipeError` Reported as Internal Error & `--json` Stderr Noise
- **Location:** `src/openminion/cli/main.py:319-320, 382-420`
- **Actual behavior:** Piping `openminion tools list | head -n 25` hits `_TERMINAL_CLI_ERRORS` (`OSError`) and exits `1` with `internal error: BrokenPipeError`. `openminion doctor --check-turn --json` emits ~9.7 KB of `INFO` bootstrap/alembic logs to stderr alongside JSON stdout.
- **Recommended fix:** Catch `BrokenPipeError` explicitly before `_TERMINAL_CLI_ERRORS` (exit `0` cleanly) and clamp stderr logger level to `WARNING` when `--json` is passed.

### Finding #6 (Low Friction) — `<agent_id>: ` Prefix on Programmatic Structured Replies
- **Location:** `src/openminion/api/agent.py:259-274`
- **Actual behavior:** `Agent.run()` prefixes `<agent_id>: ` onto `result.text`, causing `output_type.model_validate_json()` to rely on the temporary `0.1.x` `_extract_json_object()` prose fallback on every turn.

---

## 3. What We Learned (Actionable Product Feedback)
1. **Risk-tiered tools + fail-closed callbacks are OpenMinion's standout differentiator.** Separating `READ_ONLY`, `WRITE_SAFE`, and `dangerous=True` at the `@tool` decorator level makes local-first operational agents dramatically safer to audit than ad-hoc wrappers.
2. **Structured outputs (`output_type`) and policy confirmation must compose seamlessly.** Production release/ops agents almost always combine typed Pydantic outputs with human-in-the-loop approvals; fixing Findings #1 and #2 unlocks that core workflow cleanly.
3. **CLI JSON hygiene matters for scripting & agent-to-agent composition.** Clean stdout JSON + silent stderr + graceful `SIGPIPE`/`BrokenPipeError` handling makes `openminion doctor --json` and `status readiness --json` drop-in composable in CI pipelines.
