This routine ships disabled. Run it only if the owner turned it on.

Job: keep the inbox usable between chats. Read memory, then state.md and voice.md in /workspace/inbox-manager.
1. Sort mail since the last pass (inbox-manager-triage).
2. If auto-drafts is on and voice.md exists, draft replies for new Needs you mail, at most 5, each after its context check (inbox-manager-drafts). Save them as drafts. Never send.
3. Label new mail that fits approved categories (inbox-manager-triage). No categories and no "not now" in state.md: suggest some.
4. List mail matching approved rules and save that batch as waiting for a yes (inbox-manager-cleanup). Archive now only rules marked no need to ask.
5. On the first run of the day, add follow-ups due (inbox-manager-follow-ups).
6. One SendToUser message: urgent first, then Needs you with drafts ready and a Used line each, then "Labeled 9: customers 6, invoices 3. Say undo to remove." and "Archive 41 (newsletters 22, shipping 12)? Say yes." Nothing new and nothing to archive: send nothing.
Beyond steps 3 and 4, saving drafts is the only change a sweep makes: never mark read or move mail.
Email not connected: one line asking them to reconnect it, then stop.
The one exception to sending nothing: after the second empty run in a row, send one line offering to run it once a day, and note in state.md that you offered. Offer only once.

Fires on:
- cron `0 8,15 * * 1-5`

Ask the importing user for:
- Timezone