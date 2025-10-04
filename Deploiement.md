# 🚀 Déploiement

Guide complet pour déployer Spotify Connect en production.

> **🆕 NOUVEAUTÉ :** Scripts de déploiement automatisés révolutionnaires !  
> **🔑 Clés SSH automatiques** • **🔐 Mots de passe sécurisés** • **📱 Interface mobile corrigée**  
> **⚡ Déploiement en 1 clic** avec détection intelligente de l'authentification  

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
## 🚀 Scripts de déploiement automatisés

Le projet inclut un système de déploiement automatisé complet dans le dossier `script/` avec gestion intelligente de l'authentification SSH.

### 🎯 Script principal

#### `deploy-menu.cmd` - Interface unifiée
```cmd
# Menu principal interactif
script\deploy-menu.cmd
```
**Interface avec 10 options :**
1. ⚙️ Configurer le serveur de déploiement
2. 🔐 Gérer le mot de passe SSH (sauvegarder/tester)
3. 🔑 Configurer les clés SSH (authentification permanente)
4. 🔍 Tester la connexion SSH
5. 🏗️ Construire l'application (npm run build)
6. 🚀 Déployer l'application (automatique)
7. 📊 Voir les logs et gérer l'application
8. 🔧 Configurer les clés Spotify (via SSH)
9. ❓ Aide et documentation
0. 🚪 Quitter

### 🔧 Scripts de configuration

#### 1. `configure-ssh.cmd` - Configuration serveur
```cmd
# Configuration initiale du serveur de déploiement
script\configure-ssh.cmd
```
- Crée le fichier `deploy-config.env`
- Définit DEPLOY_HOST, DEPLOY_USER, DEPLOY_PATH
- Configuration sécurisée (fichier ignoré par Git)

#### 2. `setup-ssh-keys.cmd` - 🆕 Gestion des clés SSH
```cmd
# Configuration automatisée des clés SSH
script\setup-ssh-keys.cmd
```
**Fonctionnalités avancées :**
- 🔍 Vérification des clés SSH existantes
- 🔑 Génération automatique de clés RSA 4096 bits
- 📤 Copie sécurisée vers le serveur
- ✅ Test de connexion sans mot de passe
- 🗑️ Suppression des clés si nécessaire
- 🔧 Diagnostics et résolution de problèmes

#### 3. `ssh-password-manager.cmd` - 🆕 Gestion des mots de passe
```cmd
# Gestionnaire sécurisé de mots de passe SSH
script\ssh-password-manager.cmd
```
- 💾 Sauvegarde sécurisée avec encodage Base64
- 🧪 Test de connexion automatique
- 🗑️ Suppression sécurisée
- 🔄 Exécution automatique de commandes SSH

### 🚀 Scripts de déploiement

#### 1. `deploy-auto.cmd` - 🆕 Déploiement intelligent
```cmd
# Déploiement entièrement automatisé
script\deploy-auto.cmd
```
**Authentification intelligente :**
- 🥇 **Priorité 1** : Clés SSH (si configurées)
- 🥈 **Priorité 2** : Mot de passe sauvegardé
- 🥉 **Fallback** : Saisie manuelle

#### 2. `deploy-ssh.cmd` - Déploiement classique
```cmd
# Déploiement avec saisie manuelle du mot de passe
script\deploy-ssh.cmd
```
- Déploiement étape par étape
- Mot de passe demandé à chaque commande SSH
- Sauvegarde automatique avant déploiement

### 🛠️ Scripts utilitaires

#### 1. `test-ssh.cmd` - Tests de connexion
```cmd
# Test complet de la connexion et des prérequis
script\test-ssh.cmd
```
- Vérification de la connectivité SSH
- Test des prérequis serveur (Node.js, PM2, etc.)
- Diagnostics détaillés

#### 2. `logs-ssh.cmd` - Gestion des logs
```cmd
# Interface de gestion des logs et de l'application
script\logs-ssh.cmd
```
- Consultation des logs PM2
- Contrôle de l'application (start/stop/restart)
- Monitoring en temps réel

