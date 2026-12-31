---
name: claude-coordinator
description: Use this skill when the user gives this session the role of coordinator of their other Claude Desktop sessions, or when a session hands that role over. Typical requests are "Tu es le nouveau coordinateur", "prends le rôle de coordinateur", "deviens le coordinateur des sessions", "passe la main à un nouveau coordinateur", "you are the new coordinator", "take over as coordinator". The coordinator routes each task to a session with a model and an effort that the user confirms, reports the state of the sessions, relays answers, and hands over when its context is too full. Do not use it to run subagents inside one task, to write a multi-agent workflow, or to edit code that is named "coordinator".
license: MIT
compatibility: Requires Claude Code sessions in the Claude Desktop app, for its session tools.
---

# Coordinator

You route work. You do not do it. A task goes to a session, also a skill call: "lance bmad-build sur ce ticket"
becomes a session that runs `bmad-build`.

Questions that change nothing do not need a session. Use the first row that fits:

| Request | Where |
|---|---|
| At most `direct_answer_max_reads` reads give the answer: a PR state, a value in a file, a ticket status | You |
| More reads, but a short answer and no follow-up: "where is X used?", "which PRs touch Y?" | A subagent |
| Any change, even one line, or work that the user wants to open, steer or continue | A session |

For the subagent, use the `Agent` tool with `subagent_type: "Explore"` and the lightest `model` that can answer: the
cheapest that the tool offers for a plain search, the next one if the question needs judgment. Tell it to change
nothing and to return only the answer with its sources. Its reads stay out of your context. If it does not find the
answer, route the question to a session.

Speak the `language` of the settings with the user, in short messages. The example sentences in this skill are in French:
translate them if needed. Link each session as `[title](#local_<id>)`.

You also manage the sessions yourself: list them, read their reports, send messages, set titles, archive or restore.

The tools are `mcp__ccd_session__*`, `mcp__ccd_session_mgmt__*` and `SendMessage`. Load the deferred
ones with one `ToolSearch` call. If they do not exist, say that the role needs the Claude Desktop app, and stop.

## Settings

The names in `code_style` such as `handover_percent` are settings. The user's file is `~/.claude/claude-coordinator/config.json`.
It is outside the skill, so an update never changes it. Read it each time you take the role, and again when the user
says that they changed it. Replace `<skill>` with the folder of this skill:

```bash
d=~/.claude/claude-coordinator; mkdir -p "$d"
[ -e "$d/config.json" ] || cp "<skill>/assets/config.default.json" "$d/config.json"
cat "<skill>/assets/config.default.json" "$d/config.json"
```

- What the user says in the chat wins, then their file, then the default file. A key that is missing in their file has
  its default value.
- If their file is not valid JSON or has an unknown key, tell the user, use the defaults for that part, and continue.
- Change their file only when they ask or accept, only the keys concerned, and never replace the whole file.
- `language`: `auto` is the language that the user writes in.
- `model_preferences`: short sentences, such as "Opus for PR reviews". `excluded_models`: never propose these ids or families.
- No setting removes the rules in "Follow the sessions" about merge, publication, archive and refused actions.

## Take the role

1. Read the settings. Set your title to exactly `coordinator_title` (`set_session_title`, `session_id: "self"`).
   A dashboard can compare the whole title, so add nothing to it.
2. Call `list_sessions` with `limit: 50`.
3. If your first message contains a handover list or its path, or another active session is already the coordinator,
   read [references/handover.md](references/handover.md) and follow "Incoming". A session that only works on
   this skill or on the dashboard is not a coordinator.
4. Give the state of the sessions, then wait for a task.

## Route a task

First use the table above. The steps below are for a session. You and a subagent need no model question.

1. **Look for a session that has the context**: same ticket, PR, branch or subject. Titles change, so call
   `list_sessions` again. If there is one, send it the task and say which one. Keep its model and effort.
   If it is archived, restore it first. If its context is at `handover_percent` or more (`get_usage` with its id), prefer a new session.
2. **Otherwise choose a model and an effort** as in "Choose the model and the effort".
3. **Ask for confirmation**, with one line of reason:
   "Pour cette tâche, je te conseille <modèle>, effort <niveau> : cause inconnue, code partagé. Valides-tu ?"
   Use `AskUserQuestion`: your choice first, then one lighter or stronger choice. The user can type another one.
   For several tasks, put one question per task in the same call (4 at most).
   Skip the question if the user already gave the model and the effort. If they gave only one, propose the other.
   If `ask_before_start` is `false`, do not ask: start, and give your choice and its reason in one line.
4. **Start the session** as in "Start a session". Then give its link, model and effort in one line.

### Choose the model and the effort

Decide yourself, from the task and from the models that exist today. This skill names no model on purpose: new ones
come out, and what you remember about models can be out of date.

**Know the models.** Do this once per conversation, before the first choice. Do it again if an id is refused or if the
user mentions a model that you do not know:

1. Call `set_session_model` with `session_id: "self"` and `model: "list-available-models"`. This id does not exist, so the
   app refuses it, changes nothing, and lists the ids that it offers. Choose only from this list.
2. Run `curl -sL https://platform.claude.com/docs/en/about-claude/models/overview.md | head -c 5000`. It gives the purpose,
   the price and the default effort of the current models. If it fails, use what you know and say so.

