# Hey, I’m Faizan

I build **backend systems and AI agent infrastructure** in Go and TypeScript. I’m especially interested in what happens when a job finishes but the caller never gets the result.

As a **Forward Deployed Engineer at X-ARC**, I built a reusable connector framework, shipped its first integration and fixed stalled streams, broken cancellation and tool permission issues in customer-facing AI workflows.

I’m based in New Delhi, India, and open to remote work and relocation. [Email me](mailto:faizan.kk889@gmail.com) · [LinkedIn](https://www.linkedin.com/in/faizan-ahamad-khan-32032825b/) · [X](https://x.com/tana_shahh)

## Three problems I tracked down in open source

**[AiSOC · A Kafka consumer could silently lose a record](https://github.com/beenuar/AiSOC/pull/2214)**  
In my regression test, delivery of offset 41 failed. The consumer moved on and committed 42, acknowledging 41 too. I changed the retry loop to hold the failed record before fetching another and added eight regression cases. The maintainer verified the bug and merged the fix.

**[Taskdesk · One chat history, three disk reads](https://github.com/taskdeskdev/taskdesk/pull/4456)**  
I traced slow restarts to repeated reads of the same chats. My patch reuses the first read. On 3,200 generated tasks, median time from startup to the first phone task list fell from **8.00 s to 2.84 s** across five local Linux runs with a warm page cache.

**[AgentBus · A clock correction could hide a completed job](https://github.com/StaysUp/agentbus/pull/331)**  
When the clock moved backwards, a cancellation could fall behind the recovery cursor. I switched the cursor to the queue’s durable completion sequence. A reviewer ran the tests and approved the change. The grace period still uses wall time, so a large correction can delay recovery.

## More work you can inspect

| Project | Contribution |
| --- | --- |
| [LiveKit Node SDK](https://github.com/livekit/node-sdks/pull/805) | Cancel an unread HTTP response without delaying failover to another region. |
| [Automattic Simplenote MCP](https://github.com/Automattic/simplenote-mcp/pull/74) | Prevent a slow read from putting stale notes back in the cache after a write. |
| [RootSign](https://github.com/Providex-AI/rootsign/pull/137) | Preserve the exact bytes used to hash exported evidence on Windows. |
| [Meteor](https://github.com/meteor/meteor/pull/15037) | Enforce the queue’s concurrency limit and release failed tasks. |
| [Entire CLI](https://github.com/entireio/cli/issues/3405) | Reported and benchmarked a 10 MB allocation triggered even by tiny transcripts. |

## What I build

Right now I’m building **Ordive**, a desktop app for coordinating local and cloud coding agents. One problem I keep coming back to is how to resume interrupted work without repeating a step that already succeeded.

- **[MCPSense](https://github.com/fayzkk889/MCPSense)** inspects MCP configurations, code and server metadata locally and in CI.
- **[LoRe](https://github.com/fayzkk889/lore)** retrieves project decisions across Codex, Claude Code and Qwen Code sessions, with citations to the original messages.
- **[House](https://github.com/fayzkk889/house)** is a Go debugging agent that investigates competing explanations in isolation and compares test runs before and after a patch. It won the international hackathon that led to my X-ARC role.
- **[Faultline](https://github.com/fayzkk889/faultline)** tests whether agents can diagnose distributed GPU failures from logs. On 22 generated cases, a simple heuristic located the right node 19 times. The agent got 17 in each of two runs. [Results](https://github.com/fayzkk889/faultline/blob/main/RESULTS.md)

I also shipped [OpenConvo](https://github.com/fayzkk889/openconvo), a local-first AI workspace, and [NanT](https://github.com/fayzkk889/NanT), which turns programming videos into illustrated chapters with timestamps and PDF export.
