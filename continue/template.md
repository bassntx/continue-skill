---
title: "Continue: {Two Words}"
date: YYYY-MM-DD
status: active            # active | superseded | done
pickup: any               # least capability the NEXT action needs: any | shell | access
tags: [continue]
---

# Continue: {Two Words}

> **How to use this doc.** Resume with "resume {two words}". Find your row in *Pickup by agent*, read the files it names, and start at *Next actions*. Skip Agent notes meant for other agents. Supersedes: {previous doc, or none}.

## 1. What this is

{The goal in two to five sentences, and why it matters.}

## 2. Where things stand

### Done and verified
- {What is done, and how you know: test run, commit, page checked.}

### In flight
- {Anything running or half-finished right now.}

### Not started
- {What is left.}

## 3. Next actions, in order

1. `[any]` {First action, doable right now.}
2. `[shell]` {...}
3. `[user]` {A decision only the user can make.}

## 4. Pickup by agent

| Agent | Can do from here | Read first | Blocked on / needs the user for |
|---|---|---|---|
| {Agent A} | | | |
| {Agent B} | | | |
| Any other agent | | | |

## 5. Dependencies

| Need | Kind (tool, service, access, credential) | How to get it |
|---|---|---|
| | | |

Credentials by name only, never the value.

## 6. Reconnect

- **Repos and branches:** {repo, branch, last commit}
- **Where it runs:** {service, container or machine, and how to check it}
- **Links:** {pull requests, issues, dashboards}
- **Commands that worked:** {exact commands}

## 7. How it works

{The mental model: how the pieces fit, why this approach, vocabulary a newcomer needs.}

## 8. Decisions, don't re-litigate

- {Decision}: {a few words of why}.

## 9. Gotchas and dead ends

- {What failed and why, one line each.} Tag anything worth keeping long term as `[unfiled]`.

## 10. Open questions for the user

- {Omit this section if there are none.}

## 11. Related

- {Earlier continue doc, notes, links.}

## Agent notes

### {Agent A}
- {Tool-specific tips. Other agents skip this.}
