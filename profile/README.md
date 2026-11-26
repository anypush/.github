# anypush

Push notifications to your Android phone from scripts, cron, CI and Home Assistant, plus an alert when a job goes quiet.

A channel is one address. `curl -d "backup ok" <address>` buzzes your phone. `POST <address>/$?` turns a job's exit status into a silent heartbeat (0) or an alert (anything else).

- **Site:** [anypush.app](https://anypush.app)
- **Android app:** [Google Play](https://play.google.com/store/apps/details?id=app.anypush)
- **What a channel's address takes:** [anypush.app/webhooks](https://anypush.app/webhooks)

## Integrations

| Repository | What it is |
|---|---|
| [anypush-notify](https://github.com/anypush/anypush-notify) | GitHub Action: a push when a job fails, or a silent heartbeat for a scheduled workflow |
| [hass-anypush](https://github.com/anypush/hass-anypush) | Home Assistant integration (HACS custom repository) |
| [n8n-nodes-anypush](https://github.com/anypush/n8n-nodes-anypush) | n8n community node |
| [node-red-contrib-anypush](https://github.com/anypush/node-red-contrib-anypush) | Node-RED nodes |

Questions: [hello@anypush.app](mailto:hello@anypush.app)
