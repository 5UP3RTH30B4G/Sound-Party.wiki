# Security

This page summarizes the security controls and recommendations for Sound Party.

## Overview

- Authentication: Spotify OAuth 2.0 with state parameter (CSRF protection)
- Transport: HTTPS recommended/required in production
- Sessions: HttpOnly secure cookies; migrate to Redis for persistence in production
- Socket.IO: validate incoming user data and prevent duplicate sessions

## OAuth flow and scopes

Use the OAuth state parameter to protect against CSRF. Required scopes typically include:

```text
user-read-private user-read-email user-read-playback-state user-modify-playback-state user-read-currently-playing streaming
```

Always validate the `state` token returned by Spotify during the callback and reject mismatches.

## Session handling and cookies

Set session cookies as `HttpOnly` and `Secure` in production. Example cookie options:

```javascript
res.cookie('session_id', sessionId, {
  httpOnly: true,
  secure: process.env.NODE_ENV === 'production',
  maxAge: 30 * 24 * 60 * 60 * 1000,
  sameSite: 'lax'
});
```

Consider moving session storage to Redis to avoid session loss on server restarts.

## HTTPS and headers

Use Let's Encrypt or another CA for TLS certs and configure security headers in Nginx:

```nginx
add_header X-XSS-Protection "1; mode=block";
add_header X-Frame-Options DENY;
add_header X-Content-Type-Options nosniff;
add_header Strict-Transport-Security "max-age=63072000; includeSubdomains; preload";
add_header Referrer-Policy "strict-origin-when-cross-origin";
```

## Socket.IO protections

- Prevent duplicate sessions: when a new session for the same Spotify user appears, notify or disconnect the older socket(s).
- Validate socket payloads server-side and avoid trusting client-provided user metadata.

Example (disconnect older sockets):

```javascript
// When a user connects, find existing sockets for that spotifyId and optionally force-disconnect them
```

## Rate limiting and Spotify 429 handling

- Spotify API has strict rate limits. The server keeps lightweight outgoing request counters and, when many 429s are detected, triggers a short global cooldown and notifies clients via `server_rate_limited`.
- Add per-IP or per-session rate limiting middleware in Express for other endpoints (e.g. chat, search) to avoid abuse.

Example (express-rate-limit):

```javascript
const rateLimit = require('express-rate-limit');
app.use('/api/', rateLimit({ windowMs: 15 * 60 * 1000, max: 100 }));
```

## Input validation and sanitization

- Validate and sanitize all user input server-side. Use `express-validator` or similar for chat messages, queue operations, and other user data.

## Logging and monitoring

- Emit security-relevant logs (failed auth, repeated 429s, suspicious socket behavior) to a dedicated security logger. Consider shipping logs to a centralized system.
- Monitor outgoing Spotify request volume and `server_rate_limited` events.

## Recommendations

- Move session storage to Redis for reliability across restarts and horizontally scaled instances
- Implement per-user/request rate limiting and throttling rules
- Harden input validation server-side and avoid any client-only checks
- Use a secrets manager for production secrets and do not keep secrets in repository files

## Incident response

If you suspect a compromise:

1. Rotate secrets and tokens immediately
2. Invalidate sessions (restart server or flush session store)
3. Inspect logs for unusual activity and back up current logs for analysis

### Detection (examples)

```bash
# Check for suspicious access logs
sudo tail -f /var/log/nginx/access.log | grep -E "(40[1-4]|50[0-5])"

# Monitor active connections
ss -tuln | grep :443
ss -tuln | grep :3001

# Check session stats endpoint (if available)
curl -X GET http://localhost:3001/auth/sessions-stats
```

### Emergency response (examples)

```bash
# Invalidate all sessions (quick action)
pm2 restart spotify-connect

# Renew TLS certificates
sudo certbot renew --force-renewal

# Verify file integrity for a subset
find /var/www/spotify-connect -type f -name "*.js" | head -10 | xargs md5sum
```

---
[← Installation](Installation) | [Home](Home)
