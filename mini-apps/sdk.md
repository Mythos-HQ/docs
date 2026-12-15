# The SDK

Load it with `<script src="/sdk/v1.js"></script>` (served by the sandbox). Source: [mythos-sdk](https://github.com/Mythos-HQ/mythos-sdk).

## Context, storage, live updates

```js
const ctx = await Mythos.ready();
// ctx = { app, install, community, channel, surface, viewer /* needs "profile" */, profileUserId /* profile widgets */ }

await Mythos.storage.set('scores', { ann: 3 });                   // shared by everyone using the app here
const mine = await Mythos.storage.get('notes', { scope: 'user' }); // private to the current member
const rows = await Mythos.storage.list({ prefix: 'round:' });      // up to 500 keys × 16 KB each

Mythos.realtime.on((data) => render(data));                        // live updates from others
await Mythos.realtime.send({ turn: 2 });                           // ≤ 8 KB per message

const roll = await Mythos.dice.roll('1d20+5', 'Initiative');       // fair, server-side → { total, parts, expr }
await Mythos.chat.post('Round 2 begins!');                         // "chat:write": posted as the member, labelled with your app

Mythos.ui.resize(document.body.scrollHeight);
Mythos.ui.toast('Saved');
await Mythos.ui.requestScope('profile');                           // ask the member for a sensitive scope
```

## UI, deep links and sharing

```js
Mythos.mainButton.setText('Start game').show().onClick(start);   // big button under your app
Mythos.backButton.show(); Mythos.backButton.onClick(goBack);     // back arrow for in-app navigation
Mythos.ui.expand();                                               // full screen (members can also tap ⤢)
Mythos.haptic('success');                                         // light | medium | heavy | success | warning | error
const ok = await Mythos.ui.confirm('Leave the table?');           // host-styled dialogs: alert / confirm
await Mythos.openLink('https://example.com/rules');               // opens a new tab after the member confirms
await Mythos.clipboard.write(roomCode);
Mythos.theme      // { scheme, bg, surface, text, muted, accent, … }: match the community look
Mythos.startParam // e.g. "room-42" when opened from a share card or link

// Post an "Open app" card to the community chat; tapping it opens your app with that start parameter.
await Mythos.share({ text: 'Join my game', startParam: 'room-42' });
```

Link to your app: `https://mythossleuth.com/?community=<id>&app=<installId>&start=<param>`. The start parameter may use letters, numbers, `.`, `_` and `-`, up to 64 characters.