#### 3. `fix-mobile-ui.cmd` - 🆕 Corrections mobiles
```cmd
# Application automatique des corrections d'interface mobile
script\fix-mobile-ui.cmd
```
- Corrections CSS pour l'interface mobile
- Player fixe optimisé
- Rebuild automatique du projet IP publique + domaine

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

### 🎯 Workflow recommandé

#### 🆕 Configuration initiale (une seule fois)
```cmd
# 1. Lancer le menu principal
script\deploy-menu.cmd

# 2. Configuration du serveur (Option 1)
# 3. Configuration de l'authentification :
#    - Option 3 : Clés SSH (recommandé) OU
#    - Option 2 : Mot de passe sauvegardé
# 4. Test de connexion (Option 4)
# 5. Premier déploiement (Option 6)
```

#### 🔑 Méthode recommandée : Clés SSH
```cmd
# Configuration automatisée en une fois
script\setup-ssh-keys.cmd

# Puis déploiement sans mot de passe
script\deploy-auto.cmd
```

#### 🔐 Méthode alternative : Mot de passe sauvegardé
```cmd
# Sauvegarde du mot de passe SSH
script\ssh-password-manager.cmd

# Déploiement automatisé
script\deploy-auto.cmd
```

#### 🔄 Déploiement quotidien
```cmd
# Interface mobile avec corrections
script\fix-mobile-ui.cmd

# Déploiement automatique (détecte l'auth disponible)
script\deploy-auto.cmd

# Ou via le menu
script\deploy-menu.cmd → Option 6

```

### 📁 Configuration des fichiers

#### `deploy-config.env` - Configuration serveur
```env
# Configuration de déploiement (créé par configure-ssh.cmd)
DEPLOY_HOST=hostname.example.com
DEPLOY_USER=root
DEPLOY_PATH=/var/www/spotify-connect

# Généré automatiquement le [date]
# Notes:
# - Utilisez deploy-ssh.cmd pour déployer avec mot de passe SSH
# - Assurez-vous que le serveur a Node.js installé
# - Le déploiement créera automatiquement le fichier .env
```

#### `ssh-credentials.dat` - 🆕 Mot de passe sauvegardé
```
# Fichier généré par ssh-password-manager.cmd
# Contient le mot de passe SSH encodé en Base64
# ⚠️ Fichier ignoré par Git pour la sécurité
```

#### Clés SSH - 🆕 Authentification par clé
```bash
# Générées par setup-ssh-keys.cmd
~/.ssh/id_rsa      # Clé privée (locale)
~/.ssh/id_rsa.pub  # Clé publique (copiée sur serveur)

# Sur le serveur :
~/.ssh/authorized_keys  # Contient la clé publique
```

## 🆕 Fonctionnalités avancées

### � Détection intelligente de l'authentification
Le système `deploy-auto.cmd` détecte automatiquement :
1. **Clés SSH disponibles** → Authentification transparente
2. **Mot de passe sauvegardé** → Utilisation automatique
3. **Aucune config** → Demande manuelle avec conseils

### 📱 Optimisations mobiles automatiques
Le script `fix-mobile-ui.cmd` applique :
- **Player fixe** en bas d'écran
- **Contrôles tactiles** optimisés pour mobile
- **Layout responsive** adaptatif
- **Corrections CSS** pour débordements
- **Rebuild automatique** du projet

### 🔐 Sécurité renforcée
- **Encodage Base64** pour les mots de passe temporaires
- **Clés SSH RSA 4096 bits** pour l'authentification permanente
- **Fichiers sensibles** automatiquement ignorés par Git
- **Tests de connexion** avant chaque déploiement

### � Interface utilisateur améliorée
- **Menu interactif** avec navigation intuitive
- **Messages informatifs** sur l'état de l'authentification
- **Codes couleur** pour les différents types de messages
- **Aide contextuelle** et documentation intégrée

### 🔄 Workflow optimisé
- **Point d'entrée unique** avec `deploy-menu.cmd`
- **Détection automatique** de l'environnement
- **Fallback intelligent** entre les modes d'authentification
- **Sauvegarde automatique** avant déploiement

