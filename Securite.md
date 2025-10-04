# 🔒 Sécurité

Documentation des mesures de sécurité mises en place dans Spotify Connect.

## 🛡️ Vue d'ensemble sécurité

### Niveau de sécurité
- **Authentification** : OAuth 2.0 Spotify avec validation d'état
- **Transport** : HTTPS obligatoire (Let's Encrypt)
- **Sessions** : Gestion sécurisée avec cookies HttpOnly
- **API** : Protection contre les accès non autorisés
- **Socket.IO** : Validation utilisateur et prévention doublons

## 🔐 Authentification OAuth 2.0

### Flux d'authentification sécurisé
```javascript
// Génération état aléatoire (CSRF protection)
const state = generateRandomString(16);
const sessionId = generateRandomString(32);

// Validation côté serveur
if (state === null || state !== storedState) {
  return res.redirect(`${CLIENT_URL}/?error=state_mismatch`);
}
```

### Scopes Spotify demandés
```javascript
const scope = [
  'user-read-private',           // Informations profil
  'user-read-email',            // Email utilisateur
  'user-read-playback-state',   // État lecture
  'user-modify-playback-state', // Contrôle lecture
  'user-read-currently-playing', // Morceau actuel
  'streaming'                   // Lecture via Web API
].join(' ');
```

### Protection contre attaques
- **CSRF** : Validation paramètre `state` aléatoire
- **Session hijacking** : Cookies HttpOnly + Secure
- **Replay attacks** : Tokens à durée limitée + refresh

## 🍪 Gestion des sessions

### Configuration cookies sécurisés
```javascript
// Cookie de session principal
res.cookie('session_id', sessionId, { 
  httpOnly: true,                    // Inaccessible via JavaScript
  secure: process.env.NODE_ENV === 'production', // HTTPS uniquement
  maxAge: 30 * 24 * 60 * 60 * 1000, // 30 jours
  sameSite: 'lax'                    // Protection CSRF
});

// État d'authentification temporaire
res.cookie('spotify_auth_state', state, {
  httpOnly: true,
  secure: process.env.NODE_ENV === 'production',
  maxAge: 10 * 60 * 1000            // 10 minutes seulement
});
```

### Stockage en mémoire sécurisé
```javascript
class SessionManager {
  createSession(sessionId, sessionData) {
    this.sessions.set(sessionId, {
      ...sessionData,
      createdAt: new Date(),
      lastAccess: new Date()         // Tracking accès
    });
  }
  
  // Nettoyage automatique sessions expirées
  cleanExpiredSessions(maxAge = 24 * 60 * 60 * 1000) {
    // Suppression sessions > 24h inactives
  }
}
```

## 🔒 HTTPS et certificats SSL

### Configuration SSL Let's Encrypt
```javascript
// Configuration serveur HTTPS obligatoire
const sslOptions = {
  key: fs.readFileSync('/etc/letsencrypt/live/scpearth.fr/privkey.pem'),
  cert: fs.readFileSync('/etc/letsencrypt/live/scpearth.fr/fullchain.pem')
};

const server = https.createServer(sslOptions, app);
```

### Headers de sécurité Nginx
```nginx
# Protection XSS
add_header X-XSS-Protection "1; mode=block";

# Protection contre clickjacking  
add_header X-Frame-Options DENY;

# Protection MIME sniffing
add_header X-Content-Type-Options nosniff;

# HSTS (HTTPS strict)
add_header Strict-Transport-Security "max-age=63072000; includeSubdomains; preload";

# Referrer policy
add_header Referrer-Policy "strict-origin-when-cross-origin";
```

## 🛡️ Protection API

### Middleware d'authentification
```javascript
const requireAuth = (req, res, next) => {
  // Récupération token depuis session
  let access_token = req.cookies?.access_token;
  let sessionId = req.cookies?.session_id;
  
  // Fallback : récupération depuis sessionManager
  if (!access_token && sessionId) {
    const session = sessionManager.getSession(sessionId);
    if (session && session.access_token) {
      access_token = session.access_token;
    }
  }
  
  if (!access_token) {
    return res.status(401).json({ error: 'Not authenticated' });
  }
  
  req.access_token = access_token;
  next();
};
```

### Validation tokens Spotify
```javascript
// Vérification validité token à chaque requête critique
try {
  const response = await axios.get('https://api.spotify.com/v1/me', {
    headers: { 'Authorization': 'Bearer ' + session.access_token }
  });
  
  res.json({ authenticated: true, user: response.data });
} catch (error) {
  // Token expiré/invalide → déconnexion automatique
  res.json({ authenticated: false });
}
```

## 🔌 Sécurité Socket.IO

### Prévention connexions multiples
```javascript
socket.on('user_connected', (userData) => {
  // Recherche sessions existantes même utilisateur
  const existingUserSockets = Array.from(connectedUsers.entries())
    .filter(([socketId, user]) => 
      user.spotifyId === userData.spotifyId && socketId !== socket.id
    )
    .map(([socketId]) => socketId);

  // Déconnexion forcée anciennes sessions
  if (existingUserSockets.length > 0) {
    existingUserSockets.forEach(oldSocketId => {
      const oldSocket = io.sockets.sockets.get(oldSocketId);
      if (oldSocket) {
        oldSocket.emit('force_disconnect', {
          reason: 'new_session',
          message: 'Une nouvelle session a été ouverte depuis un autre appareil'
        });
      }
    });
  }
});
```

### Protection contre spam
```javascript
// Système limitation logs (anti-spam serveur)
const shouldLog = (logKey, intervalMs = 10000) => {
  const now = Date.now();
  const lastTime = lastLogTimes.get(logKey);
  
  if (!lastTime || (now - lastTime) >= intervalMs) {
    lastLogTimes.set(logKey, now);
    return true;
  }
  return false;
};
```

### Configuration CORS Socket.IO
```javascript
const io = socketIo(server, {
  cors: {
    origin: process.env.CLIENT_URL || "https://scpearth.fr:3000",
    methods: ["GET", "POST"],
    credentials: true
  },
  // Timeouts sécurisés
  pingTimeout: 60000,
  pingInterval: 25000
});
```

## 🧹 Nettoyage automatique

### Rotation sessions
```javascript
// Nettoyage automatique toutes les heures
setInterval(() => {
  sessionManager.cleanExpiredSessions();
}, 60 * 60 * 1000);

// Déconnexion automatique des sessions expirées
cleanExpiredSessions(maxAge = 24 * 60 * 60 * 1000) {
  const now = new Date();
  let cleaned = 0;
  
  for (const [sessionId, session] of this.sessions.entries()) {
    if (now - session.lastAccess > maxAge) {
      this.deleteSession(sessionId);
      cleaned++;
    }
  }
  
  if (cleaned > 0) {
    console.log(`🧹 ${cleaned} sessions expirées nettoyées`);
  }
}
```

### Nettoyage cookies à la déconnexion
```javascript
router.post('/logout', (req, res) => {
  const sessionId = req.cookies?.session_id;
  
  // Suppression session serveur
  if (sessionId) {
    sessionManager.deleteSession(sessionId);
  }
  
  // Nettoyage complet cookies client
  res.clearCookie('access_token');
  res.clearCookie('refresh_token');
  res.clearCookie('session_id');
  res.clearCookie('spotify_auth_state');
  
  res.json({ success: true });
});
```

## ⚠️ Limitations de sécurité

### Stockage en mémoire
- **Problème** : Sessions perdues au redémarrage serveur
- **Impact** : Utilisateurs déconnectés lors des mises à jour
- **Amélioration possible** : Redis ou base de données persistante

### Validation côté client
- **Problème** : Certaines validations uniquement côté frontend
- **Impact** : Possible bypass avec outils développeur
- **Amélioration possible** : Validation serveur renforcée

### Rate limiting
- **Problème** : Pas de limitation requêtes par utilisateur
- **Impact** : Possible surcharge API Spotify
- **Amélioration possible** : Middleware rate limiting

## 🔧 Améliorations recommandées

### Sécurité renforcée
```javascript
// Headers sécurité additionnels
app.use((req, res, next) => {
  res.setHeader('X-Content-Type-Options', 'nosniff');
  res.setHeader('X-Frame-Options', 'DENY');
  res.setHeader('X-XSS-Protection', '1; mode=block');
  next();
});

// Rate limiting
const rateLimit = require('express-rate-limit');
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100 // 100 requêtes par IP
});
app.use('/api/', limiter);
```

### Validation entrées
```javascript
// Validation paramètres utilisateur
const { body, validationResult } = require('express-validator');

router.post('/chat-message', [
  body('message').isLength({ min: 1, max: 500 }).trim().escape(),
], (req, res) => {
  const errors = validationResult(req);
  if (!errors.isEmpty()) {
    return res.status(400).json({ errors: errors.array() });
  }
  // Traitement sécurisé
});
```

### Monitoring sécurité
```javascript
// Logs sécurité détaillés
const winston = require('winston');

const securityLogger = winston.createLogger({
  level: 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.json()
  ),
  transports: [
    new winston.transports.File({ filename: 'security.log' })
  ]
});

// Log tentatives d'accès non autorisées
app.use((req, res, next) => {
  if (req.url.includes('/auth/') || req.url.includes('/api/')) {
    securityLogger.info({
      event: 'api_access',
      ip: req.ip,
      url: req.url,
      userAgent: req.get('User-Agent')
    });
  }
  next();
});
```

## 📋 Checklist sécurité

### ✅ Mesures en place
- [x] HTTPS obligatoire avec certificats Let's Encrypt
- [x] OAuth 2.0 Spotify avec validation état CSRF
- [x] Sessions sécurisées avec cookies HttpOnly
- [x] Nettoyage automatique sessions expirées
- [x] Protection contre connexions multiples même utilisateur
- [x] Validation tokens Spotify à chaque requête critique
- [x] Configuration CORS restrictive
- [x] Headers sécurité de base

### ⚠️ Améliorations possibles
- [ ] Rate limiting par utilisateur/IP
- [ ] Validation serveur toutes entrées utilisateur
- [ ] Logging sécurité complet
- [ ] Sessions persistantes (Redis)
- [ ] Chiffrement données sensibles
- [ ] Audit sécurité automatisé
- [ ] Monitoring intrusions
- [ ] Backup sécurisé

## 🚨 Procédures d'incident

### Détection compromission
```bash
# Vérifier logs d'accès suspects
sudo tail -f /var/log/nginx/access.log | grep -E "(40[1-4]|50[0-5])"

# Monitoring connexions actives
ss -tuln | grep :443
ss -tuln | grep :3001

# Vérifier sessions suspectes
curl -X GET http://localhost:3001/auth/sessions-stats
```

### Réponse d'urgence
```bash
# Invalidation immédiate toutes sessions
pm2 restart spotify-connect

# Renouvellement certificats SSL
sudo certbot renew --force-renewal

# Vérification intégrité fichiers
find /var/www/spotify-connect -type f -name "*.js" | head -10 | xargs md5sum
```

---
[← FAQ](FAQ) | [🏠 Accueil](Home)