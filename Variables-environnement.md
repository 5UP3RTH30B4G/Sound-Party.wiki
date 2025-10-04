# 🔧 Variables d'environnement

Guide complet de configuration des variables d'environnement pour Spotify Connect.

## 📁 Structure des fichiers

```
spotify-connect/
├── server/
│   ├── .env                    # Développement
│   ├── .env.production         # Production
│   ├── .env.test              # Tests
│   └── .env.example           # Template
└── client/
    ├── .env                    # Développement
    ├── .env.production         # Production
    └── .env.example           # Template
```

## 🖥️ Variables serveur

### Développement (`server/.env`)
```env
# ===========================================
# ENVIRONNEMENT DE DÉVELOPPEMENT
# ===========================================

# Configuration générale
NODE_ENV=development
PORT=5000
HOST=localhost

# URLs
CLIENT_URL=http://localhost:3000
SERVER_URL=http://localhost:5000
API_BASE_URL=http://localhost:5000

# Spotify API
SPOTIFY_CLIENT_ID=votre_client_id_development
SPOTIFY_CLIENT_SECRET=votre_client_secret_development
SPOTIFY_REDIRECT_URI=http://localhost:5000/auth/callback
SPOTIFY_SCOPES=user-read-private,user-read-email,user-read-playback-state,user-modify-playback-state,user-read-currently-playing,streaming

# Session et sécurité
SESSION_SECRET=development_session_secret_change_in_production
JWT_SECRET=development_jwt_secret_change_in_production
JWT_EXPIRES_IN=24h

# CORS
CORS_ORIGIN=http://localhost:3000
CORS_CREDENTIALS=true

# Rate Limiting
RATE_LIMIT_WINDOW_MS=60000
RATE_LIMIT_MAX_REQUESTS=100

# Logs
LOG_LEVEL=debug
LOG_FORMAT=dev
LOG_TO_FILE=false

# Socket.IO
SOCKET_CORS_ORIGIN=http://localhost:3000
SOCKET_TRANSPORTS=websocket,polling

# Cache (optionnel)
# REDIS_URL=redis://localhost:6379
# REDIS_PASSWORD=
# CACHE_TTL=3600

# Base de données (optionnel)
# DATABASE_URL=postgresql://user:password@localhost:5432/spotify_connect_dev
# DB_POOL_SIZE=10

# Debug
DEBUG=spotify-connect:*
VERBOSE=true
```

### Production (`server/.env.production`)
```env
# ===========================================
# ENVIRONNEMENT DE PRODUCTION
# ===========================================

# Configuration générale
NODE_ENV=production
PORT=5000
HOST=0.0.0.0

# URLs (MODIFIER AVEC VOTRE DOMAINE)
CLIENT_URL=https://votre-domaine.com
SERVER_URL=https://votre-domaine.com
API_BASE_URL=https://votre-domaine.com

# Spotify API Production
SPOTIFY_CLIENT_ID=votre_client_id_production
SPOTIFY_CLIENT_SECRET=votre_client_secret_production
SPOTIFY_REDIRECT_URI=https://votre-domaine.com/auth/callback
SPOTIFY_SCOPES=user-read-private,user-read-email,user-read-playback-state,user-modify-playback-state,user-read-currently-playing,streaming

# Session et sécurité (GÉNÉRER DES SECRETS FORTS)
SESSION_SECRET=secret_session_tres_long_et_securise_a_generer
JWT_SECRET=secret_jwt_tres_long_et_securise_a_generer
JWT_EXPIRES_IN=24h

# CORS
CORS_ORIGIN=https://votre-domaine.com
CORS_CREDENTIALS=true

# Rate Limiting (plus strict en production)
RATE_LIMIT_WINDOW_MS=60000
RATE_LIMIT_MAX_REQUESTS=50

# Logs
LOG_LEVEL=info
LOG_FORMAT=combined
LOG_TO_FILE=true
LOG_FILE_PATH=/var/log/spotify-connect/app.log

# Socket.IO
SOCKET_CORS_ORIGIN=https://votre-domaine.com
SOCKET_TRANSPORTS=websocket,polling

# Cache Redis (recommandé en production)
REDIS_URL=redis://localhost:6379
REDIS_PASSWORD=redis_password_si_configure
CACHE_TTL=3600

# Base de données (optionnel)
# DATABASE_URL=postgresql://user:password@localhost:5432/spotify_connect_prod
# DB_POOL_SIZE=20
# DB_SSL=true

# Monitoring
HEALTH_CHECK_ENDPOINT=/health
METRICS_ENDPOINT=/metrics

# Performance
CLUSTER_MODE=false
WORKER_PROCESSES=1
MAX_MEMORY_RESTART=1024M

# Sécurité
HELMET_ENABLED=true
HTTPS_ONLY=true
CSP_ENABLED=true

# Debug (désactivé en production)
DEBUG=
VERBOSE=false
```

