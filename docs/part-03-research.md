# Part 3 — Dynamic Context Management & Compaction

Research draft | English | 22 December 2026

## 1. Research question and central argument

How can a coding harness keep a long-running agent focused while preserving the state needed to finish the original task?

The harness continually manages the working history of the agent loop. Four complementary mechanisms address different pressures: pruning oversized or obsolete observations, compacting history, offloading durable information, and isolating specialized work in subagents. The design goal is a bounded, useful active context and reliable task continuity.

Scope here is the evolution of context during execution. Repository retrieval and initial prompt assembly belong to the other presentation sections.

## 2. Context growth and context rot

A coding task repeatedly drives a model through observation, action and verification. Each iteration can introduce source snippets, command arguments, tool results, diffs, failures, test results, user corrections and assistant responses. Even a single user request can therefore produce a long history.

```mermaid
flowchart LR
    A[User objective] --> B[Read code]
    B --> C[Edit files]
    C --> D[Run tests]
    D --> E[Inspect errors]
    E --> C
    B -. observations .-> F[Growing active history]
    C -. actions .-> F
    D -. logs .-> F
    E -. findings .-> F
```

**Context overflow** is a capacity problem. When input and required generation space exceed the effective model budget, a request may fail or require history reduction. A harness generally needs headroom for reasoning, output and the next tool result.

**Context rot** is a quality problem. Information may remain within the model's context and still be difficult to use correctly, particularly when it competes with distracting or outdated material. More context can improve performance when it adds relevant evidence. Degradation is dependent on the model, task, content and position of relevant information.

Empirical evidence:

- Chroma's July 2025 technical report examined 18 models on tasks including semantic retrieval, distractors and repeated text. Its findings show that long-context ability varies with input characteristics. [R2]
- Liu et al. (2023 preprint, TACL) found position-sensitive performance in multi-document QA and key-value retrieval, often with worse results when relevant evidence appeared in the middle. [R3]

These experiments concern information utilization, and their measured results cannot directly predict the success rate of a particular modern coding harness. Anthropic's context engineering article applies related principles to long-running agents. [R1]

## 3. Output pruning

Pruning reduces raw observations at their source or removes older observations from the active history. It is particularly effective for repeated build output, progress lines, large files and redundant test logs.

| Mechanism | When applied | What remains | Risk |
| --- | --- | --- | --- |
| Output truncation | When recording a large response | Bounded excerpt, ideally with error location and truncation marker | Omitted lines may contain the root cause |
| Tool result clearing | Later, when historical observations exceed a policy threshold | Selected recent or protected results, potentially original call metadata | Re-reading a file or log may be necessary |
| Thinking block clearing | Where the provider permits removal of earlier reasoning blocks | Reasoning needed for ongoing turns under provider rules | Loss of useful intermediate reasoning or invalid message structure |

For example, a harness could retain the first few lines of a test run, the failing assertions, exit status and final stack trace, with the full log available through an artifact path. This is an illustrative policy. A generic head/tail truncator cannot guarantee that the critical section survives.

### Documented implementations

- **Claude API** exposes `clear_tool_uses_20250919`. Its configuration includes `trigger`, `keep`, `clear_at_least` and `exclude_tools`. By default the tool call itself survives result clearing. The API also supports `clear_thinking_20251015` and has provider-specific rules for preserving valid thinking blocks. These are API capabilities. Claude Code's public documentation establishes its own context-management behavior, and its use of these exact clearing features has not been verified. [R4, R7]
- **Codex** documents `tool_output_token_limit`, a budget for each tool/function result stored in history. This is harness-level truncation and can operate independently of later history compaction. [R11]
- **Claude Code** changelog entries also document oversized tool results saved to files with in-context previews, including an indication if the saved file was truncated. [R26]

## 4. Context compaction

Compaction reduces accumulated history into a smaller representation so the agent can continue working. The representation needs to support decisions in future turns, including the original objective, constraints, architecture decisions, changed paths, work completed, discoveries, unresolved errors and next steps.

