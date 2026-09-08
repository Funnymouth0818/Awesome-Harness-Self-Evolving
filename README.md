# Awesome Harness Self-Evolving

A curated map of papers, systems, engineering patterns, and open questions around self-evolving LLM agent harnesses.

Harness here means the model-external runtime that shapes how an agent observes, reasons, acts, verifies, remembers, and improves. This list focuses on harness optimization beyond model weights, and especially beyond skill-only evolution.

Last updated: 2026-06-17

## Contents

- [Why Harness Matters](#why-harness-matters)
- [What Can Be Optimized Beyond Skills](#what-can-be-optimized-beyond-skills)
- [Self-Evolving Harness Loop](#self-evolving-harness-loop)
- [Reading Roadmap](#reading-roadmap)
- [Research Papers](#research-papers)
- [Engineering Notes and Blogs](#engineering-notes-and-blogs)
- [Code and Repositories](#code-and-repositories)
- [Open Problems](#open-problems)
- [Contribution Template](#contribution-template)

## Why Harness Matters

Modern agent performance is not only a property of the base model. It emerges from the runtime around the model: prompts, tools, memory, execution environment, permissions, context management, feedback loops, subagents, and observability.

Several recent systems make the same point from different directions:

- Claude Code-style systems show that most engineering complexity lives outside the model decision loop: permission gates, tool routing, context management, persistence, recovery, and isolation.
- AHE treats the coding-agent harness as an editable, file-level substrate and evolves prompts, tools, middleware, and memory from trajectory evidence.
- Life-Harness adapts the runtime interface while keeping both the model and benchmark environment fixed.
- RHO optimizes from unlabeled past trajectories using self-validation, self-consistency, and self-preference.
- HarnessBridge makes the agent-environment interface itself a learnable bidirectional controller.
- HarnessX frames the harness as a composable, adaptive, and co-evolving object rather than static scaffolding.

The practical takeaway: when an agent fails, the fix is often not "use a bigger model" or "write one more skill." It may be a harness issue: the wrong information reached the model, the wrong action was allowed, the wrong feedback was hidden, or the wrong state persisted.

## What Can Be Optimized Beyond Skills

| Harness surface | What can be optimized | Typical signals |
| --- | --- | --- |
| System and developer prompts | Instruction altitude, role boundaries, output contracts, task decomposition policy, tool-use heuristics | Repeated misunderstandings, premature exits, invalid output formats |
| Context assembly | What enters the model context, ordering, priority, retrieval, progressive disclosure | Token cost, lost facts, stale hypotheses, context rot |
| Context compression and reset | Summaries, snipping, micro-compaction, full handoff files, fresh-session resets | Long-horizon drift, degraded retrieval, overlong trajectories |
| Tool interface | Tool names, descriptions, schemas, granularity, overlap, return format, token efficiency | Wrong tool choice, malformed calls, bloated outputs |
| Tool implementation | Error handling, command wrappers, retries, output filtering, safe defaults, state inspection | Repeated tool failures, low-value commands, missing observability |
| Action realization | Translation from model intent into executable environment actions, validation, canonicalization | Invalid actions, environment contract mismatch |
| Action projection and rejection | Whether to pass, rewrite, or reject an action with grounded feedback | Repeated loops, ungrounded actions, destructive commands |
| Environment contract | Explicit task rules, API constraints, state transition rules, evaluator assumptions | Violations of deterministic environment rules |
| Control flow | ReAct loop policy, max turns, stop conditions, fallback models, retry policy, finish checks | Early stopping, loops, unresolved tests |
| Workflows | Planner-executor-verifier splits, dynamic workflows, fan-out research, phase budgets | Large tasks, multi-file changes, parallelizable work |
| Subagents | Roles, isolation, tool subsets, sidechain summaries, evaluator agents, voting | Planner overload, weak self-evaluation, context explosion |
| Memory | Persistent files, episodic memory, semantic memory, memory retrieval, update policy, pruning | Relearned mistakes, missing project conventions |
| Observability | Trace schema, event logs, trajectory summaries, failure clustering, attribution records | Hard-to-debug failures, noisy trajectories |
| Evolution engine | Evolver prompts, candidate generation, critic, rollback, change manifests, variant isolation | Regression, overfitting, non-additive edits |
| Evaluation and feedback | Unit tests, benchmarks, LLM-as-judge rubrics, self-consistency, self-preference, process rewards | No ground-truth labels, subjective quality |
| Permissions and safety | Deny/ask/allow policy, allowlists, risk classifiers, hooks, credential boundaries | Unsafe commands, prompt injection, approval fatigue |
| Execution environment | Sandboxes, worktrees, dependency images, network access, shell timeout, browser/runtime tools | Non-reproducible runs, agent collisions |
| Human control surface | Plans, approvals, interrupts, progress views, diffs, review gates | User trust, wasted review effort |
| Packaging and composition | Plugins, MCP servers, commands, typed processors, config registries, substitution algebra | Hard-to-port harness improvements |
| Environment synthesis | Verifiable task generators, executable oracles, difficulty calibration, novelty filters | Sparse benchmarks, weak reward signal |
| Harness-model co-evolution | Using traces for model training, then recomposing harnesses for the new model | Harness ceiling, model-harness mismatch |

## Self-Evolving Harness Loop

```mermaid
flowchart LR
  A["Agent run"] --> B["Trajectory logs"]
  B --> C["Failure clustering and evidence distillation"]
  C --> D["Harness update proposal"]
  D --> E["Component-level edit"]
  E --> F["Evaluation or retrospective rollout"]
  F --> G{"Benefit without regression?"}
  G -- "yes" --> H["Persist harness version"]
  G -- "no" --> I["Rollback or isolate variant"]
  H --> A
  I --> D
```

A robust loop usually needs three kinds of observability:

- Component observability: prompts, tools, middleware, memory, agents, and policies should be editable and revertible at file or component granularity.
- Experience observability: long trajectories should be distilled into compact evidence, not handed raw to the evolver.
- Decision observability: every edit should state what it expects to fix and what it may regress, so the next run can verify the claim.

## Reading Roadmap

1. Start with production harness anatomy: [Dive into Claude Code](https://github.com/VILA-Lab/Dive-into-Claude-Code), [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents), and [Agent Harness Engineering](https://addyosmani.com/blog/agent-harness-engineering/).
2. Read AHE to understand observability-driven automatic evolution across multiple harness components.
3. Read Life-Harness to see runtime interface adaptation with fixed model and fixed environment.
4. Read RHO for the "no validation set" setting: optimize from past trajectories.
5. Read HarnessBridge for the learnable information-flow policy: observation projection plus action projection.
6. Read HarnessX for composable harness primitives, variant isolation, and harness-model co-evolution.
7. Read "Harness Updating Is Not Harness Benefit" as a warning: producing harness updates and benefiting from them are different capabilities.

## Research Papers

### Architecture and Context

- [Dive into Claude Code](https://github.com/VILA-Lab/Dive-into-Claude-Code) - Source-level analysis of Claude Code as a production coding-agent harness. Useful for understanding permissions, context, tools, hooks, subagents, and persistence.
- [Effective Context Engineering for AI Agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) - Practical framing for context as a finite attention budget; covers prompts, tools, examples, history, and just-in-time retrieval.
- [Harness Design for Long-Running Application Development](https://www.anthropic.com/engineering/harness-design-long-running-apps) - Generator/evaluator separation, criteria-driven feedback, Playwright-based inspection, and long-running iteration loops.
- [Orchestrate subagents at scale with dynamic workflows](https://code.claude.com/docs/en/workflows) - Claude Code workflows as generated, reusable, inspectable subagent orchestration.

### Self-Evolving Harnesses

- [Agentic Harness Engineering: Observability-Driven Automatic Evolution of Coding-Agent Harnesses](https://arxiv.org/pdf/2604.25850) - AHE evolves a coding-agent harness through component, experience, and decision observability. Key surfaces include tools, middleware, memory, and prompts.
- [Learning to Build the Environment: Self-Evolving Reasoning RL via Verifiable Environment Synthesis](https://arxiv.org/abs/2605.14392) - EvoEnv shifts self-improvement from data generation to executable environment synthesis with verifiable oracles.
- [Adapting the Interface, Not the Model: Runtime Harness Adaptation for Deterministic LLM Agents](https://arxiv.org/abs/2605.22166) - Life-Harness converts recurring failures into reusable interventions across action realization, environment contracts, trajectory regulation, and procedural skills.
- [Continual Harness: Online Adaptation for Self-Improving Foundation Agents](https://arxiv.org/abs/2605.09998) - Reset-free online adaptation for embodied agents; alternates between acting and refining prompts, subagents, skills, and memory from past trajectory data.
- [Harness Updating Is Not Harness Benefit: Disentangling Evolution Capabilities in Self-Evolving LLM Agents](https://arxiv.org/pdf/2605.30621) - Separates the capability to produce useful harness updates from the capability to use updated harnesses during task solving.
- [Retrospective Harness Optimization: Improving LLM Agents via Self-Preference over Trajectory Rollouts](https://arxiv.org/pdf/2606.05922) - RHO optimizes harnesses from unlabeled past trajectories using coreset selection, group rollout, self-validation, self-consistency, and pairwise self-preference.
- [HarnessBridge: Learnable Bidirectional Controller for LLM Agent Harness](https://arxiv.org/pdf/2606.12882) - Learns a bidirectional interface controller: observation projection filters what reaches the model, and action projection decides what reaches the environment.
- [HarnessX: A Composable, Adaptive, and Evolvable Agent Harness Foundry](https://arxiv.org/pdf/2606.14249) - Treats the harness as a first-class composable object with typed primitives, trace-driven evolution, variant isolation, and harness-model co-evolution.

- [Training Agents to Evolve with Their Harness: TaoLive Digital Avatar Agent Technical Report](https://arxiv.org/abs/2608.15763) - Studies training agents to use changing Skills, tools, prompts, and Hooks, with frozen-weight evaluation of developer-reviewed harness edits in live commerce. Tags: `co-evolution`, `evaluation`, `tools`, `runtime`.

## Engineering Notes and Blogs

- [Agent Harness Engineering](https://addyosmani.com/blog/agent-harness-engineering/) - A practical taxonomy of harness pieces: filesystem, Git, bash, sandboxes, memory, search, compaction, verification, hooks, and tool choice.
- [Loop Engineering](https://addyosmani.com/blog/loop-engineering/) - Frames long-running agent systems around automations, worktrees, skills, plugins/connectors, subagents, and external memory.
- [Effective Context Engineering for AI Agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) - Good source for prompt altitude, tight context, minimal viable tools, and runtime retrieval.
- [Harness Design for Long-Running Application Development](https://www.anthropic.com/engineering/harness-design-long-running-apps) - Strong practical reference for separate evaluator agents and iterative generation loops.

## Code and Repositories

- [VILA-Lab/Dive-into-Claude-Code](https://github.com/VILA-Lab/Dive-into-Claude-Code) - Architecture analysis and design guide for Claude Code-like systems.
- [china-qijizhifeng/agentic-harness-engineering](https://github.com/china-qijizhifeng/agentic-harness-engineering) - Official AHE implementation.
- [Tianshi-Xu/Life-Harness](https://github.com/Tianshi-Xu/Life-Harness) - Official Life-Harness implementation for deterministic agent benchmarks.
- [wbopan/retro-harness](https://github.com/wbopan/retro-harness) - RHO implementation and project materials.
- [mandyyyyii/HarnessBridge](https://github.com/mandyyyyii/HarnessBridge) - HarnessBridge code, linked from the paper.
- [HarnessBridge on Hugging Face](https://huggingface.co/HarnessBridge) - Model/resource hub for HarnessBridge.

## Open Problems

- Regression foresight: how can an evolver predict what a harness edit will break, not only what it may fix?
- Credit assignment: when prompts, tools, memory, and middleware change together, how do we attribute gains?
- Non-additive components: individually good edits can interfere when stacked. Variant isolation and routing remain underexplored.
- Harness activation: weak agents may fail to load or invoke the right harness artifact at the right time.
- Harness adherence: even when the artifact is loaded, long-horizon instruction following can decay.
- Label-free evaluation: how far can self-preference, self-consistency, and retrospective rollouts go without external labels?
- Security of self-evolving harnesses: how should permissions, hooks, MCP servers, memory writes, and generated tools be sandboxed?
- Information disclosure policy: what should the agent see now, what should be hidden, and what should be retrieved later?
- Human oversight: when should the harness ask for approval, silently enforce a policy, or surface a concise review artifact?
- Harness-model co-evolution: which improvements should remain external as harness structure, and which should be internalized through training?

## Contribution Template

Use this format when adding a resource:

```markdown
- [Title](URL) - One-sentence description. Tags: `context`, `tools`, `memory`, `observability`, `evaluation`, `safety`, `runtime`, `co-evolution`.
```

Suggested metadata:

```markdown
**Type:** paper / code / blog / benchmark / dataset
**Harness surfaces:** prompts, tools, memory, middleware, control flow, evaluation, environment, permissions
**Evolution mode:** manual / offline automatic / online automatic / retrospective / learnable controller / model-harness co-evolution
**Evidence:** benchmark result, ablation, case study, production report
```

## Naming Notes

Possible repository names:

- `awesome-harness-self-evolving`
- `awesome-self-evolving-harness`
- `awesome-agent-harness-evolution`
- `awesome-harness-engineering`

The most natural English name is probably `awesome-agent-harness-evolution`; the most direct match to the current idea is `awesome-self-evolving-harness`.
