# Hi, I'm Zirui Liao (廖子睿)

**I build agents that turn failure into controlled improvement.**

I am an M.S. student in Artificial Intelligence at Tsinghua University and an Agent Algorithm Intern at ByteDance. My work sits at the intersection of **Agent self-evolution, Agent Memory, and Agentic RL**.

The question I care about is simple: how can an agent learn from long-horizon traces without corrupting memory, overfitting to hard cases, or losing auditability?

My approach is to make improvement a gated loop:

1. **Observe** the complete trace, evidence, and human adjudication.
2. **Distill** bounded Memory or Workflow updates with triggers, counterexamples, and stopping conditions.
3. **Verify** them with protective backtests, OOD evaluation, human adoption, versioning, and rollback.

### Selected work

- **TraceForge** — a domain-bounded framework for safe Memory and Workflow self-evolution, validated across language judgment, planning, math, and tool-use tasks.
- **[EcphoryRAG](https://github.com/Silent-Rain02/EcphoryRAG)** — first-author work on cue-driven associative memory with lightweight writes and deep reconstruction at read time.
- **PEC²F** — first-author EMNLP 2026 work on evolvable cognitive memory for long-term dialogue.
- **[InkEcho](https://github.com/Silent-Rain02/inkecho)** — a local-first literary creation workspace with source-cited QA, versioned facts, and future-plot isolation.

Previously, I worked on Deep Research Agents and Agentic RL infrastructure at OPPO AI Center.

**[Personal site](https://silent-rain02.github.io/Slient-Rain02.github.io/)** · **[Google Scholar](https://scholar.google.com/citations?user=itp9t4oAAAAJ&hl=en)** · **[Email](mailto:liaozr24@gmail.com)**