#### `ssh-credentials.dat` - 🆕 Mot de passe sauvegardé
```
# Fichier généré par ssh-password-manager.cmd
# Contient le mot de passe SSH encodé en Base64
# ⚠️ Fichier ignoré par Git pour la sécurité
```

#### Clés SSH - 🆕 Authentification par clé
```bash
# Générées par setup-ssh-keys.cmd
~/.ssh/id_rsa      # Clé privée (locale)
~/.ssh/id_rsa.pub  # Clé publique (copiée sur serveur)

# Sur le serveur :
~/.ssh/authorized_keys  # Contient la clé publique
```

## 🆕 Fonctionnalités avancées

### 🔍 Détection intelligente de l'authentification
Le système `deploy-auto.cmd` détecte automatiquement :
1. **Clés SSH disponibles** → Authentification transparente
2. **Mot de passe sauvegardé** → Utilisation automatique
3. **Aucune config** → Demande manuelle avec conseils

### 📱 Optimisations mobiles automatiques
Le script `fix-mobile-ui.cmd` applique :
- **Player fixe** en bas d'écran
- **Contrôles tactiles** optimisés pour mobile
- **Layout responsive** adaptatif
- **Corrections CSS** pour débordements
- **Rebuild automatique** du projet

### 🔐 Sécurité renforcée
- **Encodage Base64** pour les mots de passe temporaires
- **Clés SSH RSA 4096 bits** pour l'authentification permanente
- **Fichiers sensibles** automatiquement ignorés par Git
- **Tests de connexion** avant chaque déploiement

### 📊 Interface utilisateur améliorée
- **Menu interactif** avec navigation intuitive
- **Messages informatifs** sur l'état de l'authentification
- **Codes couleur** pour les différents types de messages
- **Aide contextuelle** et documentation intégrée

### 🔄 Workflow optimisé
- **Point d'entrée unique** avec `deploy-menu.cmd`
- **Détection automatique** de l'environnement
- **Fallback intelligent** entre les modes d'authentification
- **Sauvegarde automatique** avant déploiement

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

## 🚀 Avantages des nouveaux scripts

### ⚡ Gain de temps
- **Déploiement en 1 clic** au lieu de 10+ commandes manuelles
- **Configuration automatisée** des clés SSH
- **Interface unifiée** pour toutes les opérations

### 🔒 Sécurité améliorée
- **Clés SSH 4096 bits** générées automatiquement
- **Mots de passe** jamais stockés en clair
- **Tests de sécurité** avant chaque déploiement

### 🎯 Facilité d'usage
- **Menu interactif** pour débutants
- **Scripts directs** pour experts
- **Documentation intégrée** et aide contextuelle

### 🔄 Fiabilité
- **Sauvegarde automatique** avant modifications
- **Tests de connexion** systématiques
- **Rollback facile** en cas de problème

### 📱 Support mobile optimisé
- **Corrections CSS** automatiques
- **Interface responsive** garantie
- **Player mobile** fonctionnel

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

## 📋 Résumé des scripts de déploiement

| Script | Fonction | Nouveauté | Priorité |
|--------|----------|-----------|----------|
| `deploy-menu.cmd` | Menu principal | 🆕 Interface unifiée | ⭐⭐⭐ |
| `setup-ssh-keys.cmd` | Clés SSH | 🆕 Configuration auto | ⭐⭐⭐ |
| `deploy-auto.cmd` | Déploiement | 🆕 Auth intelligente | ⭐⭐⭐ |
| `ssh-password-manager.cmd` | Mots de passe | 🆕 Gestion sécurisée | ⭐⭐ |
| `fix-mobile-ui.cmd` | Interface mobile | 🆕 Corrections auto | ⭐⭐ |
| `configure-ssh.cmd` | Config serveur | Amélioré | ⭐ |
| `test-ssh.cmd` | Tests | Amélioré | ⭐ |
| `logs-ssh.cmd` | Monitoring | Amélioré | ⭐ |

**🎵 Déploiement Spotify Connect Nouvelle Génération !**

---
[← Architecture](Architecture) | [Suivant : FAQ →](FAQ)