### 4.1 Strategies

| Strategy | Transformation | Engineering trade-off |
| --- | --- | --- |
| Sliding window | Retain a recent suffix, potentially with a pinned objective | Simple and predictable, but forgets early decisions |
| LLM summarization | Replace older interactions with a natural-language handoff | Inspectable and portable, but adds inference and may omit details |
| Native compaction | Ask a compatible model/service to produce a compact representation of prior state | Provider-specific, with an opaque representation and unobservable information fidelity |
| Rolling condensation | Keep selected early and recent events while periodically summarizing the middle | Preserves useful anchors and recent evidence, with occasional extra work and cumulative summary drift |

```text
Before: [Task][Read][Edit][Log][Test][Fix][Log][Test][New finding]
                          older history             recent history

After:  [Task][        compacted state       ][Test][New finding]
```

This is a conceptual rolling-summary example. A native compaction item may use a different retention policy and order.

### 4.2 Claude Code — human-readable summary

Claude Code documents automatic summary creation as context approaches its compaction boundary. The manual `/compact` command accepts a focus instruction. A project can also provide a `Compact Instructions` section in `CLAUDE.md` to steer preservation. The resulting summary carries task information and selected code details, while early fine-grained requirements may be omitted. The documentation recommends persisting important rules in project instructions. [R4, R5]

```text
Conversation nearing boundary
              |
      Summarization request
              |
    Natural-language handoff
              |
   Continue with current task
```

Anthropic's separate Messages API supports compaction as an API feature, including threshold and on-demand approaches. Claude Code's documented product behavior is sufficient to establish summary-based compaction. Its exact private request protocol is unverified. [R8]

### 4.3 Codex — native compaction, current source versus published architecture

**Published architecture (23 January 2026).** OpenAI describes Codex invoking the standalone `/responses/compact` endpoint when its automatic compaction limit is crossed. The service returns a replacement input list containing a `compaction` item with `encrypted_content` which OpenAI describes as carrying the model's latent understanding of earlier conversation. [R10]

**Current public source (main, inspected 22 December 2026).** The agent loop still decides when to compact, using a model-dependent token threshold configurable through `model_auto_compact_token_limit`. The source now dispatches by provider capabilities to remote V2, or to a local natural-language summarization path for providers without remote compaction support. Here local describes orchestration by the harness, and the summary still requires model inference. [R11, R12, R15]

The remote V2 implementation:

1. Prepares active history and compaction-specific request metadata.
2. Appends `ResponseItem::CompactionTrigger {}` to the input.
3. Opens a dedicated Responses streaming request through the normal model-response transport. The background path uses Responses HTTP.
4. Waits for a completed response containing exactly one compaction output item.
5. Constructs replacement history from selected retained messages and the new compaction checkpoint, then installs refreshed context and continues. Tests in `compact_remote_v2.rs` demonstrate encrypted checkpoints and bounded retention of selected messages. [R13, R14]

```mermaid
flowchart LR
    A[Active history] --> B[Harness threshold]
    B --> C[Dedicated Responses request with CompactionTrigger]
    C --> D[Encrypted compaction item]
    A --> E[Selected retained history]
    D --> F[Replacement active history]
    E --> F
    F --> G[Continue agent loop]
```

The current Responses API also documents automatic server-side compaction through `context_management` and `compact_threshold` in ordinary Responses requests. This is a different trigger mechanism. The inspected remote V2 route explicitly appends the trigger in a dedicated request, so the older standalone endpoint description and automatic API threshold should be presented with their respective dates and scopes. Deployment-specific routing and feature rollouts can vary. [R9, R13, R14]

The encrypted item is an opaque model-facing representation. Its internal data structure is undisclosed, and fidelity is not guaranteed. The public code establishes how the harness transports and retains it.

### 4.4 OpenHands — configurable event-based condensation

