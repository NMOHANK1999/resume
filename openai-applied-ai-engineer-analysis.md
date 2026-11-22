# Resume Tailoring: OpenAI — Applied AI Engineer, Codex Core Agent

**Date:** November 22, 2026
**Job URL:** https://openai.com/careers/applied-ai-engineer-codex-core-agent-san-francisco/
**Role alignment:** Applied AI Engineer — the role focuses on the core agent execution loop, production performance, evaluation, and agent behavior.

## Keyword Coverage

- ✅ **Exact matches:** LLM-powered products, long-horizon agent workflows, production observability, failure-mode analysis, feedback loops, latency/cost measurement, agent robustness, evaluation frameworks, prompt optimization, tool use through MCP, model selection, fine-tuning, SFT, reinforcement learning, Python, and developer tooling.
- 🟡 **Partial matches:** Real-world software-engineering-agent workflows (C3 Code builds complete applications rather than modifying an arbitrary existing repository); context construction (C3 MCP supplies C3 SDK context); solve-rate and capacity metrics.
- ❌ **Gaps:** Direct Codex experience and an explicit production reliability/SLA metric.

## Ground-Truth Evidence Inventory

Use this section as the canonical fact set for future tailoring. These are candidate facts, not instructions to place every item on a one-page resume.

### C3 Code: product scope and ownership

- Data-science lead responsible for roadmap, metrics, experiments, team coordination, and decision-making.
- C3 Code is a natural-language application builder deployed across **100+ environments** and used by **2K+ users**; users build roughly **50 applications each**.
- A typical application-building request is a long-horizon task: **200--2,000 calls** per request and **30 minutes to several hours** of execution.

### Observability, failure analysis, and feedback loops

- Built and ran the production observability framework that turns agent traces into product signals; processes roughly **20 GB/week** of text-only traces containing user turns/questions and agent steps.
- Defined and reported product signals for **frustration**, **struggle modes**, **P90/P95 latency**, **P90/P95 cost**, **repatch rate**, **abandon rate**, and **agent robustness** (successful tool calls, tool-error rate, and silent-tool-error rate).
- Engineers, product managers, and VPs used the signals for product and engineering decisions.
- Designed two complementary error-mode pipelines: one from implicit feedback and one from whole-session data. On evaluated error modes, the system achieved **100% recall** and **85% human agreement on precision**.
- Packaged broad error modes--including UI, backend, security, GitHub integration, and data-integration failures--into structured packets for automated review by self-healing loops.
- Defined behavioral feedback metrics that increased captured feedback **25$\\times$** relative to the thumbs-up/thumbs-down baseline.
- Instrumented latency and cost feedback loops; reduced a typical agent build from about **50 minutes to 30 minutes** (a **40% reduction**) and continue to improve it.
- Previously reduced user criticism by **45%** through targeted agent, context, defect, and generated-UI improvements.

### Evaluation and MCP

- Evaluation operates at three layers: language-model knowledge tasks, individual C3 MCP tools, and end-to-end C3 Code application-building workflows.
- Built **C3 Enterprise Bench** from common production-trace use cases: **40+** end-to-end application-building workflows with unit/regression tests and UI tests for generated applications. Example task categories include GPA prediction, supply-chain regression applications, and data-lake/data connectors.
- Built per-tool C3 MCP evaluation and prompt-optimization pipelines. The framework gives frontier language models C3 SDK context. Applying GEPA and MAESTRO (prompt optimization techniques) improved aggregate benchmarks by **9%**.
- The number of MCP tools, model/harness combinations, and benchmark tasks is still needed before adding a count to the resume.

### Narwhal post-training and evaluation

- Adapted **30B+ parameter** models through continual pretraining, supervised fine-tuning (SFT), and reinforcement learning; designed GRPO reward functions.
- Built post-training synthetic-data generation sourced from C3 AI documentation, usage data, and internal GitHub repositories; generated nearly **3,000** SFT and RL examples and produced a **14%** improvement on internal benchmarks.
- Built **three 750-question** C3DSL benchmarks for language-model knowledge and coding tasks.

### Accuracy rules

- “We” in the source notes means **Nishanth personally owned or built the work**; use first-order ownership verbs such as *built*, *designed*, *defined*, and *led* where appropriate.
- Do not state **GRU**; the grounded technique is **GRPO**.
- Keep GEPA and MAESTRO parenthetical rather than headline skills; they are prompt-optimization techniques, not standalone evaluation frameworks.
- Do not claim an unprovided MCP-tool count, model/harness count, solve rate, capacity metric, or direct Codex experience.

## Key Customizations Made

- Position the summary as an applied AI scientist with two years of experience; do not inflate the title to Staff.
- Lead with C3 Code's long-horizon agent product, then production observability/failure analysis, Enterprise Bench, MCP evaluation, and Narwhal post-training.
- Keep Technical Expertise concise and at the end, organized by domain. Retain SQL because it is a stated programming skill; do not add assumed skills.
- Use the Staff Resume Builder's XYZ pattern (outcome, metric, mechanism) and scope language while keeping all claims grounded in the inventory above.
- Retain the one-page constraint; prioritize evidence over exhaustive technique lists.

## Interview Talking Points

1. Explain how the 20 GB/week trace system generated frustration, struggle, P90/P95 latency/cost, and robustness signals that shaped the C3 Code roadmap.
2. Walk through the dual error-mining pipelines, their 100% recall / 85% human-agreement result, and the handoff of structured error packets to self-healing loops.
3. Detail how latency/cost instrumentation cut typical builds from 50 to 30 minutes and how targeted capability, context, defect, and UI changes reduced criticism 45%.
4. Show how implicit behavioral feedback increased feedback capture 25× beyond thumbs-up/thumbs-down, and how the data became evaluation and product-improvement input.
5. Explain C3 Enterprise Bench's 40+ production-derived long-horizon workloads, the three-layer evaluation stack, and the 9% C3 MCP benchmark improvement.

## Honest Assessment

**Strengths for this role:** Strong evidence of production LLM-agent measurement, long-horizon application-building workflows, failure-mode analysis, self-healing feedback systems, multi-layer evaluation, MCP tooling, and model adaptation.

**Weaknesses to prepare for:** Be ready to discuss a concrete coding-task failure, the design trade-offs behind the trace/error pipelines, reliability boundaries, and collaboration with research or infrastructure partners. Direct Codex experience is still not stated.
