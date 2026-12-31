# claude-coordinator

A skill for Claude Code in the **Claude Desktop app**. It turns one session into the coordinator of all your other sessions.

You talk to one session. It sends each task to the right session, with the right model, and tells you what is going on everywhere.

You say, in any session:

> Tu es le nouveau coordinateur

or, in English:

> You are the new coordinator

## Install

You need the **Claude Desktop app** with Claude Code sessions. The skill does not work in the terminal alone, because it uses the
session tools of the app.

**The easy way:** paste this in a Claude Code session.

> Install the skill from https://github.com/RenaudLavoisier/claude-coordinator: clone it into `~/.claude/skills/claude-coordinator`.

**Or run one command** in a terminal:

```bash
git clone https://github.com/RenaudLavoisier/claude-coordinator.git ~/.claude/skills/claude-coordinator
```

**Then try it:** open a new session in the app and say "You are the new coordinator". The session takes the title `Coordinator` and
shows the state of your sessions. The skill works in every project, with nothing else to set up. To change how it behaves, see [Settings](#settings).

| To | Run |
|---|---|
| Update | `git -C ~/.claude/skills/claude-coordinator pull` |
| Remove | Delete the folder `~/.claude/skills/claude-coordinator`, and `~/.claude/claude-coordinator` for your settings |

## What it does

| You want to | The coordinator |
|---|---|
| Start a task | Proposes a model and an effort level, waits for your yes, then starts a session with a complete brief |
| Continue a task | Finds the session that already has the context and sends it your message |
| Know where things stand | Shows a table: session, state, pull request, and what waits for you |
| Answer a question from a session | Relays your answer, in your exact words when you approve something |
| Tidy up | Gives sessions clear titles, and proposes to archive the finished ones |
| Keep going for days | Watches its own context and hands over before it is full, without losing the sessions |

**It does not do the work itself.** This keeps its context small, so it can follow your work for longer. It uses the lightest
option that fits:

| Your request | Who does it |
|---|---|
| A quick question, one or two reads | The coordinator |
| A question that needs more reading, with nothing to change | A subagent: a short-lived helper that returns only the answer |
| Any change, a call to another skill, or work that you want to follow | A session |

## How a task goes through

```mermaid
flowchart TD
    A[You ask for something] --> Q{Only a question,<br/>nothing to change?}
    Q -- Yes --> R[The coordinator answers,<br/>with a subagent if needed]
    Q -- No --> B{Does a session already<br/>have the context?}
    B -- Yes --> C[Send the task to that session]
    B -- No --> D[Choose a model and an effort]
    D --> E{You confirm?}
    E -- Yes --> F[Start a new session with a full brief]
    E -- No, you choose --> F
    C --> G[The session works and<br/>reports in a few words]
    F --> G
    G --> H[The coordinator checks and tells you]
```

Example:

> **You:** Fix the timeout on the order sync, we don't know where it comes from.
>
> **Coordinator:** Pour cette tâche, je te conseille Opus 5.6, effort high : cause inconnue, risque en production. Valides-tu ?
>
> **You:** Oui
>
> **Coordinator:** *(starts the session and gives you its link)*

## How it chooses the model and the effort

No model is written in the skill. The coordinator decides for each task, with up-to-date information:

1. **Which models exist?** It reads the list that your app offers, and the
   [official overview](https://platform.claude.com/docs/en/about-claude/models/overview). It does this once per conversation. So a
   model that comes out tomorrow is proposed as soon as your app offers it.
2. **What does the task need?** It looks at what is unknown, the cost of an error, how the result will be checked, and how long the
   session must work alone.
3. **What is the best choice?** The lightest model that should succeed the first time, because a failed session costs more than a
   better model.
4. **What about you?** It looks at your plan limits and your usual choices. If it disagrees with your usual choice, it says so and
   shows both.

You always have the last word. If you name the model and the effort yourself, it does not ask.

## How the handover works

A long conversation fills the context. The app then compacts it, and details are lost. The coordinator acts before that.

These are the default values. You can change them in the [settings](#settings).

| Context used | What it does |
|---|---|
| Under 70% | Works normally |
| 70% or more | Finishes routing the current request, then hands over |
| 85% or more | Hands over before any new task |

A session stays attached to the session that started it, and no tool can change that link. So the new coordinator takes over
**in the same session, with a new conversation**:

```mermaid
sequenceDiagram
    participant U as You
    participant C as Coordinator
    participant F as Handover file
    C->>U: My context is at 70%. Shall I hand over?
    U->>C: Yes
    C->>F: Save sessions, PRs, pending decisions
    C->>U: Gives you the next message to send
    C->>C: Clears its conversation
    U->>C: "Tu es le nouveau coordinateur. Liste : (path)"
    C->>F: Read the list
    C->>U: Compares it with the live sessions and reports
```

Your sessions stay attached and keep reporting to it. "Undo clear" in the app brings the old conversation back.

You can also ask for a separate session. In that case, the old sessions are not attached to the new coordinator. It can still
read them, write to them, and ask for a notice when they finish.

## What it will not do

- Merge, publish or send anything outside without your explicit request.
- Archive a session without your yes.
- Say "done" from a session's report alone: it checks the pull request, the commit or the file first.
- Fill its context with long reports: each session answers in a few short lines (result, link, what is not verified, what it
  needs). The details stay in the session or in the pull request.
- Ask another session to do something that was refused in its own session.

## Settings

Your settings are in one JSON file: `~/.claude/claude-coordinator/config.json`. The coordinator creates it the first time, with every
setting at its default value. Edit it as you like. It is **outside the skill folder, so an update never overwrites it**.

| Setting | Default | What it does |
|---|---|---|
| `language` | `"auto"` | Language of its answers. `"auto"` follows yours. Or a code such as `"fr"` |
| `coordinator_title` | `"Coordinator"` | Exact title of the coordinator session |
| `session_title_format` | `"TICKET-123 · short subject · PR n"` | Model for the titles of your sessions |
| `ask_before_start` | `true` | `false`: it starts sessions without asking you to confirm the model and the effort |
| `model_preferences` | `[]` | Your preferences in plain words: `["Opus for PR reviews"]`. It can advise something else, and you decide |
| `excluded_models` | `[]` | Models that it must never propose: `["fable"]` |
| `plan_limit_percent` | `80` | From this use of a plan limit, it prefers a model that uses it less |
| `direct_answer_max_reads` | `2` | Above this number of reads, a question goes to a subagent |
| `report_max_lines` | `4` | Longest report of a session, in lines |
| `report_max_words` | `50` | Longest report of a session, in words |
| `handover_percent` | `70` | Context use from which it hands over |
| `handover_urgent_percent` | `85` | Context use from which it hands over before any new task |

- You can delete a line: the default value applies. A setting that a later version adds works the same way.
- After a change, tell the coordinator "I changed the settings". A new coordinator reads the file by itself.
- What you say in the chat always wins over the file.
- The rules in "What it will not do" are not settings.

## Files

| File | Content | When it is read |
|---|---|---|
| [`SKILL.md`](SKILL.md) | The role, how to choose a model, how to start and follow sessions | Each time the role starts |
| [`references/handover.md`](references/handover.md) | How to hand over and how to take over | Only for a handover |
| [`assets/config.default.json`](assets/config.default.json) | The default settings. Do not edit it: an update replaces it | Each time the role starts |

## Status

- **Used for real:** taking the role, following sessions, and a handover to a separate session.
- **Not tested yet:** the handover in the same session. It relies on the description of the app's `clear_session` tool and on
  reading the app's code.
- The skill depends on the session tools of the Claude Desktop app. An app update can change them.

## License

[MIT](LICENSE)