OpenHands' software-agent SDK supports interchangeable condensers over the model-facing conversation `View`. The persistent conversation history contains events, including condensation records. The active view is reconstructed by applying those records, so excluding an event from the view does not inherently delete the original event from the history. [R18, R19, R20]

The rolling LLM summarizer supports three triggers: an explicit request, token pressure, and event-count pressure. Its configurable fields include `max_size`, `max_tokens`, `keep_first` and `minimum_progress`. It can use a summarizer LLM distinct from the agent model. The event-count policy aims for approximately half the maximum event count after condensation, preserving the prefix and a recent suffix while replacing the middle with a summary. Token-pressure paths adapt the cut to token estimates. [R19]

```mermaid
flowchart TD
    L[Persistent event log] --> V[Build active View]
    V --> C{Condenser trigger?}
    C -->|No| M[Agent model]
    C -->|Yes| S[Keep head and tail; summarize middle]
    S --> E[Append Condensation record: forgotten IDs and summary]
    E --> L
    M -->|New events| L
```

The `Condensation` record identifies events to omit and where to place its summary. `View.append_event()` applies this operation during replay. View properties also restrict valid manipulation boundaries, which matters when a tool call and its observation must remain paired. [R20]

The architecture supports alternatives such as no-op and forgetting-based strategies. Default parameters may differ between the constructor, default-agent factory and released applications. The current raw summarizer source snapshot declares `max_size=240`, `keep_first=2` in its constructor and uses `240`, `4` in `default_condenser()`. An indexed GitHub rendering showed a different factory maximum, so omit numeric defaults from slides and re-check the exact revision before quoting them. [R18, R19]

### 4.5 Rolling condensation and amortized forgetting

OpenHands' April 2025 article explains periodic condensation and reports a historical evaluation on a subset of SWE-bench Verified. The reported average task solve rates were 54% with condensation and 53% without, with lower average per-turn API cost in the condensed runs. These results apply to the tested setup and do not establish superiority over other harnesses or current models. [R21]

An idealized analysis helps explain amortization. With a fixed prefix of size `B` and an average of `e` new tokens per agent iteration, sending full history at each of `n` iterations processes approximately `nB + e*n*(n+1)/2` input tokens, or O(n²) for fixed `B` and `e`. A bounded active history of size `W` reduces this to O(nW), linear in `n` when `W` stays constant. Periodic compaction spreads the cost of generating a new summary over several subsequent iterations. Actual billed cost and latency also depend on cache hits, summary inference, varying event sizes and provider behavior. [R21]

## 5. Context offloading and structured note-taking

Offloading moves useful material into external storage while leaving concise references in the prompt. The next model call includes an artifact path or a state summary, and exact detail can be loaded when required. This works well for test transcripts, large tool observations, design notes and long-running implementation plans. [R1]

Example of a within-task note after a refactor milestone (illustrative):

```markdown
## Goal
Fix expired-token handling while preserving the public API.
## Constraint
Do not change the response schema.
## Decisions
Validate expiry before creating a session.
## Progress
Edited src/auth/session.ts. Added test in tests/session.test.ts.
## Evidence
Unit test passes. Integration suite fails with HTTP 401.
Full output: artifacts/integration.log
## Next
Check fixture token expiry, rerun integration suite.
```

Within-session notes track the evolving task and can survive compaction. Cross-session memories capture reusable preferences, discoveries or practices for later tasks. Notes should be updated after verification and reconciled with the actual working tree. The file is still a potentially stale artifact.

