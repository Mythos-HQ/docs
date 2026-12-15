# Server API

Create a key in the portal (**Server API key**, shown once). Send it as `Authorization: Bearer mak_…` to `https://mythossleuth.com/api/apps/v1/…`.

- Limit: 600 requests a minute.
- Messages are posted by your app's account, shown as "Your App (app)".

| Method & path | Body / query | Notes |
|---|---|---|
| `GET /app` | | Your app |
| `GET /installs` | | Communities using it (id, communityId, channelId, scopes) |
| `POST /messages` | `{ installId, text, channelId? }` | Needs `chat:write` |
| `GET /storage` | `?installId=&key=[&user=]` | |
| `PUT /storage` | `{ installId, key, value, user? }` | |
| `DELETE /storage` | `?installId=&key=` | |
| `POST /notify` | `{ installId, users: [appUserId], title, body?, startParam? }` | Needs `notifications` and each person's opt-in (`Mythos.notifications.requestPermission()`) |
| `GET /entitlements` | `?user=<appUserId>` | |
| `POST /entitlements/consume` | `{ user, sku }` | |
| `POST /versions` | multipart `file=<.zip>`, or JSON `{ manifest }` for hosted apps | |
| `POST /versions/submit` | `{ versionId }` | |

```bash
curl -X POST https://mythossleuth.com/api/apps/v1/messages \
  -H "Authorization: Bearer $MYTHOS_API_KEY" -H "Content-Type: application/json" \
  -d '{"installId":"…","text":"The tournament starts in 5 minutes!"}'
```