### Template (`server/.env.example`)
```env
# Copiez ce fichier vers .env et configurez vos valeurs

# Configuration générale
NODE_ENV=development
PORT=5000
CLIENT_URL=http://localhost:3000

# Spotify API - À configurer depuis https://developer.spotify.com/dashboard
SPOTIFY_CLIENT_ID=your_spotify_client_id
SPOTIFY_CLIENT_SECRET=your_spotify_client_secret
SPOTIFY_REDIRECT_URI=http://localhost:5000/auth/callback

# Sécurité - Générez des secrets forts
SESSION_SECRET=your_session_secret
JWT_SECRET=your_jwt_secret

# Optionnel - Redis pour le cache
# REDIS_URL=redis://localhost:6379

# Optionnel - Base de données
# DATABASE_URL=postgresql://user:password@localhost:5432/spotify_connect
```

## 🌐 Variables client

### Développement (`client/.env`)
```env
# ===========================================
# CLIENT - DÉVELOPPEMENT
# ===========================================

# URLs API
REACT_APP_API_URL=http://localhost:5000
REACT_APP_SERVER_URL=http://localhost:5000
REACT_APP_SOCKET_URL=http://localhost:5000

# Configuration
REACT_APP_ENV=development
REACT_APP_VERSION=1.0.0

# Debug
REACT_APP_DEBUG=true
REACT_APP_LOG_LEVEL=debug

# Features flags
REACT_APP_ENABLE_ANALYTICS=false
REACT_APP_ENABLE_SENTRY=false
REACT_APP_ENABLE_HOT_RELOAD=true

# UI
REACT_APP_THEME=dark
REACT_APP_LANGUAGE=fr

# Performance
GENERATE_SOURCEMAP=true
REACT_APP_ENABLE_SW=false

# Build
BUILD_PATH=build
PUBLIC_URL=/
```

### Production (`client/.env.production`)
```env
# ===========================================
# CLIENT - PRODUCTION
# ===========================================

# URLs API (MODIFIER AVEC VOTRE DOMAINE)
REACT_APP_API_URL=https://votre-domaine.com
REACT_APP_SERVER_URL=https://votre-domaine.com
REACT_APP_SOCKET_URL=https://votre-domaine.com

# Configuration
REACT_APP_ENV=production
REACT_APP_VERSION=1.0.0

# Debug (désactivé en production)
REACT_APP_DEBUG=false
REACT_APP_LOG_LEVEL=error

# Features flags
REACT_APP_ENABLE_ANALYTICS=true
REACT_APP_ENABLE_SENTRY=true
REACT_APP_ENABLE_HOT_RELOAD=false

# Analytics (optionnel)
# REACT_APP_GOOGLE_ANALYTICS_ID=GA-XXXXXXXXX
# REACT_APP_SENTRY_DSN=https://xxx@sentry.io/xxx

# UI
REACT_APP_THEME=dark
REACT_APP_LANGUAGE=fr

# Performance
GENERATE_SOURCEMAP=false
REACT_APP_ENABLE_SW=true

# Build
BUILD_PATH=build
PUBLIC_URL=/
```

## 🔐 Gestion sécurisée

### Génération de secrets
```bash
# Générer un secret fort
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"

# Ou avec OpenSSL
openssl rand -hex 64

# Ou avec Python
python3 -c "import secrets; print(secrets.token_hex(64))"
```

### Variables sensibles
**⚠️ Ne jamais committer :**
- `SPOTIFY_CLIENT_SECRET`
- `SESSION_SECRET`
- `JWT_SECRET`
- `REDIS_PASSWORD`
- `DATABASE_URL` avec mot de passe

### Utilisation avec PM2
```javascript
// ecosystem.config.js
module.exports = {
  apps: [{
    name: 'spotify-connect',
    script: './server/index.js',
    env_file: './server/.env',
    env: {
      NODE_ENV: 'development'
    },
    env_production: {
      NODE_ENV: 'production'
    }
  }]
};
```

## 🚀 Déploiement

### Variables d'environnement serveur
```bash
# Exporter les variables pour la session courante
export NODE_ENV=production
export PORT=5000
export SPOTIFY_CLIENT_ID=your_client_id
# ... autres variables

# Ou charger depuis un fichier
set -a && source server/.env.production && set +a
```

