# ⚙️ Configuration

Guide de configuration complète de Spotify Connect pour le développement et la production.

## 🎵 Configuration Spotify

### Application Spotify Developer

#### Création de l'application
1. **Accédez au dashboard** : [Spotify Developer Dashboard](https://developer.spotify.com/dashboard)
2. **Connectez-vous** avec votre compte Spotify
3. **Créez une nouvelle app** :
   - Nom : `Spotify Connect`
   - Description : `Application collaborative de contrôle Spotify`
   - Website : `http://localhost:3000` (développement) ou votre domaine
   - Redirect URI : `http://localhost:5000/auth/callback`

#### Permissions requises
Votre application doit avoir accès aux scopes suivants :
- `user-read-private` - Informations de profil utilisateur
- `user-read-email` - Adresse email de l'utilisateur
- `user-read-playback-state` - État de lecture actuel
- `user-modify-playback-state` - Contrôle de la lecture
- `user-read-currently-playing` - Chanson en cours de lecture
- `streaming` - Lecture dans le navigateur (optionnel)

## 🔧 Configuration serveur

### Variables d'environnement

#### Développement (`server/.env`)
```env
# Environnement
NODE_ENV=development
PORT=5000
CLIENT_URL=http://localhost:3000

# Configuration Spotify
SPOTIFY_CLIENT_ID=votre_client_id_spotify
SPOTIFY_CLIENT_SECRET=votre_client_secret_spotify
SPOTIFY_REDIRECT_URI=http://localhost:5000/auth/callback

# API Base URL
API_BASE_URL=http://localhost:5000

# Debug (optionnel)
DEBUG=true
LOG_LEVEL=debug
```

#### Production (`server/.env`)
```env
# Environnement
NODE_ENV=production
PORT=5000
CLIENT_URL=https://votre-domaine.com

# Configuration Spotify
SPOTIFY_CLIENT_ID=votre_client_id_spotify
SPOTIFY_CLIENT_SECRET=votre_client_secret_spotify
SPOTIFY_REDIRECT_URI=https://votre-domaine.com/auth/callback

# API Base URL
API_BASE_URL=https://votre-domaine.com

# Sécurité
SESSION_SECRET=votre_secret_session_tres_long
CORS_ORIGIN=https://votre-domaine.com

# Logs
LOG_LEVEL=info
```

### Configuration PM2

#### Fichier `ecosystem.config.js`
```javascript
module.exports = {
  apps: [{
    name: 'spotify-connect-server',
    script: 'server/index.js',
    instances: 1,
    exec_mode: 'fork',
    watch: false,
    max_memory_restart: '1G',
    env: {
      NODE_ENV: 'production',
      PORT: 5000
    },
    error_file: './logs/err.log',
    out_file: './logs/out.log',
    log_file: './logs/combined.log',
    time: true
  }]
};
```

## 🌐 Configuration client

### Variables d'environnement client

#### Développement (`client/.env`)
```env
REACT_APP_API_URL=http://localhost:5000
REACT_APP_SERVER_URL=http://localhost:5000
REACT_APP_SOCKET_URL=http://localhost:5000
```

#### Production (`client/.env.production`)
```env
REACT_APP_API_URL=https://votre-domaine.com
REACT_APP_SERVER_URL=https://votre-domaine.com
REACT_APP_SOCKET_URL=https://votre-domaine.com
```

### Configuration de build

#### Package.json optimisations
```json
{
  "scripts": {
    "build": "react-scripts build",
    "build:analyze": "npm run build && npx source-map-explorer 'build/static/js/*.js'"
  },
  "homepage": "/"
}
```

## 🔒 Configuration de sécurité

### HTTPS/SSL

#### Certificat Let's Encrypt
```bash
# Installation Certbot
sudo apt install certbot python3-certbot-nginx

# Génération certificat
sudo certbot --nginx -d votre-domaine.com

# Auto-renouvellement
echo "0 12 * * * /usr/bin/certbot renew --quiet" | sudo crontab -
```

#### Configuration Nginx
```nginx
server {
    listen 443 ssl http2;
    server_name votre-domaine.com;
    
    ssl_certificate /etc/letsencrypt/live/votre-domaine.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/votre-domaine.com/privkey.pem;
    
    # Sécurité SSL
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-RSA-AES256-GCM-SHA512:DHE-RSA-AES256-GCM-SHA512;
    ssl_prefer_server_ciphers off;
    
    # Headers de sécurité
    add_header X-Frame-Options DENY;
    add_header X-Content-Type-Options nosniff;
    add_header X-XSS-Protection "1; mode=block";
    add_header Strict-Transport-Security "max-age=63072000";
}
```

### Firewall
```bash
# UFW (Ubuntu)
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
sudo ufw allow 'Nginx Full'
sudo ufw enable
```

## 🗄️ Configuration base de données (optionnel)

### Redis pour sessions (recommandé en production)
```bash
# Installation Redis
sudo apt install redis-server

# Configuration Redis
sudo nano /etc/redis/redis.conf
# Modifier : supervised systemd
# Modifier : maxmemory 256mb
# Modifier : maxmemory-policy allkeys-lru

sudo systemctl restart redis
```

### Configuration serveur avec Redis
```javascript
// server/config/session.js
const session = require('express-session');
const RedisStore = require('connect-redis')(session);
const redis = require('redis');

const redisClient = redis.createClient({
  host: 'localhost',
  port: 6379
});

module.exports = session({
  store: new RedisStore({ client: redisClient }),
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: {
    secure: process.env.NODE_ENV === 'production',
    httpOnly: true,
    maxAge: 24 * 60 * 60 * 1000 // 24 heures
  }
});
```

## 🔧 Configuration avancée

### Rate Limiting
```javascript
// server/middleware/rateLimit.js
const rateLimit = require('express-rate-limit');

const spotifyApiLimit = rateLimit({
  windowMs: 60 * 1000, // 1 minute
  max: 100, // limite par fenêtre
  message: 'Trop de requêtes vers l\'API Spotify',
  standardHeaders: true,
  legacyHeaders: false
});

module.exports = { spotifyApiLimit };
```

### Logging
```javascript
// server/config/logger.js
const winston = require('winston');

const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),
  transports: [
    new winston.transports.File({ filename: 'logs/error.log', level: 'error' }),
    new winston.transports.File({ filename: 'logs/combined.log' })
  ]
});

if (process.env.NODE_ENV !== 'production') {
  logger.add(new winston.transports.Console({
    format: winston.format.simple()
  }));
}

module.exports = logger;
```

## 🧪 Configuration de test

### Variables de test
```env
# server/.env.test
NODE_ENV=test
PORT=5001
CLIENT_URL=http://localhost:3001

# Spotify test (créez une app dédiée aux tests)
SPOTIFY_CLIENT_ID=test_client_id
SPOTIFY_CLIENT_SECRET=test_client_secret
SPOTIFY_REDIRECT_URI=http://localhost:5001/auth/callback

API_BASE_URL=http://localhost:5001
```

### Jest configuration
```json
// package.json
{
  "jest": {
    "testEnvironment": "node",
    "setupFilesAfterEnv": ["<rootDir>/tests/setup.js"],
    "testMatch": ["**/__tests__/**/*.js", "**/?(*.)+(spec|test).js"]
  }
}
```

## 🔍 Validation de configuration

### Script de vérification
```bash
#!/bin/bash
# check-config.sh

echo "🔍 Vérification de la configuration..."

# Vérifier Node.js
node_version=$(node --version 2>/dev/null)
if [ $? -eq 0 ]; then
    echo "✅ Node.js: $node_version"
else
    echo "❌ Node.js non installé"
fi

# Vérifier les variables d'environnement
if [ -f "server/.env" ]; then
    echo "✅ Fichier .env trouvé"
    
    if grep -q "SPOTIFY_CLIENT_ID" server/.env; then
        echo "✅ SPOTIFY_CLIENT_ID configuré"
    else
        echo "❌ SPOTIFY_CLIENT_ID manquant"
    fi
    
    if grep -q "SPOTIFY_CLIENT_SECRET" server/.env; then
        echo "✅ SPOTIFY_CLIENT_SECRET configuré"
    else
        echo "❌ SPOTIFY_CLIENT_SECRET manquant"
    fi
else
    echo "❌ Fichier server/.env manquant"
fi

# Vérifier PM2
if command -v pm2 &> /dev/null; then
    echo "✅ PM2 installé"
else
    echo "⚠️  PM2 non installé (optionnel pour développement)"
fi

echo "✅ Vérification terminée"
```

## 📚 Configuration par environnement

### Développement local
- Variables `.env` avec localhost
- Hot reload activé
- Logs détaillés
- Pas de cache

### Staging/Test
- Variables de test
- Données de test Spotify
- Monitoring léger
- Cache activé

### Production
- Variables sécurisées
- HTTPS obligatoire
- Logs optimisés
- Cache et compression
- Monitoring complet

---

[← Retour au wiki](Home) | [Suivant : Premier démarrage →](Premier-demarrage)