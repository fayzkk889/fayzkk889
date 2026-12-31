# Faizan Ahamad Khan

**AI Infrastructure Engineer | Backend Systems | Developer Tools**

I build systems that make autonomous software dependable: agent execution, MCP security, persistent context, durable event delivery, and recovery when a tool call or network request fails at the worst possible moment.

Previously a **Forward Deployed Engineer at X-ARC**, where I built a reusable connector framework, shipped its first integration, and fixed streaming, cancellation, and tool-permission failures in customer-facing AI workflows. I earned the role by winning an international AI engineering hackathon.

**New Delhi, India · Open to remote engineering roles and relocation**

[Email](mailto:faizan.kk889@gmail.com) · [X / Twitter](https://x.com/tana_shahh) · [LinkedIn](https://www.linkedin.com/in/faizan-ahamad-khan-32032825b/)

---

## What I'm building

| Project | What it does |
| :--- | :--- |
| **Ordive** · In development | A hybrid local/cloud coding-agent orchestration platform with execution isolation, independent verification, security boundaries, and recovery. |
| **[MCPSense](https://github.com/fayzkk889/MCPSense)** · [Website](https://mcpsense.site) · [npm](https://www.npmjs.com/package/mcpsense) | Security infrastructure for AI agents and MCP. Local scanning of servers, code, dependencies and skills, plus runtime checks on actions and their authorization. |
| **[LoRe](https://github.com/fayzkk889/lore)** · [Website](https://loredev.co) · [Benchmarks](https://loredev.co/benchmarks) | Local, persistent memory across coding agents. Project-scoped recall with citations to original messages, without an account or API key. |
| **[Relay](https://github.com/fayzkk889/relay)** · [Live demo](https://web-production-188ed29c.up.railway.app) | A durable event delivery ledger. Transactional acceptance and fan-out, independent workers, leases and fencing, retry/replay, and explicit handling of ambiguous delivery outcomes. TypeScript, Node.js, PostgreSQL. |
| **[House](https://github.com/fayzkk889/house)** | A Go debugging agent that investigates competing root-cause hypotheses in isolated contexts, then checks a minimal fix against baseline tests. International hackathon winner. |

Also shipped:

- **[OpenConvo](https://github.com/fayzkk889/openconvo):** A local-first, open-source AI workspace.
- **[NanT](https://github.com/fayzkk889/NanT):** Converts programming videos into illustrated chapters with timestamps and PDF export.
- **[Faultline](https://github.com/fayzkk889/faultline):** A reproducible evaluation harness for diagnosing distributed GPU failures from logs.

---

## Open-source engineering

I work on real failure modes in existing systems, with reproducible tests and an emphasis on preserving behavior outside the fix. The links below point to upstream work, not merely forks.

### Accepted contributions

| Project | Engineering work |
| :--- | :--- |
| **Lusor** | [#167](https://github.com/lusor-ai/lusor/pull/167) - Android agent skill for reliable document editing, persistence verification, and recovery. Six successful skill-guided CLI workflows on an Android 14 emulator; merged into `skills-unverified/`. |
| 🆁&nbsp;**[ReacherX](https://github.com/VecterAI/reacher-x)** | [#245](https://github.com/VecterAI/reacher-x/pull/245), [#246](https://github.com/VecterAI/reacher-x/pull/246), [#247](https://github.com/VecterAI/reacher-x/pull/247), [#268](https://github.com/VecterAI/reacher-x/pull/268), [#269](https://github.com/VecterAI/reacher-x/pull/269) - Five merged fixes across provider-error propagation, uncertain message eligibility, duplicate-write prevention, stale evidence, and recovery. |
| **RootSign** | [#137](https://github.com/Providex-AI/rootsign/pull/137), [#141](https://github.com/Providex-AI/rootsign/pull/141), [#142](https://github.com/Providex-AI/rootsign/pull/142), [#143](https://github.com/Providex-AI/rootsign/pull/143), [#144](https://github.com/Providex-AI/rootsign/pull/144) - Five merged fixes for byte-exact evidence hashes, sparse sequence verification, short writes, malformed records, and bundle validation. |
| **AiSOC** | [#2211](https://github.com/beenuar/AiSOC/pull/2211) → [#2214](https://github.com/beenuar/AiSOC/pull/2214) - Prevented silent Kafka record loss when a failed offset was acknowledged by a later commit. Maintainer carried the fix upstream with authorship preserved. |

MCPSense is also listed in the [HOL plugin registry catalog](https://github.com/hashgraph-online/awesome-ai-plugins/pull/1287) and [Glama](https://glama.ai/mcp/servers/fayzkk889/MCPSense).

### Submitted patches and proposals

Work in upstream review or awaiting maintainer direction; these are not presented as merged.

| Project | Contribution |
| :--- | :--- |
| **AgentBus** | [#331](https://github.com/StaysUp/agentbus/pull/331) - Durable completion sequencing and grace-period reconciliation across system-clock corrections. |
| **MongoDB MCP Server** | [#1804](https://github.com/mongodb-js/mongodb-mcp-server/pull/1804) · [Design discussion](https://github.com/mongodb-js/mongodb-mcp-server/issues/1796#issuecomment-8032149927) - Index-check correctness across nested and sharded explain plans; proposed shared traversal with Compass after identifying limitations in the initial implementation. |
| **Supabase MCP** | [#777](https://github.com/supabase/mcp/pull/777) - Deterministic advisor grouping and issue ordering across locales. |
| **Automattic Simplenote MCP** | [#74](https://github.com/Automattic/simplenote-mcp/pull/74) - Prevent stale in-flight reads from repopulating an invalidated API cache. |
| **LiveKit Node SDK** | [#805](https://github.com/livekit/node-sdks/pull/805) - Cancel unread failed HTTP responses without delaying regional failover. |
| **fal-js** | [#278](https://github.com/fal-ai/fal-js/pull/278) - Honor cancellation across the streaming lifecycle. |
| **Railway TypeScript SDK** | [#158](https://github.com/railwayapp/railway-ts-sdk/pull/158) - Reject malformed file frames and premature write acknowledgements. |
| **OpenHands Software Agent SDK** | [#7714](https://github.com/OpenHands/software-agent-sdk/pull/7714) - Reap Bash process groups when shutdown interrupts stop or startup. |
| **Speakeasy OpenAPI Generator** | [#316](https://github.com/speakeasy-api/openapi-generation/pull/316) - Correct leading UTF-8 BOM handling across SSE chunk boundaries in generated Python SDKs. |
| **Meteor** | [#15037](https://github.com/meteor/meteor/pull/15037) - Enforce parallel queue limits and release failed-task tracking. |
| **Perplexity Numbat** | [RFC #129](https://github.com/perplexityai/numbat/issues/129) · [Draft #130](https://github.com/perplexityai/numbat/pull/130) - Offline policy-impact analysis and regression gates for security rule changes. |

### Independent investigations and technical reviews

**Docker SDK for Python**

[Review #3479](https://github.com/docker/docker-py/pull/3479#pullrequestreview-6495510998). Tested 3,404 stream chunk-boundary scenarios and identified two narrow compatibility regressions plus an API behavior question. [Follow-up](https://github.com/docker/docker-py/pull/3479#issuecomment-8059234017) confirmed the author's fixes.

**Langfuse JS**

[Review #1162](https://github.com/langfuse/langfuse-js/pull/1162#pullrequestreview-6495593939). Independently validated a prompt-cache invalidation race with 18 deterministic scenarios, then [shared six additional regression tests](https://github.com/langfuse/langfuse-js/pull/1162#issuecomment-8117304860).

**TensorPass AI Connect**

[Issue #1774](https://github.com/tensorpass/aiconnect/issues/1774) · [Review #1837](https://github.com/tensorpass/aiconnect/pull/1837#pullrequestreview-6531383109). Reproduced interrupted MCP task recovery before SSE acknowledgement and independently evaluated the proposed fix against transport failures and explicit refusals.

**Dreamshift**

[Issue #7771](https://github.com/dreamshiftdev/dreamshift/issues/7771). Measured first-load contention in the phone task list after a restart; documented reproducible timings and the remaining performance bottleneck after upstream startup improvements.

**Entire CLI**

[Issue #3405](https://github.com/entireio/cli/issues/3405). Reported eager 10 MB scanner allocation during transcript-format detection and supplied benchmark evidence.

---

## Engineering interests

- **Agent infrastructure:** Orchestration, MCP, tool execution, context retrieval, evaluation, security.
- **Backend and reliability:** Go, TypeScript, Node.js, PostgreSQL, streaming, durable queues, concurrency, cancellation, retries and idempotency.
- **Developer experience:** SDKs, CLIs, reproducible tests, diagnostics, and tools that make complex systems easier to operate.

I care most about the gap between an operation reporting success and the operation actually having succeeded.

If you're building agent infrastructure, backend platforms, or developer tools, I'd love to talk.

[Get in touch](mailto:faizan.kk889@gmail.com) · [Follow my work on X](https://x.com/tana_shahh)
