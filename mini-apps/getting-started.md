# Getting started

A mini app is a web app that runs inside a Mythos community. Ship it two ways:

- **Bundle:** HTML, JS and CSS uploaded to Mythos and served from a locked-down sandbox on its own origin, with network access only to hosts you declare.
- **Hosted app:** any framework on your own https server, shown in a sandboxed frame.

Either way your app never sees cookies or the member's account. Everything goes through the [SDK](sdk.md), which only allows what the community owner approved and each member agreed to. Your backend talks to Mythos with the [Server API](server-api.md).

## Create an app

```bash
npx create-mythos-app my-app     # copy the starter into ./my-app
cd my-app                        # edit index.html, app.js, style.css, mythos.app.json
```

## Deploy

Create an app in the developer portal (https://mythossleuth.com/developers), then copy its **Server API key**.

```bash
MYTHOS_API_KEY=mak_… npx -p create-mythos-app mythos-app deploy .            # upload a version
MYTHOS_API_KEY=mak_… npx -p create-mythos-app mythos-app deploy . --submit   # upload and send for review
```

You can also zip the folder and use **Upload .zip** in the portal.

## Preview before review

Every uploaded version has **Preview in a community** in the portal. It opens that version full-screen in a community you own or run, visible only to you, before Mythos reviews it. Purchases are off in preview.

Never commit your API key. Use your CI's secret store.