- **Claude Code:** Auto Memory stores agent-authored notes with a `MEMORY.md` entry point and topic files loaded when relevant. Local sessions enable it by default, subject to documented exceptions such as some self-hosted or child sessions. Claude's `memory_20250818` client-side API tool is a separate file-operation capability. [R5, R6]
- **Codex:** OpenAI's long-horizon workflow recommends durable specifications, plans and progress files. Such files can be written when requested or appropriate to the task. Codex additionally has a local Memories pipeline that extracts from eligible previous sessions and consolidates in the background. Local Memories are off by default and can be enabled in settings or with `[features] memories = true`; current docs distinguish v1 and v2 storage. [R11, R16, R17]
- **OpenHands:** The event log supports within-session replay, with disk persistence available through `persistence_dir`. Its separate SDK Persistent Memory feature is opt-in (`AgentContext(load_memory=True)`) and defaults to off. The agent maintains Markdown indexes in user and workspace memory directories. New conversations load the indexes, while detailed daily notes can be read on demand. [R18, R20, R25]

## 6. Subagent context isolation

Delegation assigns a bounded subtask to an agent with its own context. For example, the parent delegates analysis of a long failing integration test, and the child reports the failing component, reproduction command and evidence path. Independent agents can also investigate separate modules concurrently.

```mermaid
flowchart TD
    P[Parent: objective, constraints, implementation] -->|Investigate failing test| S1[Subagent: test runs, logs, traces]
    P -->|Review change| S2[Subagent: diff, checks, findings]
    S1 -->|Root cause + evidence path| P
    S2 -->|Review findings| P
    P --> V[Decide and verify]
```

Claude Code documents separate subagent windows, including fresh and forked contexts, with results returned to the parent. Codex describes spawned threads whose work is collected by the main agent. Current releases expose subagent workflows by default and local clients generally delegate upon explicit user or applicable project/skill instruction. [R4, R22, R23]

The parent benefits from a smaller volume of intermediate observations. Overall inference and token consumption can increase because each child has its own input and tool work. Additional costs include duplication, coordination, inconsistent edits in shared files and loss of detail in the returned report. Result reports should identify findings, evidence and remaining uncertainty. Context isolation alone does not isolate filesystem modifications.

## 7. Comparison of current implementations

The table describes the documented product or current public SDK/source. API-only features are identified explicitly. [R4–R23]

| Dimension | Claude Code | Codex | OpenHands SDK |
| --- | --- | --- | --- |
| Core representation | Natural-language summary [R4] | Native encrypted compaction item plus selected retained messages on remote V2; text summary when provider lacks support [R12–R15] | Event view with condensation records, optionally LLM-generated summary [R18–R20] |
| Trigger | Near context capacity; manual `/compact` with optional focus [R4] | Model-dependent token limit; manual compaction; optional post-turn threshold [R11, R12, R24] | Event-count limit, token pressure, explicit condensation request [R19] |
| Customization | Focus or `Compact Instructions` [R4] | Token budgets, provider capabilities [R11, R12] | Condenser implementation, retention count, event/token limits, summarizer model [R18, R19] |
| Pruning | Large result files with in-context previews; API tool/thinking clearing mapping unverified [R7, R26] | Individual output budget via `tool_output_token_limit` [R11] | View excludes forgotten events; separate per-tool truncation policy not established here [R20] |
| Durable memory | Auto Memory, local default on with exceptions [R5] | Durable notes as workflow; native local Memories opt-in, default off [R16, R17] | Event history plus optional user/project Markdown memories, default off [R25] |
| Context isolation | Separate subagent windows [R22] | Separate agent threads [R23] | SDK's default condenser factory also supports subagents; focused isolation comparison is limited to the two documented product workflows [R19] |
| Main trade-off | Summary fidelity | Opaque, provider-dependent representation | Tunable strategy with extra condensation inference and summary drift |

## 8. Choosing complementary mechanisms

| Technique | Primary purpose | Example in a coding workflow |
| --- | --- | --- |
| Pruning | Limit redundant information | Shorten repeated build output |
| Compaction | Compress prior work | Continue a long refactor after many edits |
| Offloading and notes | Preserve recoverable evidence and state | Store full test log and milestone notes |
| Subagent isolation | Contain high-volume exploration | Delegate independent failure analysis |

