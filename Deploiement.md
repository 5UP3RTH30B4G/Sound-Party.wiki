# Deployment

This document summarizes recommended production deployment steps and the available deployment helpers in the `script/` folder.

## Overview and prerequisites

- Recommended OS: Ubuntu 20.04+ or Debian 11+
- Minimum resources: 2 GB RAM (4 GB recommended), 2 CPU cores
- Public IP and a DNS name for the server

Services used in production:

- Node.js (18+ recommended)
- PM2 for process management
- Nginx as a reverse proxy and static asset server
- Certbot for Let's Encrypt TLS certificates

## Production deployment (high-level)

1. Clone the repository on the target host or upload the project files (if you want to gain time, do not upload `node_modules` directly on the server. use `npm install` to create it).

2. Install runtime dependencies on the host:

```bash
sudo apt install npm
sudo npm install pm2
```

3. Build the client and install server dependencies (or build in local dev and upload):

```bash
cd /var/www/your-app
npm install
cd client
npm install
cd ../server
npm install
cd ../client
npm run build #or build in local dev and upload to reduce server load
cd ..
```

4. Configure environment variables for production (set `NODE_ENV=production`, `PORT`, `SPOTIFY_CLIENT_ID`, `SPOTIFY_CLIENT_SECRET`, `SESSION_SECRET`, `CLIENT_URL`, etc.). Do not commit secrets. Use system environment or a protected file on the server.

5. Serve with PM2 (example):

```bash
pm2 start
pm2 save
```

6. Configure Nginx to reverse proxy HTTP(S) to your Node application and to serve `client/build` static files. Enable TLS via Certbot.

## Nginx example (brief)

Proxy requests to Node on the internal port and serve static files from `client/build`. Ensure WebSocket proxy headers are preserved for Socket.IO.

## Rate limiting and Spotify API protections

Important: Spotify Web API applies rate limits. The server implements outgoing request counting and triggers a short global cooldown if Spotify returns 429. The server also coalesces frequent playback-state requests per session to avoid overload. In production, monitor these events and consider:

- Adding a CDN for static assets
- Using Redis for session storage and cache (recommended)
- Monitoring outgoing Spotify request volume and logging client activity that causes spikes

## Monitoring & logs

- Use PM2 to monitor node process health and logs (`pm2 status`, `pm2 logs`)
- Nginx access and error logs are useful for HTTP/S health checks
- Consider log shipping (ELK, Grafana Loki) for centralized monitoring

## Useful tips

- Use Redis for sessions if you run multiple server instances
- Ensure your Spotify redirect URI matches exactly what's configured in the Spotify developer dashboard
- Watch for server-side `server_rate_limited` notifications emitted to clients — they indicate you hit a protective cooldown caused by many outgoing Spotify requests

---
[← Architecture](Architecture) | [Home](Home) | [Next: FAQ →](FAQ)