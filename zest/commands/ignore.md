---
description: Stop Zest tracking this folder in every agent, and delete its sessions from Zest
allowed-tools: Bash
---

Zest stops tracking this folder in every agent on this computer, and deletes the sessions it already has from it within about an hour, for good. Run `/zest:unignore` before then to keep them.

Execute the Zest ignore script:

```bash
${CLAUDE_PLUGIN_ROOT}/bin/zest command ignore
```

Show the complete output directly to the user without modification.
