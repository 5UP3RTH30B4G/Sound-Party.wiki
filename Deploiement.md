# 🚀 Déploiement

Guide complet pour déployer Spotify Connect en production.

## 🎯 Vue d'ensemble

### Prérequis infrastructure
- **Serveur** : Ubuntu 20.04+ ou Debian 11+
- **RAM** : 2GB minimum, 4GB recommandé
- **CPU** : 2 cœurs minimum
- **Stockage** : 10GB disponible
- **Réseau** : IP publique + domaine

### Services requis
- **Node.js** : Version 18+ (LTS recommandée)
- **PM2** : Gestionnaire de processus
- **Nginx** : Proxy inverse
- **Certbot** : Certificats SSL gratuits

## 🔧 Installation serveur

### 1. Mise à jour système
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install curl git build-essential
```

### 2. Installation Node.js
```bash
# NodeSource repository
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# Vérification
node --version
npm --version
```

### 3. Installation PM2
```bash
sudo npm install -g pm2
pm2 startup
# Exécuter la commande affichée
```

### 4. Installation Nginx
```bash
sudo apt install nginx
sudo systemctl enable nginx
sudo systemctl start nginx
```

## 📁 Déploiement application

### 1. Clone et build
```bash
# Clone projet
git clone https://github.com/votre-repo/spotify-connect.git
cd spotify-connect

# Installation dépendances serveur
npm install

# Build frontend
cd client
npm install
npm run build
cd ..
```

### 2. Variables d'environnement
Créer le fichier `.env` :
```env
# Spotify OAuth
SPOTIFY_CLIENT_ID=votre_client_id
SPOTIFY_CLIENT_SECRET=votre_client_secret
SPOTIFY_REDIRECT_URI=https://votre-domaine.com/auth/callback

# Configuration serveur
PORT=3001
NODE_ENV=production
SESSION_SECRET=votre_secret_unique_long

# URLs
CLIENT_URL=https://votre-domaine.com
SERVER_URL=https://votre-domaine.com

