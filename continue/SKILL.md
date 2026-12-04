---
name: continue
description: Write a continue doc that lets any agent, on any model, pick up this work cold, or resume or close one. Use when the user says "continue", "save where we are", "hand this off", "resume <name>" or "done <name>", or when the session is running low on context or usage.
argument-hint: "[two-word name] | resume [hint] | done [hint] | quick [name]"
---

# continue: hand work off to any agent

A **continue doc** is a short Markdown file that holds the state of one piece of work, written so a brand-new session with no conversation history can pick it up, **whatever agent or model that session runs on**.

The point: the state of the work belongs to the user, in a plain file, not to one model's chat history. A cheaper model can do the routine steps from it, and a stronger model can take over with a small read and still have what it needs.

This file is plain instructions. Claude Code loads it as a skill; any other agent can be told "read `SKILL.md` and follow it".

## Settings

| Setting | Default | Change it by |
|---|---|---|
| Where docs live | `continue/` in the current project folder (the repo root, if it is a git repo) | Set `CONTINUE_DIR` |
| Where finished docs go | `$CONTINUE_DIR/archive/` | Edit this table |
| File name | `YYYYMMDD-Two Words.md` (today's date, two-word name) | Use the user's name for it if they give one |

Any folder every agent you use can reach works, on one machine or several. A git repo you back up is better, because you get history for free and every machine can pull it.

## Pick the mode

| The user says | Mode |
|---|---|
| `resume [hint]`, or this session has done no real work yet and a matching doc exists | **Resume** |
| `done [hint]` | **Close** |
| `quick [name]` | **Capture**, short version |
| anything else | **Capture** |

Do not overwrite a doc from a session that has nothing new to add.

## Capture

1. **Find the thread.** List `$CONTINUE_DIR`. If a doc for this work exists from today, update it in place. If it is from an earlier day, write a new one and supersede the old one (step 6).
2. **Gather state from this conversation.** The user's own requests are the backbone. Note what was decided and why, and what was tried and failed.
3. **Verify live state. Do not trust memory of it.**
   - If you used git, `git status -sb` in every repo touched. Uncommitted or unpushed work is the first thing a new session will not know about.
   - Anything left running: background jobs, containers, scheduled tasks.
   - Links to pull requests, issues or other artifacts.
   Mark anything you could not check as *(unverified)*.
4. **If you use git, commit the session's work** (and push, if there is a remote), so the doc points at real commits. Check the staged diff for secrets and large files first. If something is left uncommitted, say so in the doc.
5. **Write the doc** from `template.md`. Rules:
   - Write for a smart colleague who has never seen this conversation or this environment. No "as we discussed."
   - Sections 1 to 11 are **agent-neutral**: write "run the tests", not the name of one vendor's tool. Tool-specific tips go only in **Agent notes** at the bottom.
   - Every line should be something the next agent would otherwise have to rediscover.
   - **Secrets by name only.** Name the vault item or environment variable, never the value.
   - Tag each next action with what it needs: `[any]` (reading and writing files), `[shell]` (a terminal), `[access]` (credentials, or another machine if you have one), `[user]` (a decision only the user can make).
6. **Supersede the old doc**, if there is one: set its `status` to `superseded`, add a line under its title pointing to the new doc, and move it to the archive folder.
7. **If the docs are in git, commit** only the files you wrote or moved.
8. **Report** in two or three lines: the doc's path, the resume phrase, and anything that could not be committed or verified.

**Quick version** (usage nearly out): verify only uncommitted work and anything running, and write sections 1, 3, 4, 5, 7, 9 and 10. Better a short doc than none.

## Resume

1. Find the doc that matches the hint in `$CONTINUE_DIR`. If more than one matches, ask which.
2. Read it top to bottom. Find your row in **Pickup by agent** and skip Agent notes meant for other agents.
3. Re-check anything the doc marks *(unverified)* and anything that may have changed since its date.
4. Tell the user in one line what you are picking up and the first action, then do it.
5. Respect **Decisions**. Do not reopen them unless the user does, or new evidence says one is wrong; if so, say so before changing course.

## Close

When the user says the work is finished: set `status: done`, add a one-line outcome under the title, move the doc to the archive folder, and commit if the docs are in git. Never delete a continue doc; the archive is the history.

## Handoff, not record

A continue doc looks forward and is short-lived. If the user also keeps long-term notes, tag anything in **Gotchas** worth keeping as `[unfiled]` so it can be copied there later. Nothing else is needed for the skill to work.
