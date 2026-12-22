---
name: handoff
description: Hand a build over to a new coordinator or a new session, on any Claude account, so that it can take over from the repository alone. Use at 70% of the context window, when the owner asks for a handover, or before the owner changes account.
---

# Hand over

1. Stop at a clean point: nothing of your own half done, and every finished step merged.
2. Rewrite the status file so that it holds only what is in force: who coordinates, what is merged, what is running (session, branch, pull request), what waits for the owner, and the questions waiting for their step.
3. Move what the status no longer needs, word for word, into `docs/history/handover-<build>-<date>.md`, and name that file in the status.
4. Commit and push. Nothing the next session needs may exist only in this conversation.
5. Tell the owner in a few lines where things stand, and give the one line for the next session: "Take over as coordinator of <build>."
