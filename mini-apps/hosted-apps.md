# Hosted apps and network access

- **Bundles** can reach only the hosts listed in `network` (https and wss). Everything else is blocked by the sandbox's Content-Security-Policy. Mythos staff review the list.
- **Hosted apps** run from your `url`, so you can use any framework and your own backend.
  - Load the SDK from the sandbox: `<script src="https://mythos-apps.brownsabe.workers.dev/sdk/v1.js"></script>`.
  - Allow framing with `Content-Security-Policy: frame-ancestors https://mythossleuth.com`.
  - Mythos only talks to your page while it stays on that origin.
  - Each new version, including URL changes, is reviewed.
- Always verify [`initData`](launch-data.md) on your server.
