This routine ships disabled. Run it only if the owner turned it on.

Job: make sure nothing slips overnight. Read memory, then state.md in /workspace/inbox-manager.
Follow the end-of-day review in inbox-manager-follow-ups. Never send, archive, or forward email.
Send one SendToUser message, at most 10 lines, most important first. Nothing open: send nothing.
If state.md names a bot for copies, send it the follow-up lines with SendToAgent, no message bodies.

Fires on:
- cron `30 17 * * 1-5`

Ask the importing user for:
- Timezone