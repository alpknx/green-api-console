# GREEN-API Console

Single-page HTML client for [GREEN-API](https://green-api.com/) — a WhatsApp HTTP gateway. Built as a test assignment for the *Lead Golang / Node.js Developer* position.

**Live demo:** https://alpknx.github.io/green-api-console/

## Features

Calls four GREEN-API methods directly from the browser:

- `getSettings` — fetch instance settings
- `getStateInstance` — check WhatsApp connection state
- `sendMessage` — send a text message
- `sendFileByUrl` — send a file by URL

All responses are rendered as formatted JSON in a read-only panel.

## Usage

1. Sign in to your [GREEN-API](https://console.green-api.com/) account and create a free developer instance.
2. Scan the QR code to link your WhatsApp number.
3. Open the [live page](https://alpknx.github.io/green-api-console/) and paste:
   - `idInstance`
   - `ApiTokenInstance`
   - `apiUrl` (optional — defaults to `https://api.green-api.com`; newer instances have their own host, e.g. `https://7103.api.greenapi.com`)
4. Click any method button. The phone number for `sendMessage` / `sendFileByUrl` must be in international format without `+`, e.g. `77771234567`.

Credentials are cached in `localStorage` so you don't retype them on reload.

## Running locally

No build step. Just open the file:

```sh
open index.html
```

Or serve it:

```sh
python3 -m http.server 8000
```

## Stack

Plain HTML + CSS + vanilla JS. No dependencies, no framework, no build.

## Notes

Requests go directly from the browser to the GREEN-API host. CORS is handled on their side.
