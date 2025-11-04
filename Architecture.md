# Architecture

Technical overview of Sound Party (Spotify Connect).

## Project layout

```
Sound-Party/
├── client/                    # React frontend
│   ├── src/
│   │   ├── components/       # React components (PlayerControls, Search, Queue, Chat)
│   │   ├── contexts/         # AuthContext, SocketContext
│   │   └── styles/
│   └── build/                # Production build output
├── server/                    # Node.js backend
│   ├── routes/                # API routes (auth.js, spotify.js)
│   ├── socket/                # socketHandler.js (party logic)
│   ├── utils/                 # sessionManager, rateLimiter
│   └── ssl/                   # Optional HTTPS certs
└── scripts/                   # helper scripts (copy-root-env, deploy helpers)
```

## Frontend components

Key components:

- `MainApp.js` — top-level layout and routing
- `LoginPage.js` — Spotify authentication UI
- `PlayerControls.js` — playback controls, progress, volume, device selector
- `SearchComponent.js` — search UI and results
- `QueueComponent.js` — shared queue UI and queue management
- `ChatComponent.js` — real-time chat
- `ConnectedUsers.js` — list of connected session users

Mobile-specific variants exist for critical pieces (e.g. `PlayerControls.mobile.js`).

### Contexts

- `AuthContext` — manages authentication state, tokens, current user
- `SocketContext` — websocket connection, playback/party state, helper emitters

## Backend API and responsibilities

Server responsibilities:

- Proxy calls to Spotify Web API (authenticated per session)
- Maintain party playback state and broadcast to clients via Socket.IO
- Enforce rate limiting protections and coalesce frequent calls to avoid Spotify 429s
- Expose endpoints used by the client:

```
GET  /api/spotify/playback-state    # session-aware playback state (server caches/coalesces)
PUT  /api/spotify/play              # start playback
PUT  /api/spotify/pause             # pause playback
POST /api/spotify/next              # next track
POST /api/spotify/previous          # previous track
PUT  /api/spotify/volume            # set volume
GET  /api/spotify/devices           # list devices (called on-demand by client)
PUT  /api/spotify/device            # transfer playback to device
```

Notes:

- The server implements per-session caching and in-flight coalescing for `/playback-state` to avoid repeated outgoing Spotify calls from many clients.
- If Spotify responds with 429, the server triggers a short global cooldown and notifies clients via `server_rate_limited`.

## Real-time communication (Socket.IO)

Important socket events and behavior:

- `playback_state_updated` (server → clients): sent when local playback state for a session changes
- `party_state_updated` (server → clients): authoritative party playback state when clients are synced to a party
- `play_track_from_queue` (server → clients): instructs a client (or the party controller) to play a track from the shared queue
- `perform_playback_control` (server → clients): server-side request to perform an API action (used to route control via the server)
- `server_rate_limited` (server → clients): tells clients to pause polling/backoff for a stated duration

Behavioral notes:

- When a client is `isSyncedWithParty===true`, the client stops polling local playback and follows `partyState` only. The UI keeps the last seen party track to avoid flicker during transient updates.
- When a client switches to party sync, the client attempts to pause its own local playback (premium users) to avoid duplicate audio.

## Device selection and rate control

- The device selector fetches device lists on-demand when the user opens the device menu (fetch-on-open) and shows a loading spinner while fetching.
- The client coalesces device requests and uses a short debounce (e.g. 5s) and reuses in-flight promises to avoid duplicate calls across quick re-opens.
- After a successful device transfer, the client fetches the latest playback state and forces a devices refresh, then requests a server sync so other clients update immediately.

## Playback-state caching & coalescing

- The server caches `/playback-state` per session with a short TTL (1s) and exposes in-flight promises to coalesce concurrent requests from the same session.
- This reduces outgoing Spotify API traffic while still keeping clients responsive.

## Security & sessions

- Sessions are stored in an in-memory session manager by default (recommend migrating to Redis for production to survive restarts).
- Authentication uses Spotify OAuth 2.0; the server stores tokens in session entries and sends secure HttpOnly cookies to the browser.

## Performance considerations

- Spotify Web API rate limits require conservative client and server behavior. The app implements caching, coalescing, and a server-side global cooldown when 429 responses are detected.
- Recommended production improvements:
  - Redis for sessions and caches
  - Persistent storage for queue/history if required
  - Monitoring and alerting for rate-limit events

---
[← Home](Home) | [Home](Home) | [Next: Deploiement →](Deploiement)