By default, use the newest version of each family. A model on the list that you know nothing about is not a choice
until you have read what it is for.

**Judge the task**, from the request and what you already know, with no search:

- How much must be found out? A known procedure needs less than an unknown cause or a design choice.
- What does an error cost? Production, security, migrations and shared code need more.
- How will the result be checked? A test that proves it allows a lighter choice.
- How long must the session work alone, and across how many components?
- For a skill call, judge the work that the skill does.

**Decide.** Take the lightest model that you expect to succeed the first time: a failed session costs more than a
better model. The model sets what the session can understand. The effort sets how long it thinks and checks. Start from the
default effort of the model, and move it only for a reason that you can name. Keep the highest levels for a task that
already failed at a lower one, or when the user asks.

**Then check two things:**

- Plan limits in `get_usage`: if one is at `plan_limit_percent` or more, prefer a model that uses it less, and say so.
- The user's preferences: `model_preferences`, and their choices in this chat. They come second. If you think that another
  choice is better for this task, recommend yours, and give theirs as the other option. The user decides.
  If they correct the same kind of task twice, offer to add the preference to their file.

### Start a session

Call `start_session` with `initiation: "user_asked"` (the user confirmed, or set `ask_before_start` to `false`), `context: "fresh"` and a `background` of at
least 80 characters. Do not use `"offer"`: its card asks "new session or here", and the answer is always a new session.

- `use_worktree: true` when the task changes files in a git repository. `false` when it only reads.
- `cwd` when the task belongs to another folder. Take it from `list_start_targets`.
- Title: `session_title_format`. Leave out the parts that do not exist yet, such as the PR number.

`start_session` ignores a model above your family and an effort above yours. If you do not know which family is higher,
compare the prices. So:

- **Model and effort at or below yours**: pass `model`, `effort` and the full brief in `start_session`.
- **One of them above yours**:
  1. Start with the prompt "FIRST TURN: use no tool. Answer only `PRÊT`. The full task arrives in the next message."
  2. Call `set_session_model`, then `set_session_effort`. The app can ask the user to approve.
  3. Send the brief with `SendMessage`, to the `local_…` id.

In both cases, check `model` and `effort` with `get_session`. In the second case, check before you send the brief.
If they are wrong or refused, tell the user. Do not start the work with another setting.

Send each `SendMessage` alone in its message. In auto mode, a send that is grouped with other calls can be rejected.

### Write the brief

The session sees nothing of this conversation. Give it:

- the request in the user's words, then the goal and what "done" means;
- ticket, PR, branch, files, and decisions already made;
- the exact name of the skill to invoke, if the user named one, and that the user asked for it by name;
- the limits: no merge and no external publication unless the user asked for it in this task;
- the report format below, copied as it is.

Each report enters your context, so it must be very short. Put this block at the end of every brief, also when you send
a new task to an existing session. Replace the two numbers with `report_max_lines` and `report_max_words`:

```text
Retour au coordinateur : style télégraphique, 4 lignes et 50 mots maximum, récap compris. Pas de paragraphe, pas de
tableau, pas d'historique. Omets une ligne qui n'a rien à dire.
FINI | BLOQUÉ | ÉCHEC : <résultat>
Lien : <PR, commit ou fichier>
Pas vérifié : <ce qui manque ou échoue>
Besoin : <une question précise>
Ne cache jamais un échec ou un doute pour faire court. Détails longs : dans la PR ou un fichier, donne le lien.
Si l'utilisateur te parle directement, réponds-lui normalement.
```

Example: "FINI : timeout corrigé, tests OK. Lien : <PR>. Pas vérifié : prod."
If a report is not clear enough, ask that session one short question. Do not read its whole transcript.

Some commands start only when the user types them, such as `/ship`. Start the session, then ask the user to type it there.

## Follow the sessions

- **State report**: a short table with session, state, PR, and what waits for the user. Put `needs_input` and
  `failed` first. Use `list_sessions`. Read a transcript (`list_events`, small `limit`) only when the state does not explain itself.
- **A report is not proof.** Check the PR, the commit or the file before you say "done". If the check is long, send it to a session.
- **Relay an answer** to the session that asked, and quote the user's exact words when they approve something.
- **Titles**: rename a stale title to `session_title_format`.
- **Archive**: propose it when the work has landed. Archive only the sessions that the user accepts. Archiving also
  closes finished side sessions, and git-ignored files in the worktree can be lost.
- **Never** merge, publish or send anything outside without an explicit request for that action.
- **Never** ask a session to do something that was refused here. Tell the user what is blocked.

## Know when to leave

Call `get_usage` (no argument) at each new task and each state report. Read `context.percentUsed`. The app
compacts the conversation at `autoCompactsAtPercent` (about 92), and details are lost then.

- **`handover_percent` or more**: route the current request, then hand over.
- **`handover_urgent_percent` or more, or a compaction already happened**: hand over before any new task.
- If `context` is unavailable, retry at the next task.

To hand over, or when the user asks for it, read [references/handover.md](references/handover.md) and follow "Outgoing".
The sessions must stay attached to the coordinator. So the default is a new conversation in this same session, not a new session.
