# continue-skill

A small skill that lets any AI agent hand work to another through a plain Markdown file called a **continue doc**, no matter the LLM. Whatever agent or model comes next can pick the work up from it cold.

## What it solves

Long AI sessions get expensive, and most of the cost is the model re-reading its own history. Usage limits also tend to hit in the middle of a task, and a few days away is enough to lose the thread.

A continue doc puts the state of the work in a file you own instead of in one model's chat history. When a session ends, the agent writes down what is done, what is next, what was decided and what did not work. The next session, from the same agent or a different one, reads a couple thousand tokens and keeps going.

That also means you can pick the model for each step: a cheaper one for the routine work, a stronger one when something gets hard, without either one needing the other's conversation.

## Quick start

1. Copy the `continue/` folder into a place your agent loads skills from:
   - **Claude Code:** `~/.claude/skills/continue/`, or `.claude/skills/continue/` inside a repo.
   - **Codex, OpenCode, Gemini CLI or other agents:** wherever that agent loads skills, or add one line to its `AGENTS.md` (or equivalent): "To hand off or resume work, read `continue/SKILL.md` and follow it."
   - **Any chat model:** paste `continue/SKILL.md` into the chat.
2. At the end of a session, say "continue". The agent writes a doc to `continue/` in your project.
3. In a new session, any agent, say "resume" and the doc's two-word name.

By default docs go in a `continue/` folder in the current project. Set `CONTINUE_DIR` to keep them in one shared folder instead.

## Two models on one Linux machine

This is the smallest setup, and it is enough to get the value:

1. You are working in `~/projects/myapp` with Claude Code. The session is getting long, or your usage is running low.
2. You say "continue". Claude Code checks `git status`, commits the work and writes `continue/20261204-Postgres Move.md`.
3. You open Codex in the same folder and say "read `continue/SKILL.md`, then resume postgres move".
4. Codex reads the doc, finds its row in **Pickup by agent**, re-checks anything marked unverified and starts on the first next action.

No server, no extra service, no special notes system.

## More than one machine

The doc does not care where it was written. Any machine that can reach the same work area can resume from it: a laptop, a desktop, a server you SSH into. Common ways to share the work area:

- **A git repo** every machine pulls. The agent commits the doc with the work, so `git pull` brings both.
- **A shared or synced folder,** like a network share or a sync tool.
- **`CONTINUE_DIR` pointed at shared storage,** so every project's docs land in one place.

The doc's **Reconnect** section says where the work runs and how to get back to it, so an agent on another machine knows what to reach.

If you do keep long-term notes, the doc's **Gotchas** section tags anything worth keeping as `[unfiled]` so you can copy it over later.

## What a good continue doc looks like

See [`examples/20261204-Postgres Move.md`](examples/20261204-Postgres%20Move.md): a filled-in doc for a made-up project, moving a small web app from SQLite to Postgres.

## What's here

| File | What it is |
|---|---|
| `continue/SKILL.md` | The instructions: capture, resume, close and quick |
| `continue/template.md` | The continue doc layout |
| `examples/` | One filled-in continue doc |

## The ideas that matter most

1. The state lives in a file you own, not in a chat history.
2. Write for a stranger who has never seen the conversation.
3. Keep the core sections vendor-neutral; tool-specific tips go at the bottom.
4. Record decisions and dead ends, not only next steps.
5. Verify live state before writing; mark what you could not check.
6. Secrets by name only.

## License

MIT. See [LICENSE](LICENSE).

Written by Bryan Scott. This is a generic starter, not my working copy: adapt it to how you work.