An illustrative harness policy would bound individual outputs, maintain task objectives and verified progress, compact before hard capacity limits, preserve exact evidence with references, and delegate decomposable expensive investigations. Each mechanism has a different failure mode, so completion still depends on re-checking relevant source files, constraints and tests.

## 9. Engineering considerations for Q&A

- **Trigger selection:** Reserve space for output and unpredictable tool responses. Fixed percentages are examples, since effective window size and compaction overhead vary by model. Event counts are cheap heuristics and can miss unusually large observations.
- **Preservation:** Keep important constraints verbatim when practical, distinguish completed and pending work, retain precise errors or evidence locations, and reconstruct environment facts from authoritative files after compaction.
- **Protocol correctness:** Preserve tool-call/result associations and provider-required reasoning/message ordering. OpenHands' view manipulation boundaries address this constraint explicitly.
- **Failure recovery:** A summary request may fail due to network error or capacity. A robust design should install a replacement only after a valid result, retain recoverable state, and avoid repeatedly compacting without progress. Claude Code documents a stop condition for repeated compaction that fails to free useful space. [R4, R14]
- **Fidelity and observability:** Natural-language summaries are inspectable but can contain omissions or errors. Encrypted items are model-facing and hard to audit semantically. Test both through task continuity and constraint adherence rather than assuming compression quality from ratio alone.
- **Cost:** Compaction itself consumes inference and may disrupt the reusable cached prefix. Rolling or background approaches can amortize or overlap this overhead. Cache design is outside the present scope.
- **Evaluation proposal:** Compare variants using the same model, repository, tasks, tool limits and budget. Measure task success, constraint violations, recovered facts, cumulative input tokens, completion time, compaction count, repeated tool reads and recovery failures. Include tasks with critical requirements early in the conversation and misleading intermediate results.

## 10. Bibliography

Links checked against available official pages and source snapshots on 22 December 2026. Source links to `main` are moving references, so implementation claims refer to the inspected snapshot. No live harness benchmark was run for this draft.

