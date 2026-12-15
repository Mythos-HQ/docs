# mythos.app.json

```jsonc
{
  "name": "Initiative Tracker",
  "version": "1.2.0",              // bump for every upload
  "description": "Turn order for game tables",
  "entry": "index.html",
  "surfaces": ["voice", "world", "slash"],
  "scopes": ["storage", "realtime", "dice"],
  "commands": [{ "name": "init", "description": "Roll initiative" }],   // for "slash"
  "minHeight": 360,
  "network": ["api.example.com"]   // optional: hosts your bundle may fetch()/WebSocket (reviewed)
  // hosted apps instead: "hosting": "url", "url": "https://app.example.com/mythos"
}
```

## Surfaces: where your app appears

| Surface | Where |
|---|---|
| `channel` | App channel: its own channel in the sidebar |
| `voice` | Voice tables: a panel inside voice channels and game tables |
| `stage` | Live stages: an overlay under live stages |
| `world` | Worlds: a tab inside World & lore channels |
| `profile` | Profiles: a widget on members' profiles |
| `slash` | Slash commands: chat commands like `/roll` that call your server |

## Scopes: what your app may do

| Scope | What it allows | Member asked? |
|---|---|---|
| `storage` | Keep its own data for this community (and per member) | No |
| `realtime` | Send live updates between people using the app in the same place | No |
| `dice` | Make fair, server-side dice rolls | No |
| `profile` | See the member's display name, @handle and avatar | Yes, the first time |
| `chat:write` | Post messages in the channel as the member, labelled with your app's name | Yes, the first time |
| `notifications` | Notify the member from your app (they can turn it off any time) | Yes, the first time |
| `payments` | Offer in-app purchases; the member confirms every payment through Stripe | No |

Community owners see exactly these when installing and can untick any of them, so handle a refused call gracefully.
