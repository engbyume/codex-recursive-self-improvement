# Codex Recursive Self-Improvement

An evidence-driven skill for ChatGPT models using the Codex harness. It helps an
agent learn from mistakes by capturing the failure, finding the narrow cause,
adding a small guard, and verifying the result.

This is operational self-improvement, not true recursive model self-improvement.
It does not change model weights or hidden system behavior. It improves future
work through user-approved skills, checks, runbooks, and durable learning records.

## Included files

- `SKILL.md`: the installable skill.
- `skills/programmatic-tool-calling/SKILL.md`: the mandatory pre-tool applicability audit.
- `evals/evals.json`: realistic prompts for checking the skill's behavior.
- `evals/programmatic-tool-calling.json`: prompts for checking direct, parallel,
  programmatic, unavailable, and no-tool decisions.
- `LICENSE`: MIT license.

## Install

Copy `SKILL.md` into the Codex skill directory used by your environment, for
example as `codex-recursive-self-improvement/SKILL.md`, or point your compatible
skill loader at this repository.

## Design principles

- Mandatory post-action use: invoke the skill after every task and every material
  action, with a minimal `not promoted` result when no lesson exists.
- Mandatory pre-tool auditing: decide whether direct, parallel, or programmatic
  execution fits before the first tool call of every task.
- Evidence before explanation.
- Current user corrections and live sources outrank stale memory.
- Knowledge, capability, authority, and observed evidence stay separate.
- Durable changes are small, reversible, and user-approved.
- Loaded runtime state and external results require readback.
- Public content stays portable and excludes secrets, raw private prompts, and
  machine-specific paths.

## Evaluation

Use the prompts in `evals/evals.json` as a small qualitative test set. A useful
result should identify the failure class, propose a bounded guard, preserve the
authority boundary, and state what evidence is still missing.

## License

MIT. See `LICENSE`.

## Keeping This Repo Up to Date

GitHub repositories do not auto-update after a `git clone` or ZIP download. Your local copy stays at the downloaded commit until you pull updates.

### Manual Update

```bash
git pull origin main
```

If you installed this via a skill/plugin CLI (such as `npx skills`, `agy plugin`, or `claude plugin`), run that tool's update command (for example, `npx skills update`).

### Automatic Updates (Optional)

To keep a local clone automatically synced every day (for example at 9:00 AM), add a cron job:

```bash
(crontab -l 2>/dev/null; echo "0 9 * * * cd /path/to/codex-recursive-self-improvement && git pull --ff-only origin main >/dev/null 2>&1") | crontab -
```

> **Note for AI Agents:** If the user asks you to install this repository as a skill/tool or keep it current, clone it with `git clone` (not a ZIP download), inform them that GitHub repos do not auto-update on their own, and offer to run `git pull` or configure the daily `git pull --ff-only` cron job above.