### Docker avec variables
```dockerfile
# Dockerfile
FROM node:18-alpine

# Variables d'environnement par défaut
ENV NODE_ENV=production
ENV PORT=5000

# Le reste du Dockerfile...
```

```yaml
# docker-compose.yml
version: '3.8'
services:
  app:
    build: .
    environment:
      - NODE_ENV=production
      - PORT=5000
    env_file:
      - ./server/.env.production
```

### Systemd service
```ini
# /etc/systemd/system/spotify-connect.service
[Unit]
Description=Spotify Connect App
After=network.target

[Service]
Type=simple
User=nodejs
WorkingDirectory=/opt/spotify-connect
EnvironmentFile=/opt/spotify-connect/server/.env.production
ExecStart=/usr/bin/node server/index.js
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

## 🔍 Validation

### Script de validation
```javascript
// scripts/check-env.js
const fs = require('fs');
const path = require('path');

const requiredVars = {
  server: [
    'NODE_ENV',
    'PORT',
    'SPOTIFY_CLIENT_ID',
    'SPOTIFY_CLIENT_SECRET',
    'SESSION_SECRET'
  ],
  client: [
    'REACT_APP_API_URL',
    'REACT_APP_SERVER_URL',
    'REACT_APP_SOCKET_URL'
  ]
};

function checkEnvFile(filePath, vars) {
  if (!fs.existsSync(filePath)) {
    console.error(`❌ Fichier ${filePath} manquant`);
    return false;
  }

  const envContent = fs.readFileSync(filePath, 'utf8');
  const missingVars = [];

  vars.forEach(varName => {
    if (!envContent.includes(`${varName}=`) || 
        envContent.includes(`${varName}=your_`) ||
        envContent.includes(`${varName}=votre_`)) {
      missingVars.push(varName);
    }
  });

  if (missingVars.length > 0) {
    console.error(`❌ Variables manquantes dans ${filePath}:`);
    missingVars.forEach(v => console.error(`   - ${v}`));
    return false;
  }

  console.log(`✅ ${filePath} correctement configuré`);
  return true;
}

// Vérification
const serverEnv = path.join(__dirname, '../server/.env');
const clientEnv = path.join(__dirname, '../client/.env');

const serverOk = checkEnvFile(serverEnv, requiredVars.server);
const clientOk = checkEnvFile(clientEnv, requiredVars.client);

if (serverOk && clientOk) {
  console.log('\n🎉 Configuration complète !');
  process.exit(0);
} else {
  console.log('\n💥 Configuration incomplète');
  process.exit(1);
}
```

### Utilisation
```bash
# Vérifier la configuration
node scripts/check-env.js

# Ajouter au package.json
{
  "scripts": {
    "check:env": "node scripts/check-env.js",
    "prestart": "npm run check:env"
  }
}
```

## 🎯 Bonnes pratiques

### Sécurité
1. **Secrets forts** : Utilisez des générateurs de secrets cryptographiques
2. **Rotation** : Changez régulièrement les secrets
3. **Principe du moindre privilège** : Exposez seulement les variables nécessaires
4. **Chiffrement** : Chiffrez les variables sensibles en transit et au repos

### Organisation
1. **Séparation** : Fichiers différents par environnement
2. **Documentation** : Commentez les variables complexes
3. **Validation** : Vérifiez la présence des variables au démarrage
4. **Templates** : Maintenez des fichiers `.example` à jour

### Développement
1. **Local first** : Configurez d'abord en local
2. **Cohérence** : Gardez la même structure entre environnements
3. **Tests** : Testez avec différentes configurations
4. **Monitoring** : Surveillez les variables en production

## 📋 Checklist de déploiement

### Avant déploiement
- [ ] Fichiers `.env.production` créés
- [ ] Secrets forts générés
- [ ] URLs de production configurées
- [ ] Variables sensibles sécurisées
- [ ] Validation passée (`npm run check:env`)

### Configuration Spotify
- [ ] Application production créée sur Spotify Developer
- [ ] Redirect URI de production ajoutée
- [ ] Client ID/Secret de production obtenus
- [ ] Domaine ajouté dans les settings Spotify

### Variables critiques vérifiées
- [ ] `SPOTIFY_CLIENT_ID` et `SPOTIFY_CLIENT_SECRET`
- [ ] `SESSION_SECRET` et `JWT_SECRET` uniques
- [ ] URLs pointant vers le domaine de production
- [ ] CORS configuré pour le domaine de production
- [ ] Logs configurés pour la production

---

[← Retour à Configuration serveur](Configuration-serveur) | [Retour au wiki](Home) | [Suivant : Troubleshooting déploiement →](Troubleshooting-deploiement)