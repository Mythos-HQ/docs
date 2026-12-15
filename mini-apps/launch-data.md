# Signed launch data

Every person gets a stable, pseudonymous id per app (`viewer.appUserId`, like `u_3f9…`). You can't link people across apps.

To trust who is using your app on your own server, send `Mythos.initData` to it and verify it with your app's signing secret (the same secret as webhooks):

```js
import crypto from 'node:crypto';

function verifyInitData(initData, secret, maxAgeSec = 3600) {
  const [b64, sig] = initData.split('.');
  const expected = crypto.createHmac('sha256', secret).update(b64).digest('hex');
  if (!sig || sig.length !== expected.length ||
      !crypto.timingSafeEqual(Buffer.from(sig), Buffer.from(expected))) return null;
  const data = JSON.parse(Buffer.from(b64, 'base64url').toString('utf8'));
  // { app_id, install_id, community_id, channel_id, user: { id, handle?, name? }, start_param, preview, auth_date }
  return Date.now() / 1000 - data.auth_date > maxAgeSec ? null : data;
}
```

Never trust the browser alone.
