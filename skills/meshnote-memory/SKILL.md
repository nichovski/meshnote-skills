---
name: meshnote-memory
description: Use when the user says "we decided", "we are moving to", "from now on", "remember this", or gives a reason for a choice, a lasting fact, a preference or a correction - including when the same message also asks for a code or file change. Also use when a piece of work is finished, or the user asks about earlier decisions, people, customers or past work. Saves to and recalls from Meshnote, the user's long-term memory; the user does not have to mention it.
---

# Meshnote as memory

What is only said in chat is gone in the next session. Meshnote is where it stays, for you and for every other AI tool the user connects.

The `meshnote` skill has the exact write steps. The short version: `get_schema`, search, `write_page`, index and links, `append_log`.

## Recall before you answer

When the question or task touches the user's projects, people, customers or earlier choices:

1. `list_projects`, then `search_wiki` in the project that fits.
2. `read_page` on the best hits.
3. Answer from the pages and name them as `[[wikilinks]]`. If nothing is there, say that the wiki does not have it. Do not fill the gap with a guess.

Skip this for questions that have nothing to do with the user's own work.

## Save in the same turn

A request can hold two jobs: "We decided X, change the config." The config is one job, the decision is the other. The turn is done when both are done.

| The user | Save |
|---|---|
| decides something | A decision page: what, why, what was rejected, date |
| replaces an earlier decision | A new page, and mark the old one as superseded with a link to the new one |
| states a lasting fact (a date, a price, an owner) | Update the page about that thing |
| corrects you or states a preference | The page the schema names for this, or the page about that subject |
| finishes a piece of work | What changed and what is still open, on the project's page |

Do not save: passwords, keys or tokens, small talk, half-made ideas (unless asked), or what the code and its git history already show.

**Which project?** The one that fits the subject. If there is a project list in the user's instructions, follow it. If none fits, ask once. Never create a project on your own.

Write the reason, not only the result. "SQLite, because there is one writer now" helps in six months. "Changed db to sqlite" does not.

End your reply with one line that says what you saved and where. If you could not save it, say that instead.

## Keep private things private

Content from a personal or private project does not go into other projects, web searches or connected services, unless the user asks for exactly that.

## Make it a habit in every session

Skills load when they match. For memory that always works, offer to add this text to the user's `CLAUDE.md`, `AGENTS.md` or custom instructions, with their own projects filled in:

```markdown
## Memory: Meshnote

Meshnote (MCP) is my long-term memory.

- Before you answer about my projects, decisions, people or past work: `search_wiki`, then `read_page`. Cite the pages.
- When I decide something or tell you a lasting fact, save it to Meshnote in the same turn, also when I asked for something else as well.
- Before the first write in a project, call `get_schema` and follow it. After a write, update the index and call `append_log`.
- Never save passwords or keys. Never create a project without asking.

| Project | Use for |
|---|---|
| `my-project` | ... |
```
