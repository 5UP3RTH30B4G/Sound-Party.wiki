# 🔧 Installation et Configuration

Guide complet pour installer et configurer Spotify Connect.

## 📋 Prérequis

### Système
- **Node.js** 16.0+ ([Télécharger](https://nodejs.org/))
- **npm** 8.0+ (inclus avec Node.js)
- **Git** ([Télécharger](https://git-scm.com/))

### Spotify
- **Compte Spotify Premium** (requis pour contrôler la lecture)
- **Application Spotify Developer** ([Créer ici](https://developer.spotify.com/dashboard))

## 🚀 Installation

### 1. Cloner le projet
```bash
git clone https://github.com/5UP3RTH30B4G/spotify-connect
cd spotify-connect
```

### 2. Configuration Spotify Developer

#### Créer une application Spotify
1. Allez sur [Spotify Developer Dashboard](https://developer.spotify.com/dashboard)
2. Connectez-vous et cliquez sur **"Create App"**
3. Remplissez :
   ```
   App name: Spotify Connect
   App description: Application collaborative de contrôle Spotify
   Website: http://127.0.0.1:3000
   Redirect URI: http://127.0.0.1:5000/auth/callback
   ```
4. Cochez **"Web API"** et créez l'application
5. Notez votre **Client ID** et **Client Secret**

### 3. Configuration serveur

#### Installation des dépendances
```bash
cd server
npm install
```

#### Variables d'environnement
Créez `server/.env` :
```env
# Environnement
NODE_ENV=development
PORT=5000
CLIENT_URL=http://localhost:3000

# Spotify (remplacez par vos valeurs)
SPOTIFY_CLIENT_ID=votre_client_id
SPOTIFY_CLIENT_SECRET=votre_client_secret
SPOTIFY_REDIRECT_URI=http://localhost:5000/auth/callback

# API
API_BASE_URL=http://localhost:5000
```

### 4. Configuration client

#### Installation des dépendances
```bash
cd ../client
npm install
```

#### Variables d'environnement (optionnel)
Créez `client/.env` :
```env
REACT_APP_API_URL=http://localhost:5000
REACT_APP_SOCKET_URL=http://localhost:5000
```

## 🎬 Premier démarrage

### Méthode simple (recommandée)
```bash
# Depuis la racine du projet
npm run dev
```
Cette commande lance automatiquement le serveur (port 5000) et le client (port 3000).

### Méthode manuelle
```bash
# Terminal 1 - Serveur
cd server
npm run dev

# Terminal 2 - Client
cd client
npm start
```

### Test de l'application
1. Ouvrez http://localhost:3000
2. Cliquez sur "Se connecter avec Spotify"
3. Autorisez l'application
4. Vous devriez voir l'interface principale

## ⚠️ Résolution de problèmes

### "Cannot connect to Spotify API"
- Vérifiez `SPOTIFY_CLIENT_ID` et `SPOTIFY_CLIENT_SECRET`
- Vérifiez que `SPOTIFY_REDIRECT_URI` correspond exactement

### "Port already in use"
```bash
# Changer de port ou tuer le processus
sudo fuser -k 5000/tcp
# ou
export PORT=5001
```

### "npm ERR!"
```bash
# Nettoyer et réinstaller
rm -rf node_modules package-lock.json
npm install
```

### Variables d'environnement non reconnues
- Vérifiez que le fichier `.env` est dans le bon dossier
- Redémarrez l'application après modification

## 🔧 Configuration avancée

### HTTPS local (optionnel)
Pour tester HTTPS en local :
```bash
# Générer des certificats auto-signés
mkdir server/ssl
openssl req -x509 -newkey rsa:4096 -nodes -keyout server/ssl/privkey.pem -out server/ssl/fullchain.pem -days 365
```

### PM2 (production)
```bash
# Installer PM2
npm install -g pm2

# Démarrer avec la configuration
pm2 start ecosystem.config.js
```

### Variables production
Pour la production, créez `server/.env.production` :
```env
NODE_ENV=production
PORT=5000
CLIENT_URL=https://votre-domaine.com
SPOTIFY_REDIRECT_URI=https://votre-domaine.com/auth/callback
# ... autres variables
```

## 📱 Interface

Une fois l'application lancée :
- **Desktop** : Layout 3 colonnes (contrôles, queue, chat)
- **Mobile** : Interface adaptée au tactile
- **Chat** : Communication temps réel entre utilisateurs
- **Queue** : File d'attente partagée
- **Contrôles** : Play/pause, volume, navigation

---
[Suivant : Architecture →](Architecture)