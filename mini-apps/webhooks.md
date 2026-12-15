# Webhooks and slash commands

Set a webhook URL in the portal to receive `app.installed`, `app.uninstalled` and `command` events (plus `payment.completed` and `payment.refunded`).

Reply to a command with `{ "text": "…" }` within 5 seconds, and Mythos posts it in the channel.

```js
// Verify every delivery (Node/Express example; rawBody is the unparsed request body)
import crypto from 'node:crypto';
const ts = req.headers['mythos-timestamp'];
const expected = crypto.createHmac('sha256', SECRET).update(`${ts}.${rawBody}`).digest('hex');
if (expected !== req.headers['mythos-signature'] || Date.now() / 1000 - ts > 300) return res.status(401).end();
const event = JSON.parse(rawBody);   // { type: 'command', command: 'init', args: '+3', user, community_id, channel }
res.json({ text: `${event.user.name} rolled ${Math.ceil(Math.random() * 20) + 3}` });
```
