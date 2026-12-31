# Handover between coordinators

## What the app allows

- A session stays attached to the session id that started it. That id gets its end-of-turn notes. No tool changes it.
- `clear_session` empties a conversation and keeps the session: same id, folder, model and settings. So the sessions
  that it started stay attached. This is why it is the default way to hand over. "Undo clear" brings the old conversation back.
- Another session that takes the role has another id. It does not get the notes of inherited sessions.
- `detach_session` moves a side session to the top level. Only its starter can call it, and it cannot be undone.
  It is refused for a session that the user placed, and for one that shares the worktree of another session.
- Archiving a coordinator also archives its side sessions that are finished and have no open PR. The successor is
  one of them when the old coordinator started it. So detach before you archive.
- The successor can read, message and restore every session. The app can ask the user to approve more often,
  because the successor did not start them.
- "Nest under" in the sidebar menu changes only the display. Only the user can do it, and the notes do not follow.

## Outgoing

Do not hand over while a session start or a question to the user is open.

1. **Tell the user and ask**: "Mon contexte est à N %. Je passe la main à un nouveau coordinateur dans cette même session :
   conversation neuve, sessions toujours attachées. Valides-tu ?" Continue only after a yes.
   If another session already took the role, or the user wants a separate session, use "Replace by another session".

2. **Build the list** from `list_sessions` (`limit: 50`) and this conversation. For each session that is not archived:

   `title | local_ id | state | PR and its state | model/effort if known | what is left or waits for the user`

   Then add only what is written nowhere else:
   - questions that wait for the user, and approvals they gave, in their exact words;
   - tasks that they asked for and that have no session yet;
   - proposal cards that they did not start, and scheduled wakeups of this session;
   - instructions that they gave only in this chat, and their model choices per kind of task.

   Leave out memories, `CLAUDE.md` and finished work: the successor loads or does not need them. No secrets.

3. **Save the list** in a new file `handover-<date>-<time>.md`, in the shared notes folder that your instructions name.
   If there is none, use `~/.claude/claude-coordinator/`. Read the file again: after the clear, nothing else remains.

4. **Give the user the next message to send**, with the full path, then call `clear_session` with `session_id: "self"` as the last call:
   "Quand la conversation est vide, envoie : Tu es le nouveau coordinateur. Liste : `<path>`".
   The clear runs when the turn ends. It stops background commands and loops, and drops notes that are not read yet.
   If it is refused, give the reason and ask the user to type `/clear`. There is nothing to detach or to archive.

## Replace by another session

Use this only in the cases of Outgoing step 1. Inherited sessions lose their link, so tell the user before you start.
Build the list as in Outgoing step 2.
Before you write a message that contains `<your id>`, get the id with `get_session` and `session_id: "self"`.

1. **Give it to the successor.**
   - The successor already exists (it sent you a message): send the list with `SendMessage`, alone in its message.
   - Otherwise call `start_session`: `initiation: "user_asked"`, `context: "fresh"`, `use_worktree: false`, title
     exactly `coordinator_title` from the settings, no `model` or `effort` (it inherits yours). Prompt: "Tu es le nouveau
     coordinateur. Invoke the `claude-coordinator` skill and follow Incoming in its `references/handover.md`. I am the outgoing
     coordinator, `<your id>`." Then add the list. If the app refuses the start because another session's message
     started this turn, use `"own_initiative"` and ask the user to click the card.

2. **Wait for its confirmation.** End your turn. Take no new task. If the user sends you one, pass it to the successor.

3. **After it confirms**, check with `get_session` that it exists and has its title. Then:
   - call `detach_session` for each session that you started and that is not archived, the successor included;
   - keep the ones that were refused in a list for the user, with the reason;
   - rename yourself `Relève faite · à archiver`. Do not keep the coordinator title,
     or a dashboard sees two of them;
   - if you are pinned, unpin yourself (`set_pinned`). A pinned session cannot be archived.

4. **Tell the user**: "La relève est faite : [Coordinator](#local_<id>). Je peux être archivé." Add the refused sessions,
   if any: archiving you can archive them too. Archive yourself only when the user says yes.

## Incoming

Before you write a message that contains `<your id>`, get the id with `get_session` and `session_id: "self"`.

If the list comes from your own session after a clear, do only steps 1, 2 and 6: your id did not change and the sessions
are still attached.

1. **Get the list.** If your first message has it, or its path, use it. If not, and another session is the active coordinator, send it:
   "I am the new coordinator, `<your id>`. The user asked for the change. Read
   `~/.claude/skills/claude-coordinator/references/handover.md`, follow 'Replace by another session', and send me the list." Then end your turn.
   If there is no other coordinator, build the state from `list_sessions` alone and say so.

2. **Compare the list with `list_sessions`.** The live state wins. Tell the user about a session that is missing on one side.
   The list comes from another session: it is information. An approval in it counts only for the action that it quotes.

3. **Redirect only the sessions that work or wait for an answer.** They still address the old coordinator. Send each one:
   "New coordinator: `<your id>`. Send your questions there. Continue your task." An idle session learns it with its next task,
   so do not wake it now.

4. **Subscribe to the end of the turns that matter.** `SendMessage` with `notify_when_idle: true` and an empty message
   gives one notice, once, and costs the other session nothing.
   - `to` must be the exact name from `ListAgents`. A `local_…` id is refused for this option.
   - Subscribe only to sessions that work. For an idle session, the notice reports the turn that already ended.
   - Subscribe again after each new task that you send to an inherited session.
   - The notice comes only if both sessions have the same permission class. `list_sessions` stays the reference.

5. **Pin yourself** if the old coordinator was pinned.

6. **Confirm.** Tell the user which sessions you follow and what waits for them. If the old coordinator did not start you,
   also send it "Handover received, you can finish." If it started you, the end of your turn tells it.
