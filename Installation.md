# 🔧 Installation and Setup

Complete guide to install and configure Sound Party (Spotify Connect).

## Requirements

### System
- Node.js 16+ (Node 18+ recommended)
- npm (bundled with Node.js)
- Git

### Spotify
- Spotify account (Premium required to control playback directly)
- A Spotify Developer application (Client ID / Client Secret)

## Quick install (development)

1. Clone the repository

```bash
git clone https://github.com/5UP3RTH30B4G/spotify-connect.git
cd "Sound-Party" # or the folder you cloned to
npm install; cd client; npm install; cd ../server; npm install; cd ..
```

2. The project includes a helper that copies the root `.env` into the `client` and `server` folders for local development and then starts both processes. From the repository root run:

```powershell
npm run dev
```

This command will:
- copy the root `.env` into `client/.env` and `server/.env` (script: `scripts/copy-root-env.js`)
- start the server (default dev port 5000) and the client (default dev port 3000) concurrently

If you prefer to run client and server separately, open two terminals:

```powershell
# Terminal A - server
cd server
npm run dev

# Terminal B - client
cd client
npm start
```

## Environment variables

Rename the `.env.example` to `.env` at the repository root and fill in the required [Spotify credentials](#spotify-developer-configuration).


Notes:
- The repo uses the copy helper and `npm run dev` for convenience in development. In production you will create environment files per service and not rely on the helper script.

## How the dev flow differs from production

- Dev: `npm run dev` runs a small script to copy the root `.env` to `client/.env` and `server/.env`, then starts both processes (concurrently). Client runs on port 3000 and server on 5000 by default in this repository's dev setup.
- Prod: build the client (`npm run build`) and deploy the compiled `client/build` assets behind a reverse proxy (NGINX) and run the server with PM2 or another process manager.

## Spotify Developer configuration

1. Go to https://developer.spotify.com/dashboard and create an app
2. Add a Redirect URI matching your server callback (e.g. `http://127.0.0.1:5000/auth/callback` for local dev)
3. Save Client ID and Client Secret in your `.env`

## Rate limits and best practices

- Spotify Web API enforces rate limits. The server includes conservative protections (coalescing and a global cooldown when Spotify responds 429). The client also coalesces device and playback requests to reduce outgoing load.
- Read the recommended best practices on the Spotify Developer site: https://developer.spotify.com/documentation/web-api/

See the full production deployment guide: [Deploiement](Deploiement)

---
[← FAQ](FAQ) | [Home](Home) | [Security →](Security)