# FAQ & Support

Common questions, troubleshooting tips and development notes.

## Installation & configuration

Q: The app won't start — what should I check?

Basic checks:

```bash
# 1. Verify Node.js is installed
node --version  # recommends v18+

# 2. Install dependencies
npm install
cd client && npm install && cd ..

# 3. Ensure environment variables (.env) include at least Spotify credentials
cat .env

# 4. Start dev (from repo root)
npm run dev
```

Common errors:

- `Module not found` → run `npm install`
- `Port already in use` → change PORT in .env or stop the conflicting process
- `Cannot read property of undefined` → check your .env for missing values

Q: How do I obtain Spotify credentials?

1. Create an app on the Spotify Developer Dashboard
2. Add a Redirect URI that matches your server callback (e.g. `http://127.0.0.1:5000/auth/callback` for local dev)
3. Copy Client ID and Client Secret into your `.env`

Q: Spotify authentication fails — what's likely wrong?

Possible causes:
- Redirect URI doesn't match exactly
- Invalid client ID/secret
- App set to development and the user limit is reached

Solution: ensure `SPOTIFY_REDIRECT_URI` in your `.env` matches the dashboard exactly.

## Usage

Q: I cannot control playback from the web UI — why?

Requirements:

- Spotify Premium is required for local playback control
- An active Spotify device must be present (open Spotify on a device and make it the active device)

If controls still fail:

1. Make sure the session is authenticated
2. Check server logs for errors

Q: Other users don't see my actions

Likely a Socket.IO or sync issue. Check server logs and ensure the server is broadcasting `playback_state_updated` or `party_state_updated`. If using a reverse proxy, ensure WebSocket support is preserved.

## Development

Q: How do I run the app in development?

From the repository root run:

```bash
npm run dev
```

This copies root `.env` into client and server folders and starts both processes (client default port 3000, server default 5000 in this repo's dev setup).

## Troubleshooting common bugs added after recent updates

Q: Device selector doesn't change the device or volume isn't updated after transfer

What changed:

- The device list is now fetched on menu open (background fetch). The client uses debounce and reuses in-flight fetches to limit repeat calls.
- After a successful device transfer the client performs a fresh playback state fetch and forces a device list refresh, then requests a server sync. If the UI still shows the old device:

Steps to debug:

1. Check the browser console and network tab — confirm the `PUT /api/spotify/device` request returned 200
2. Confirm the client issued `GET /api/spotify/playback-state` after the transfer
3. If the server sent `server_rate_limited` to clients, wait for the specified cooldown and retry

Q: When joining a party I still hear local audio playing

Why: clients used to keep playing locally when switching into party sync. Now, on joining a party the client will attempt to pause its local playback (only applicable for premium users). If you still hear audio:

1. Check the client console for the pause request
2. Confirm your device did not auto-switch to another endpoint
3. Ensure the client has permission to pause playback (Premium and valid tokens)

Q: Too many `/devices` calls hitting the server

The server logs excessive `/devices` calls and may trigger a global cooldown if Spotify replies 429. To reduce load:

- The client coalesces and debounces device fetches (short window, reuse in-flight promises)
- Avoid opening device menus on many clients simultaneously
- Monitor the server `internal/spotify-counters` debug endpoint (localhost only) if you need per-route counters

## Production & deployment

Q: HTTPS or Nginx issues

Common checks:

- Confirm Certbot produced valid certificates
- Ensure Nginx proxies socket traffic correctly (preserve upgrade headers)
- Verify environment variables like `CLIENT_URL`, `SECURE_COOKIES` and redirect URIs

Q: PM2 restarts repeatedly

Check logs (`pm2 logs`) and run `node server/index.js` directly to observe immediate crash output. Missing environment variables or invalid Spotify tokens are common causes.

## Performance & rate limits

Q: How to avoid hitting Spotify rate limits?

- Client-side: avoid frequent polling; device list is fetched on demand and coalesced
- Server-side: the server coalesces `/playback-state` requests and triggers a global cooldown if Spotify responds with 429
- Use monitoring to spot spikes and add server-side guards if a particular session generates too many outgoing requests

## Support

When opening an issue, include:

- Server logs (last 50 lines)
- The browser console errors and network traces for relevant requests
- Steps to reproduce, expected vs actual result

---
[← Deploiement](Deploiement) | [Home](Home) | [Installation →](Installation)