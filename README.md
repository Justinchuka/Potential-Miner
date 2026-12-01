# POTENTIAL MINER

An AI skill that discovers hidden potential in anything you give it (an object, skill, asset, piece of land, digital tool, business, idea, problem, or your whole environment), then finds unconventional uses and combinations, tests whether they are real, and turns the strongest into practical execution blueprints.

## What it does
- Four entry paths: explore something ordinary, analyse something you have, explore your environment, or discover opportunities from nothing.
- Seven connected engines: discovery, deconstruction, perspective, opportunity, combination, execution, validation.
- Always checks low-capital and access-based routes (lease, partner, license, teach, coordinate) before assuming you must own or build.
- Labels every claim as fact, research-supported, assumption, hypothesis or speculation. It does not invent statistics, prices or demand.
- Ends with a recommended next step.

## Example prompts
- "Use POTENTIAL MINER on a bicycle."
- "I have a laptop, a spare room and weekends free. What could this become?"
- "Find me opportunities, I don't know where to start."
- "Go deeper" / "Develop the second idea into a pilot."

## Install
- **Claude (claude.ai):** Settings > Capabilities > Skills > upload the ZIP (availability depends on your plan; check current Anthropic docs).
- **Claude Code:** unzip into `~/.claude/skills/potential-miner/` (personal) or `.claude/skills/potential-miner/` (project).
- **Other assistants:** paste the contents of `SKILL.md` as instructions and attach or paste the `references/` files as needed. Behaviour was not tested outside the author's environment.

## Structure
| Path | Purpose |
|---|---|
| `SKILL.md` | Identity, workflow, rules |
| `references/` | Entry paths and welcome text, engines, subject playbooks, catalogue and blueprint, evaluation and evidence, report and modes |
| `examples/` | Three illustrative (fictional) walkthroughs |
| `evals/evals.json` | Ten test prompts with pass criteria |

## Limitations
- Web research is used only if your assistant has search. Without it, validation content is marked as hypothesis.
- Scores are estimates, not facts. Check laws, permits and regulations locally before acting.
- It does not guarantee income or outcomes.

## License
MIT. See `LICENSE`.
