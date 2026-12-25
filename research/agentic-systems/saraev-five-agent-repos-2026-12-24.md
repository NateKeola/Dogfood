# Five repositories from Saraev Archive: agent development and evaluation

Reviewed: 2026-12-24 (Pacific)

## Source and scope

[Instagram Reel by @saraevarchive](https://www.instagram.com/reels/DhS4zM_IbzX/). Its caption names five GitHub repositories and describes planning, verification, experimentation, orchestration and reusable recipes. The caption was inspected directly; the spoken narration was not transcribed. Each repository's primary README was checked. This is a documentation-level review, not an installation, code audit, benchmark, or validation of social-media claims about autonomous project completion or popularity.

## Comparison

| Repository | Category | Strongest use | Suggested treatment |
|---|---|---|---|
| [obra/superpowers](https://github.com/obra/superpowers) | Coding-agent workflow | Design agreement, task decomposition, test-first implementation, independent review | Trial on one sizable feature; check overlap with existing planning skills |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | Portable engineering skills | Explicit quality gates, focused review, accessibility and testing | Start with one or two narrowly scoped skills |
| [karpathy/autoresearch](https://github.com/karpathy/autoresearch) | Experimental training loop | Fixed-budget comparisons; retain measurable improvements | Borrow the method; the actual program targets small model training |
| [crewAIInc/crewAI](https://github.com/crewAIInc/crewAI) | Python agent orchestration | Role-based work and deterministic event-driven flows | Consider for standalone applications, not as a mandatory layer on coding agents |
| [anthropics/claude-cookbooks](https://github.com/anthropics/claude-cookbooks) | Example library | Tool use, retrieval, evaluation, vision and staged agent workflows | Reference relevant recipes instead of adopting a new framework |

## 1. Superpowers

Composable skills structure engineering work around clarifying requirements, getting design approval, making an implementation plan, incremental testing and task-level review. Its README documents native Claude Code and Codex integrations, among other harnesses. Deployment and privileged actions still require appropriate approval. Avoid duplicating the same planning gate in several tools.

**Suggested trial:** Apply the workflow to a small feature with explicit acceptance criteria; compare defects, rework and time spent reviewing against the normal workflow.

## 2. Agent Skills

Addy Osmani's collection packages skills across specification, architecture, development, test, review and shipping. It also includes focused review, requirements interrogation, accessibility, web performance and test-driven-development guidance. The README describes selective installation as well as a full collection install. Start by reading the individual skill and checking its trigger and exit criteria before installing.

**Suggested trial:** Review a small pull request with the code-review-and-quality skill. Require test evidence, distinguish failed from untested cases, and compare the findings against an independent reviewer.

## 3. Autoresearch

Karpathy's repository is an autonomous experiment harness for a simplified nanochat training setup. The documented design holds data preparation and evaluation fixed, lets the agent modify training code, runs each experiment under a five-minute budget, evaluates validation bits per byte, and retains or discards the change. The repository lists a single NVIDIA GPU, Python 3.10+, and uv; it is not a generic optimizer, and compute/agent usage can cost money.

**Transferable pattern:** Freeze the baseline, inputs and scoring protocol. Define a bounded edit surface and time/cost budget. Change one variable per experiment, log the outcome and preserve the best verified result. Use independent held-out tests to catch metric gaming. Keep permissions and isolation enabled.

**Suggested trial:** Compare two image-render configurations on the same synthetic references, or two video-render configurations on the same script. Measure quality, runtime and failure rate. Do not infer audience performance from an offline rendering score.

## 4. CrewAI

CrewAI separates collaborative role-based Crews from event-driven Flows. Use the latter for explicit control points and the former when work benefits from specialization. One example architecture is discovery → evidence extraction → independent review → structured report. The project is written for Python and offers a separate commercial control plane. Actual model, hosting and monitoring costs depend on the deployment.

**Suggested trial:** Use synthetic documents and a small role-based pipeline. Inject a failed worker, missing evidence and exhausted budget; confirm the final status remains partial instead of silently treating the run as successful.

## 5. Claude Cookbooks

Anthropic's library contains mostly Python examples for tool use, retrieval-augmented generation, classification, vision, summarization, structured output and automated evaluation. Most examples require a Claude API key. The instructional patterns can be adapted to other providers, but behavior and pricing must be verified for the intended runtime.

**Suggested trial:** Select a relevant evaluation recipe, build a small held-out test set and adapt it to the existing model interface. Keep provider-specific code separate from the evaluation contract.

## Practical adoption order

1. Pick a specific Agent Skills quality gate rather than install every skill.
2. Use Superpowers for tasks that actually need design and execution coordination; avoid conflicting duplicated planning instructions.
3. Adopt Autoresearch-style measurement for a task with an objective baseline, fixed input, bounded cost and clear stopping rule.
4. Reference the cookbooks as specific implementation examples.
5. Introduce CrewAI only where a standalone workflow has a real orchestration requirement.

Before adopting anything, inspect the current license and dependencies, pin the reviewed version, assess network access and telemetry, run a synthetic fixture in isolation, and compare the outcome with the existing workflow. No installation, external model call, or project modification is implied by this reference entry.

## Primary references

README files checked on the review date:

- [Superpowers](https://github.com/obra/superpowers) — README blob `881663f720be7160e1502c790eab011796d3f278`
- [Agent Skills](https://github.com/addyosmani/agent-skills) — README blob `0cf437f9e6a40e764b01bd1a9716ffa2a1dc07ed`
- [Autoresearch](https://github.com/karpathy/autoresearch) — README blob `953ea55d5599c45c1be7dad93ec03e47dfa7df9d`
- [CrewAI](https://github.com/crewAIInc/crewAI) — README blob `7c049f36e74f8af344ff4c06b6450bc10c7934b2`
- [Claude Cookbooks](https://github.com/anthropics/claude-cookbooks) — README blob `9db54e5c33568f3102cd5fec682314489bcfc9fd`
