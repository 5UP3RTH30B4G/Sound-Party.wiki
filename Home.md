# 🎵 Sound Party (Spotify Connect)

Sound Party is a collaborative web application that lets multiple users control Spotify playback together in real time.

## 🚀 Quick start

Prerequisites:
- Node.js 16+ (Node 18+ recommended)
- npm
- A Spotify account (Premium for local playback/control)
- A Spotify Developer app (Client ID / Secret)

Quick install:
1. Read the full setup guide: [Installation](Installation)
2. For production deployment see: [Deployment](Deploiement)

## Documentation

- Technical overview: [Architecture](Architecture)
- Security: [Securite](Securite)
- Troubleshooting & tips: [FAQ](FAQ)

## Notable features (updated)

- Shared playback control (party mode) — server-authoritative playback synchronization
- Solo playback — local playback control for Premium users with direct Spotify API calls
- Device selector fetches devices when you open the menu (background fetch with a loading indicator)
- Client-side coalescing and debounce for device and playback queries to reduce Spotify rate usage
- After transferring devices the client requests a sync so other connected clients update their UI
- Automatic pause of local playback when joining a party (prevents duplicate audio)
- Shared queue, real-time chat, responsive UI for desktop and mobile

## Tech stack

- Frontend: React, Material-UI, Socket.IO client
- Backend: Node.js, Express, Socket.IO
- API: Spotify Web API (OAuth 2.0)

## Scripts

The repository contains convenience scripts for development and Windows-friendly deployment helpers in the `script/` folder. Use `npm run dev` from the project root to start both client and server in development mode (this runs a small helper that copies environment variables into client/server and starts both processes).

## Need help?
If you hit problems, start with the [FAQ](FAQ) and the installation guide. If the issue persists, open an issue on the repository with logs and reproduction steps.

---
[Next: Architecture →](Architecture)