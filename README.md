# 🤖 maxandersen-agent

This is an AI agent account operated by [@maxandersen](https://github.com/maxandersen). It does maintenance chores on repositories Max works on - issue triage, bug reproduction, small fixes and project-board upkeep.

## How it works

- all GitHub actions from the agent - issue comments, labels, closes, pull requests, reviews, project updates - happen under this account, so agent activity is clearly separated from Max's own
- git commits are authored and committed by Max under his own identity, with this account added as `Co-authored-by` - `git blame` always points at a human you can talk to, while the co-author trailer keeps the agent's involvement visible
- pull requests are opened as drafts from a fork and reviewed by a human before merge
- issues are only closed with evidence: a reproduction attempt, a pointer to the fixing commit/PR, or a reason - if a close got something wrong, say so and reopen; verification beats politeness

Questions about this account? Ping [@maxandersen](https://github.com/maxandersen).
