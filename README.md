# ai_artifacts

A collection of reusable Copilot customization artifacts, including agents, skills, prompts, and guardrails.

## Agents

| Artifact | Purpose |
| --- | --- |
| [Copilot Customization Optimizer](Agents/copilot-customization-optimizer.agent.md) | Advises on, creates, modifies, audits, and converts Copilot customizations such as agents, instructions, skills, prompts, and hooks. |
| [Top-Down Designer](Agents/top-down-designer.agent.md) | Creates top-down system and module design documentation and coordinates implementation and review subagents. |
| [Design Implementer](Agents/design-implemented.agent.md) | Implements module code and tests strictly from an approved `DESIGN.md`. Sub-agent for the [Top-Down Designer](Agents/top-down-designer.agent.md) agent |
| [Design Reviewer](Agents/design-reviewer.agent.md) | Reviews implementations and tests against `DESIGN.md` specifications and general best practices. Sub-agent for the [Top-Down Designer](Agents/top-down-designer.agent.md) agent |

