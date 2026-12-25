# Meshnote skills for AI agents

Four skills that teach an AI agent how to work with [Meshnote](https://meshnote.io): a wiki your AI tools read and keep up to date, and one place to connect your other services.

An agent that only sees the tool list can call a tool. It does not know when to save a decision, or that it should ask before it changes something in Linear. These skills tell it.

| Skill | What it does |
|---|---|
| [`meshnote`](skills/meshnote/SKILL.md) | The basics: pick a project, find and read pages, write safely, undo a change, run the built-in workflows, connect, fix errors. |
| [`meshnote-memory`](skills/meshnote-memory/SKILL.md) | Use Meshnote as long-term memory: look things up before answering, save decisions and facts as you talk. |
| [`meshnote-connectors`](skills/meshnote-connectors/SKILL.md) | Use the services you connected to Meshnote (Linear, Notion, Stripe and more): find a tool, run it, ask before open-ended changes, keep useful answers in the wiki. |
| [`meshnote-sources`](skills/meshnote-sources/SKILL.md) | Add links and documents, and turn them into linked pages that point back to the source. |

## Install

Any agent that reads skills (Claude Code, Codex, Cursor and others):

```bash
npx skills add nichovski/meshnote-skills
```

Claude Code as a plugin, which also adds the Meshnote connection:

```bash
claude plugin marketplace add nichovski/meshnote-skills
```

```bash
claude plugin install meshnote@meshnote-skills
```

Or copy the folders from `skills/` into your agent's skills folder.

## Connect Meshnote

You need a Meshnote account with an active plan. With the Claude Code plugin, run `/mcp` and sign in. Everywhere else, add this MCP server and sign in:

```
https://meshnote.io/mcp
```

On the sign-in page you choose the projects, whether the agent may change anything (off at first), and which connected services it may use.

- **ChatGPT** uses `https://meshnote.io/mcp/chatgpt`, without connectors.
- **Connectors** are set up at [meshnote.io/connectors](https://meshnote.io/connectors). Each one is Off for every AI tool until you allow it.

## Memory in every session

Do this one if you want memory. Skills load only when the agent thinks they match, and it sometimes misses a decision that comes together with another task. To make memory a fixed habit, add the short text from [`meshnote-memory`](skills/meshnote-memory/SKILL.md#make-it-a-habit-in-every-session) to your `CLAUDE.md`, `AGENTS.md` or custom instructions.

## Try it

> What do we know about Northwind? Check Meshnote.

> We decided to launch on 14 March, because the export needs two more weeks. Save that.

> Look at our Linear issues through Meshnote and tell me which ones are stale. Don't change anything.

> How many signups did we have this week? Check PageDuel through Meshnote.

The agent may save such an answer to your wiki on its own, and tells you where. It should not save long lists of people or private messages unless you ask.

## What the agent should ask first

Deleting a page or source, creating a project, any change in a connected service that you did not name exactly, and saving a service's answer into a project other people can see. These are instructions, not a lock. For a hard limit, connect read-only or set a connector to Read.

## Links

- Support: [meshnote.io/support](https://meshnote.io/support), hi@meshnote.io
- [Privacy](https://meshnote.io/privacy)

License: MIT-0.
