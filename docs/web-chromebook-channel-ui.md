# Chromebook channel UI

## What

Make the browser root route a deliberately small Buzz channel client for a
NIP-07-capable Chromebook. It authenticates with the browser extension, discovers
channels, self-joins the open `#general` channel when necessary, reads recent
messages, and sends kind `9` messages signed by the extension. The existing
repository browser remains available at `/repos`.

## Why

The current web root is a repository browser, not a founder chat client. Buzz
Desktop is unavailable on ChromeOS, and putting a private key into a web bundle or
browser storage would turn a convenience path into a credential incident.

## How

1. Require `window.nostr`; obtain the public key only after an explicit Connect
   action. Do not create, accept, persist, or log private key material.
2. Connect to `VITE_RELAY_URL`, or derive a same-origin WebSocket URL when the web
   app and relay share a Cloudflare Access hostname.
3. Complete the relay's NIP-42 challenge using the NIP-07 signer before queries or
   writes.
4. Discover membership with kind `39002` filtered by `#p`, then load kind `39000`
   metadata by `#d`. If `#general` is visible but the user is not a member, offer
   a Join action that publishes kind `9021` with an `h` tag. The relay accepts
   self-join only for open channels.
5. Query recent kind `9` events with `#h` set to the channel UUID. Publish new
   kind `9` events with the same `h` tag and wait for relay `OK` before showing a
   successful send.
6. Present extension-denied, relay-auth, access, closed-subscription, timeout,
   and publish-rejection failures as visible status messages.

## What could go wrong

- A signer may be absent, locked, denied, or return an event different from the
  requested template. Fail closed and keep the UI read/write-disabled.
- Cloudflare Access may allow the page but not the WebSocket upgrade. Keep relay
  URL configuration explicit and surface connection failures rather than
  silently falling back.
- Channel metadata may be absent, duplicated, archived, private, or stale. Match
  the exact canonical name `general`, prefer current membership metadata, and do
  not attempt private-channel self-join.
- A relay can close a subscription or reject a write after authentication. Treat
  `CLOSED` and negative `OK` as errors and never report a send before positive
  acknowledgement.
- Client rendering must treat message content as text. No HTML injection.

## Verification

Playwright runs the flow with a ChromeOS user agent, a mocked NIP-07 provider,
and a protocol-faithful WebSocket relay. The test asserts NIP-42 auth, explicit
kind filters, `39002`/`39000` discovery, optional `9021` join, kind `9` history,
kind `9` publish, and visible signer/access errors. A separate opt-in contract
probe may target a real relay without publishing private key material or running
against production by default.
