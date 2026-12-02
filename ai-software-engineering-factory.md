# AI Software Engineering Factory

Notes from a ChatGPT explainer (December 2026) on two videos about configuring Claude Code to operate less like a single developer and more like an entire software engineering team. The first video explains the shift toward autonomous AI engineering; the second covers a specific implementation its creator calls the "Omega setup" or "God Mode" (his branding, not an official Claude Code mode).

## 1. The fundamental difference

**Traditional AI coding:** you are responsible for managing every step, finding mistakes and prompting the AI again.

**Agentic software engineering:** you manage the objective. The orchestrator manages the work, delegation, verification and retries.

The important distinction is that you stop micromanaging the implementation and start defining goals, constraints and conditions for success.

## 2. Agents, loops, graphs and self-improvement

Four concepts that build upon each other:

- **Agents** - multiple independent AI workers with specialized responsibilities and their own context windows.
- **Loops** - agents repeatedly perform work, check the results and fix problems until a defined condition is met.
- **Graphs** - tasks become interconnected nodes with dependencies. Independent tasks run concurrently; dependent tasks wait for their prerequisites.
- **Self-improvement** - agents analyze previous failures and propose improvements to their instructions, skills and development procedures.

Self-improvement does not mean retraining the model itself. It means improving the engineering system surrounding it.

## 3. The six-step Omega setup

| Step | Configuration | Purpose |
| --- | --- | --- |
| 1 | Opus 5.5 with high reasoning effort | Planning and orchestration |
| 2 | Haiku 5.5 subagents | Fast, inexpensive execution |
| 3 | Verification loops | Automatically fix failures |
| 4 | Context compaction at 40-60% | Manage context consumption |
| 5 | Structured project files | Persistent project knowledge |
| 6 | Self-improving skills | Learn from previous mistakes |

Claude Code officially supports custom subagents, skills, hooks, context compaction and multi-agent orchestration. These are real capabilities, although the creator's particular configuration is not necessarily optimal.

### Why use different AI models?

Think of Opus as your principal engineer, Sonnet as your senior developers and Haiku as your execution workforce.

| Model | API input cost per million tokens | API output cost per million tokens |
| --- | --- | --- |
| Opus 5.5 | $4.00 | $20.00 |
| Sonnet 5.5 | $2.00 | $10.00 |
| Haiku 5.5 | $0.10 | $0.50 |

Standard API rates shown, using Haiku's starting pricing tier. Actual costs depend on token usage, pricing tiers and caching. At those rates, Haiku is 40 times cheaper per token than Opus.

You could use Opus to make expensive architectural decisions and Haiku to perform well-defined tasks such as writing simple tests, updating documentation and implementing straightforward changes. More difficult implementation tasks could be escalated to Sonnet or Opus.

## 4. What graph engineering actually means

Think of this as something similar to a GitHub Actions workflow, except the individual jobs can reason, write code and respond to failures. Instead of the model randomly jumping between tasks, the graph establishes which work must happen first, which work can run in parallel and what happens when something fails.

## 5. How the project folder works

Approximately what the proposed folder structure looks like, expanded into a practical example:

| Path | Purpose |
| --- | --- |
| `my-project/CLAUDE.md` | Project-wide engineering rules |
| `docs/architecture.md` | System design |
| `docs/progress.md` | Current progress |
| `docs/decisions.md` | Architectural decisions |
| `docs/issues.md` | Known problems |
| `.claude/agents/builder.md` | Implementation agent |
| `.claude/agents/reviewer.md` | Code review agent |
| `.claude/agents/tester.md` | Testing agent |
| `.claude/skills/frontend/SKILL.md` | Frontend development |
| `.claude/skills/test-runner/SKILL.md` | Testing procedures |
| `.claude/skills/code-review/SKILL.md` | Review standards |
| `.claude/skills/reflect/SKILL.md` | Learn from failures |
| `src/` | Application code |
| `tests/` | Automated tests |

The distinction between these files is important:

- **CLAUDE.md:** what the agent should know about your project.
- **Agents:** who should perform the work.
- **Skills:** how specific work should be performed.
- **Hooks:** programmatically enforced rules and automated actions.
- **Docs:** what has happened and what has been learned.

## 6. How the self-improving part works

Suppose the agent keeps introducing a bug because it forgets to validate user input.

**Iteration 1:** agent writes code. Security review failed: missing input validation.

The reflection agent identifies the root cause: the backend development skill doesn't require input validation.

Proposed skill improvement:

- Validate all external inputs.
- Add tests for malformed requests.
- Reject invalid inputs before processing.

**Iteration 2:** agent follows the improved skill. Security review passed.

Over time, the collection of skills could improve based on actual mistakes made across projects.

Require review and regression testing before allowing an agent to permanently modify its own skills. Otherwise, self-improvement can easily become self-degradation.

## 7. Using this across many projects

Rather than manually configuring this separately for every project you own, create a reusable AI engineering harness that can be installed in any repository.

It could follow a standard development workflow: feature branches, integration into a dev branch, draft pull requests, passing CI and human approval before merging.

You could give it a single instruction like:

> Implement the next milestone for this project. Analyze the existing architecture, divide the milestone into tasks, delegate implementation, write tests, perform security and code reviews, verify CI, update documentation and create a draft pull request.

The harness would manage the individual engineering tasks.

## 8. Is everything in these videos true?

| Claim | Assessment |
| --- | --- |
| Opus can orchestrate cheaper agents | Supported |
| Multiple agents can work in parallel | Supported |
| Agents can execute verification loops | Supported |
| Agents can use reusable skills | Supported |
| Agents can improve their own instructions | Possible, with safeguards |
| 40% context compaction is optimal | Not established |
| 95% of Anthropic engineers use self-improving loops | Not independently verified |
| Hundreds of agents always produce better results | Not necessarily |
| Prompt engineering is dead | Exaggeration |

The explainer examined the visible frames and captions of both clips and checked the relevant official documentation, rather than relying on a complete audio transcript. The 95% statistic traces to a social-media post without independent confirmation.

## 9. What to learn next

This field is increasingly referred to as agent harness engineering, agent orchestration or graph engineering. Official resources to start with:

- [Claude Code subagents](https://code.claude.com/docs/en/sub-agents)
- [Claude Code agent teams](https://code.claude.com/docs/en/agent-teams)
- [Claude Code skills](https://code.claude.com/docs/en/skills)
- [Claude Code hooks](https://code.claude.com/docs/en/hooks)
- [Anthropic's guide to building effective agents](https://www.anthropic.com/research/building-effective-agents)

The same architectural principles apply beyond Claude: they work with Codex or other coding agents too.

You are no longer just engineering software. You are engineering the system that engineers your software.