# Sécurité
SECURE_COOKIES=true
```

### 3. Configuration PM2
Le fichier `ecosystem.config.js` est déjà configuré :
```javascript
module.exports = {
  apps: [{
    name: 'spotify-connect',
    script: './server/index.js',
    instances: 1,
    exec_mode: 'fork',
    env: {
      NODE_ENV: 'development',
      PORT: 3001
    },
    env_production: {
      NODE_ENV: 'production',
      PORT: 3001
    }
  }]
};
```

Démarrage avec PM2 :
```bash
pm2 start ecosystem.config.js --env production
pm2 save
```

## 🌐 Configuration Nginx

### 1. Configuration site
Créer `/etc/nginx/sites-available/spotify-connect` :
```nginx
server {
    listen 80;
    server_name votre-domaine.com;
    
    # Redirection HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name votre-domaine.com;
    
    # Certificats SSL (généré par Certbot)
    ssl_certificate /etc/letsencrypt/live/votre-domaine.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/votre-domaine.com/privkey.pem;
    
    # Sécurité SSL
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;
    
    # Headers sécurité
    add_header X-Frame-Options DENY;
    add_header X-Content-Type-Options nosniff;
    add_header X-XSS-Protection "1; mode=block";
    
    # Proxy vers Node.js
    location / {
        proxy_pass http://localhost:3001;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
        
        # Socket.IO
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;
    }
    
    # Gestion fichiers statiques
    location /static/ {
        alias /var/www/spotify-connect/client/build/static/;
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

### 2. Activation site
```bash
sudo ln -s /etc/nginx/sites-available/spotify-connect /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

## 🔒 Configuration SSL

### 1. Installation Certbot
```bash
sudo apt install certbot python3-certbot-nginx
```

### 2. Génération certificat
```bash
sudo certbot --nginx -d votre-domaine.com

# Auto-renouvellement
sudo crontab -e
# Ajouter : 0 12 * * * /usr/bin/certbot renew --quiet
```

## 🔧 Variables d'environnement détaillées

### Configuration complète `.env`
```env
# === SPOTIFY API ===
SPOTIFY_CLIENT_ID=abcd1234567890
SPOTIFY_CLIENT_SECRET=xyz9876543210
SPOTIFY_REDIRECT_URI=https://mondomaine.com/auth/callback

# === SERVEUR ===
PORT=3001
NODE_ENV=production
HOST=0.0.0.0

# === SESSION & SECURITE ===
SESSION_SECRET=une-chaine-aleatoire-tres-longue-et-unique-123456789
SECURE_COOKIES=true
COOKIE_DOMAIN=mondomaine.com

# === URLS ===
CLIENT_URL=https://mondomaine.com
SERVER_URL=https://mondomaine.com

# === CORS ===
ALLOWED_ORIGINS=https://mondomaine.com

# === SSL/TLS ===
SSL_CERT_PATH=/etc/letsencrypt/live/mondomaine.com/fullchain.pem
SSL_KEY_PATH=/etc/letsencrypt/live/mondomaine.com/privkey.pem

# === LOGGING ===
LOG_LEVEL=info
LOG_FILE=/var/log/spotify-connect/app.log
```

### Variables Spotify OAuth
Pour obtenir `SPOTIFY_CLIENT_ID` et `SPOTIFY_CLIENT_SECRET` :

1. Aller sur [Spotify Developer Dashboard](https://developer.spotify.com/dashboard)
2. Créer une nouvelle application
3. Configurer les URIs de redirection :
   - `https://votre-domaine.com/auth/callback`
4. Noter Client ID et Client Secret

## 📊 Monitoring et logs

### 1. Monitoring PM2
```bash
# Statut processus
pm2 status

# Logs en temps réel
pm2 logs spotify-connect

# Métriques
pm2 monit

# Redémarrage
pm2 restart spotify-connect
```

### 2. Logs Nginx
```bash
# Logs d'accès
sudo tail -f /var/log/nginx/access.log

# Logs d'erreur
sudo tail -f /var/log/nginx/error.log
```

### 3. Configuration logs application
```javascript
// Ajout dans server/index.js pour production
if (process.env.NODE_ENV === 'production') {
  const winston = require('winston');
  
  const logger = winston.createLogger({
    level: 'info',
    format: winston.format.json(),
    transports: [
      new winston.transports.File({ filename: 'error.log', level: 'error' }),
      new winston.transports.File({ filename: 'combined.log' })
    ]
  });
}
```

## � Scripts de déploiement automatisés

Le projet inclut des scripts de déploiement automatisés dans le dossier `script/` pour faciliter les mises à jour.

### Scripts disponibles

#### 1. `set-deploy-config.cmd` - Configuration sécurisée
```cmd
# Configuration initiale des identifiants serveur
script\set-deploy-config.cmd
```
- Crée un fichier `deploy-config.env` depuis l'exemple
- Définit les variables d'environnement (DEPLOY_HOST, DEPLOY_USER, DEPLOY_PATH)
- Sécurise vos identifiants (fichier ignoré par Git)

#### 2. `setup-ssh.cmd` - Configuration SSH
```cmd
# Configuration automatique des clés SSH
script\setup-ssh.cmd
```
- Génère une clé SSH si nécessaire
- Teste la connexion au serveur
- Affiche les instructions pour configurer la clé publique

#### 3. `deploy.cmd` - Déploiement complet
```cmd
# Déploiement complet avec options
script\deploy.cmd [OPTIONS]

# Exemples d'utilisation :
script\deploy.cmd                    # Déploiement complet
script\deploy.cmd --client-only      # Client React seulement
script\deploy.cmd --server-only      # Serveur Node.js seulement
script\deploy.cmd --no-build         # Sans rebuild
script\deploy.cmd --no-restart       # Sans redémarrage PM2
```

**Options disponibles :**
- `--host HOST` : Serveur cible
- `--user USER` : Utilisateur SSH
- `--path PATH` : Chemin sur le serveur
- `--client-only` : Client React uniquement
- `--server-only` : Serveur Node.js uniquement
- `--no-build` : Pas de rebuild du client
- `--no-restart` : Pas de redémarrage PM2

#### 4. `quick-deploy.cmd` - Déploiement rapide
```cmd
# Déploiement ultra-rapide du client seulement
script\quick-deploy.cmd
```
- Build et déploie uniquement le client React
- Idéal pour les modifications fréquentes du frontend

### Workflow recommandé

#### Configuration initiale (une seule fois)
```cmd
# 1. Configuration des identifiants
script\set-deploy-config.cmd

# 2. Configuration SSH
script\setup-ssh.cmd

# 3. Premier déploiement complet
script\deploy.cmd
```

#### Déploiement quotidien
```cmd
# Modifications frontend seulement
script\quick-deploy.cmd

# Modifications backend seulement
script\deploy.cmd --server-only

# Déploiement complet
script\deploy.cmd
```

### Configuration du fichier `deploy-config.env`
```env
# Configuration de déploiement (créé automatiquement)
DEPLOY_HOST=votre-serveur.com
DEPLOY_USER=votre-utilisateur
DEPLOY_PATH=/var/www/spotify-connect
```

## 🔧 Commandes manuelles alternatives

### Déploiement manuel (si scripts indisponibles)
```bash
# Arrêt application
pm2 stop spotify-connect

# Sauvegarde
cp -r /var/www/spotify-connect /var/www/spotify-connect.backup.$(date +%Y%m%d)

# Mise à jour code
cd /var/www/spotify-connect
git pull origin main

# Installation dépendances
npm install
cd client && npm install && npm run build && cd ..

# Redémarrage
pm2 start spotify-connect
pm2 save
```

### Vérification santé
```bash
# Test HTTP
curl -I https://votre-domaine.com

# Status PM2
pm2 status

# Logs application
pm2 logs spotify-connect --lines 20

# Test processus
pm2 jlist | grep spotify-connect
```

## 🐛 Troubleshooting

### Problèmes courants

**Application ne démarre pas**
```bash
# Vérifier les logs
pm2 logs spotify-connect --lines 50

# Vérifier les variables d'environnement
pm2 env 0  # Si spotify-connect est le processus 0

# Vérifier les ports
sudo netstat -tlnp | grep :3001
```

**SSL/HTTPS ne fonctionne pas**
```bash
# Vérifier certificats
sudo certbot certificates

# Renouveler si expiré
sudo certbot renew

# Vérifier config Nginx
sudo nginx -t
```

**Socket.IO déconnexions**
```bash
# Vérifier configuration proxy
sudo nginx -t

# Augmenter timeout si nécessaire
# Dans nginx config, ajouter :
proxy_read_timeout 3600;
proxy_send_timeout 3600;
```

**Erreurs OAuth Spotify**
- Vérifier `SPOTIFY_REDIRECT_URI` correspond exactement à la config Spotify
- S'assurer que l'app Spotify autorise les bonnes URLs
- Vérifier que les secrets ne contiennent pas d'espaces/caractères spéciaux

### Maintenance

**Mise à jour de sécurité**
```bash
# Mise à jour système
sudo apt update && sudo apt upgrade

# Mise à jour Node.js si nécessaire
sudo npm install -g n
sudo n latest

# Mise à jour dépendances
npm audit fix
```

**Sauvegarde**
```bash
# Sauvegarde code
tar -czf spotify-connect-$(date +%Y%m%d).tar.gz /var/www/spotify-connect

# Sauvegarde logs
tar -czf logs-$(date +%Y%m%d).tar.gz /var/log/nginx /var/log/spotify-connect
```

## 🎯 Optimisations production

### Performance
- **Compression Nginx** : gzip_comp_level 6
- **Cache statiques** : expires 1y pour CSS/JS
- **CDN** : CloudFlare pour assets statiques

### Sécurité
- **Firewall** : Fermer ports inutiles
- **Rate limiting** : nginx limit_req
- **Headers sécurité** : HSTS, CSP
- **Rotation logs** : logrotate config

### Scalabilité
- **Load balancer** : Nginx upstream si multiple instances
- **Sessions Redis** : Pour multiple serveurs
- **Monitoring** : Prometheus + Grafana

---
[← Architecture](Architecture) | [Suivant : FAQ →](FAQ)