# Typhoon Agentic Wallet (`typhoon-agentic-wallet`)

An agent skill: private payments on Starknet for AI agents, under spending rules the human owner
sets in the Typhoon app. The human only tells their agent: **"install the skill typhoon-agentic-wallet"**.
The agent then installs it, sets itself up, and asks the human for one thing: its setup file
from the Typhoon app.

## For agents: how to install this skill

Use whichever your runtime supports, then follow the skill's **First-time setup** section:

- Any agent with Node.js (Claude Code, Codex, Cursor, OpenCode, Gemini CLI and others):
  `npx skills add typhoonmixer/typhoon-agentic-wallet --skill typhoon-agentic-wallet -g -y`
- OpenClaw: `openclaw skills install git:typhoonmixer/typhoon-agentic-wallet` (or from ClawHub: `openclaw skills install typhoon-agentic-wallet`)
- Claude Code plugin: `/plugin marketplace add typhoonmixer/typhoon-agentic-wallet`, then `/plugin install typhoon-agentic-wallet@typhoon`
- Manually: copy `skills/typhoon-agentic-wallet/` into your skills folder (for Claude Code,
  `~/.claude/skills/typhoon-agentic-wallet/`).

Then, from the skill's folder: `node scripts/typhoon-agent.mjs install`.
