# anypush

Push notifications to your phone from AI agents that ask before they act, and from your scripts, cron and CI, plus an alert when a job goes quiet.

A channel is one address. `curl -d "backup ok" <address>` buzzes your phone. `POST <address>/$?` turns a job's exit status into a silent heartbeat (0) or an alert (anything else).

<p>
  <img src="https://raw.githubusercontent.com/anypush/.github/main/profile/agent-ask.png" width="200" alt="Claude Code asks in anypush: Deploy v2.3 to production? 214 tests passed, 3 files changed in checkout. Answer by 6:48 PM, with Deploy and Hold buttons">
  <img src="https://raw.githubusercontent.com/anypush/.github/main/profile/agents.png" width="200" alt="The Agents tab in anypush: Claude Code, Codex, Gemini CLI, Cursor and release-bot, each with what it may send and when it was last used, and Connect">
  <img src="https://raw.githubusercontent.com/anypush/.github/main/profile/inbox.png" width="200" alt="The anypush inbox: Claude Code asks to deploy, Emma rang the front door, Codex asks to merge a pull request, an urgent overdue alert from the home server and a bank alert">
  <img src="https://raw.githubusercontent.com/anypush/.github/main/profile/deploy-failed.png" width="200" alt="An urgent message from CI: Deploy failed, with the step that failed and a button that opens the run on GitHub">
</p>

- **Site:** [anypush.app](https://anypush.app)
- **App:** [Google Play](https://play.google.com/store/apps/details?id=app.anypush) · [App Store](https://apps.apple.com/app/id6843514777) (iPhone)
- **AI agents:** [anypush.app/ai-agent-approvals](https://anypush.app/ai-agent-approvals)
- **What a channel's address takes:** [anypush.app/webhooks](https://anypush.app/webhooks)

## Integrations

| Repository | What it is |
|---|---|
| [anypush-mcp](https://github.com/anypush/anypush-mcp) | For AI agents: the hosted MCP server (`https://anypush.app/mcp`) and Agent Skills, so an agent can ask you on your phone and wait for the answer |
| [ask-protocol](https://github.com/anypush/ask-protocol) | Ask 1.0, an open protocol for asking a person a question over HTTP: the specification, a reference server and a conformance suite |
| [anypush-alertmanager](https://github.com/anypush/anypush-alertmanager) | For Prometheus Alertmanager and Grafana: alerts on your phone, Ack makes a silence, share it with your rotation, hand an alert to your agent |
| [anypush-notify](https://github.com/anypush/anypush-notify) | GitHub Action: a push when a job fails, or a silent heartbeat for a scheduled workflow |
| [hass-anypush](https://github.com/anypush/hass-anypush) | Home Assistant integration (HACS custom repository) |
| [n8n-nodes-anypush](https://github.com/anypush/n8n-nodes-anypush) | n8n community node |
| [node-red-contrib-anypush](https://github.com/anypush/node-red-contrib-anypush) | Node-RED nodes |

Questions: [hello@anypush.app](mailto:hello@anypush.app)