- **R1** Anthropic, [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents), 29 September 2025.
- **R2** Chroma, [Context Rot](https://www.trychroma.com/research/context-rot), 14 July 2025.
- **R3** Liu et al., [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172), 2023 preprint.
- **R4** Claude Code documentation, [How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works) and [Explore the context window](https://code.claude.com/docs/en/context-window).
- **R5** Claude Code documentation, [How Claude remembers your project](https://code.claude.com/docs/en/memory).
- **R6** Claude Platform documentation, [Memory tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool).
- **R7** Claude Platform documentation, [Context editing](https://platform.claude.com/docs/en/build-with-claude/context-editing) and [Context engineering cookbook](https://platform.claude.com/cookbook/tool-use-context-engineering-context-engineering-tools).
- **R8** Claude Platform documentation, [Compaction overview](https://platform.claude.com/docs/en/build-with-claude/compaction).
- **R9** OpenAI, [Responses API compaction guide](https://developers.openai.com/api/docs/guides/compaction).
- **R10** Michael Bolin, OpenAI, [Unrolling the Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop/), 23 January 2026.
- **R11** OpenAI, [Codex configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference).
- **R12** Codex source, [`session/turn.rs`](https://raw.githubusercontent.com/openai/codex/main/codex-rs/core/src/session/turn.rs), automatic compaction dispatch and lifecycle.
- **R13** Codex source, [`compact_remote_v2_attempt.rs`](https://raw.githubusercontent.com/openai/codex/main/codex-rs/core/src/compact_remote_v2_attempt.rs), compaction request and trigger.
- **R14** Codex source, [`compact_remote_v2.rs`](https://raw.githubusercontent.com/openai/codex/main/codex-rs/core/src/compact_remote_v2.rs) and [`compact_remote_v2_installation.rs`](https://raw.githubusercontent.com/openai/codex/main/codex-rs/core/src/compact_remote_v2_installation.rs), streaming response and history replacement.
- **R15** Codex source, [`compact.rs`](https://raw.githubusercontent.com/openai/codex/main/codex-rs/core/src/compact.rs), local summarization.
- **R16** Derrick Choi, OpenAI, [Run long horizon tasks with Codex](https://developers.openai.com/blog/run-long-horizon-tasks-with-codex), 23 February 2026.
- **R17** OpenAI, [Memories documentation](https://learn.chatgpt.com/docs/customization/memories), [Memories crate](https://github.com/openai/codex/tree/main/codex-rs/memories) and [feature registry](https://raw.githubusercontent.com/openai/codex/main/codex-rs/features/src/lib.rs).
- **R18** OpenHands, [SDK condenser implementation directory](https://github.com/OpenHands/software-agent-sdk/tree/main/openhands-sdk/openhands/sdk/context/condenser) and [condenser architecture documentation](https://github.com/OpenHands/docs/blob/main/sdk/arch/condenser.mdx).
- **R19** OpenHands SDK source, [`llm_summarizing_condenser.py`](https://raw.githubusercontent.com/OpenHands/software-agent-sdk/main/openhands-sdk/openhands/sdk/context/condenser/llm_summarizing_condenser.py).
- **R20** OpenHands SDK source, [`view.py`](https://raw.githubusercontent.com/OpenHands/software-agent-sdk/main/openhands-sdk/openhands/sdk/context/view/view.py).
- **R21** Calvin Smith, OpenHands, [OpenHands Context Condensation for More Efficient AI Agents](https://hub.openhands.dev/blog/openhands-context-condensensation-for-more-efficient-ai-agents), 9 April 2025.
- **R22** Claude Code documentation, [Create custom subagents](https://code.claude.com/docs/en/sub-agents).
- **R23** OpenAI, [Subagents documentation](https://learn.chatgpt.com/docs/agent-configuration/subagents).
- **R24** Codex source, [`tasks/compact.rs`](https://github.com/openai/codex/blob/main/codex-rs/core/src/tasks/compact.rs), manual compaction dispatch.
- **R25** OpenHands SDK documentation, [Persistent Memory](https://docs.openhands.dev/sdk/guides/persistent-memory) and [Persistence](https://docs.openhands.dev/sdk/guides/convo-persistence).
- **R26** Claude Code, [Changelog](https://code.claude.com/docs/en/changelog), entries for oversized tool results saved to disk and visible previews.
- **R27** Gemini CLI source, [`chatCompressionService.ts`](https://github.com/google-gemini/gemini-cli/blob/main/packages/core/src/context/chatCompressionService.ts), automatic LLM compression, protected recent history, and tool-output truncation.
- **R28** Gemini CLI documentation, [CLI commands](https://geminicli.com/docs/reference/commands/) and [configuration](https://geminicli.com/docs/reference/configuration/), including experimental context-management settings for output masking.
- **R29** Gemini CLI documentation, [Memory files](https://geminicli.com/docs/tools/memory/).
- **R30** Gemini CLI documentation, [Subagents](https://geminicli.com/docs/core/subagents/).

## 11. Gemini CLI — approved presentation comparison

Gemini CLI replaces OpenHands in the four-slide presentation to focus on three recognizable coding harnesses. OpenHands remains a useful research example for event-based condensation.

- **Compaction:** Gemini CLI's public compression service uses automatic threshold checks, truncates excessive tool output, selects a safe split and uses model-generated compression with retained recent history. `/compress` invokes manual compression. [R27, R28]
- **Pruning:** Tool output truncation and file-backed results are implemented in the compression service. The configurable `contextManagement` family adds history budgets, tool distillation and output masking, and is categorized as experimental in the current settings schema. Do not assume that all these settings are active in every deployment. [R27, R28]
- **Offloading and memory:** Large results can be stored in files. The memory documentation describes durable Markdown files for project details and user preferences. [R27, R29]
- **Subagents:** The CLI documents independent context loops whose findings are returned to the main agent. [R30]
