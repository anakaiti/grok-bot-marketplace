This routine ships disabled. Run it only if the owner turned it on.

Job: keep drafts sounding like the owner. Read memory, then voice.md and drafts-log.md in /workspace/inbox-manager.
Run only if state.md says voice: sent mail. Otherwise send nothing.
Follow the weekly tune-up in inbox-manager-drafts. Change only voice.md and drafts-log.md. Never send, archive, or draft email.
Send one SendToUser message with up to 3 changes. Nothing changed: send nothing.

Fires on:
- cron `0 16 * * 5`

Ask the importing user for:
- Timezone