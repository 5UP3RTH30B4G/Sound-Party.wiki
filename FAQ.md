# ❓ FAQ & Support

Questions fréquentes et résolution de problèmes.

## 🔧 Installation et configuration

### Q: L'application ne démarre pas, que faire ?

**Vérifications de base :**
```bash
# 1. Vérifier Node.js installé
node --version  # Doit afficher v18+

# 2. Vérifier les dépendances
npm install
cd client && npm install && cd ..

# 3. Vérifier les variables d'environnement
cat .env  # Doit contenir au minimum SPOTIFY_CLIENT_ID, SPOTIFY_CLIENT_SECRET

# 4. Tester le démarrage
npm start
```

**Messages d'erreur courants :**
- `Module not found` → Exécuter `npm install`
- `Port already in use` → Changer PORT dans .env ou arrêter l'autre processus
- `Cannot read property of undefined` → Vérifier .env

### Q: Comment obtenir les clés Spotify ?

1. Aller sur [Spotify Developer Dashboard](https://developer.spotify.com/dashboard)
2. Se connecter avec son compte Spotify
3. Cliquer "Create App"
4. Remplir les informations :
   - **App name** : Spotify Connect
   - **App description** : Application de contrôle collaboratif
   - **Redirect URI** : `http://localhost:3001/auth/callback` (dev) ou `https://votre-domaine.com/auth/callback` (prod)
5. Récupérer Client ID et Client Secret

### Q: L'authentification Spotify échoue

**Causes possibles :**
- URI de redirection incorrecte dans .env
- Client ID/Secret invalides
- Application Spotify en mode "Development" (limité à 25 utilisateurs)

**Solution :**
```env
# Vérifier .env
SPOTIFY_REDIRECT_URI=http://localhost:3001/auth/callback
# Doit correspondre EXACTEMENT à la config Spotify Dashboard
```

## 🚀 Utilisation

### Q: Pourquoi je ne peux pas contrôler la musique ?

**Prérequis Spotify :**
- Compte Spotify Premium obligatoire
- Application Spotify ouverte sur un appareil
- Appareil actif sélectionné dans Spotify

**Vérifications :**
1. Ouvrir Spotify sur téléphone/ordinateur
2. Lancer une musique pour activer l'appareil
3. Dans l'app web, les contrôles devraient fonctionner

### Q: Les autres utilisateurs ne voient pas mes actions

**Problème Socket.IO :**
```bash
# Vérifier les logs serveur
npm start
# Chercher dans les logs : "user connected" quand quelqu'un se connecte
```

**Solutions :**
- Actualiser la page
- Vérifier la connexion internet
- En production : vérifier config proxy Nginx

### Q: Le chat ne fonctionne pas

**Vérifications :**
1. Socket.IO connecté ? (voir console navigateur F12)
2. Erreurs JavaScript ? (onglet Console)
3. Serveur répond ? (onglet Network, chercher socket.io)

**Debug console navigateur :**
```javascript
// Dans la console (F12)
window.socket.connected  // Doit retourner true
```

## 🖥️ Développement

### Q: Comment lancer en mode développement ?

```bash
# Terminal 1 - Serveur backend
npm run dev

# Terminal 2 - Client React (dans un autre terminal)
cd client
npm start
```

L'app sera accessible sur :
- Frontend : http://localhost:3000  
- Backend : http://localhost:3001

### Q: Comment ajouter une nouvelle fonctionnalité ?

**Structure recommandée :**

1. **Côté serveur** (`server/`) :
   - Ajouter route dans `routes/spotify.js`
   - Modifier Socket events dans `socket/socketHandler.js`

2. **Côté client** (`client/src/`) :
   - Créer composant dans `components/`
   - Ajouter au contexte si global (`contexts/`)

**Exemple : ajouter fonction "suivant" :**
```javascript
// server/routes/spotify.js
router.post('/next', async (req, res) => {
  // Logique pour passer au morceau suivant
});

// client/src/components/PlayerControls.js
const nextTrack = () => {
  axios.post('/api/spotify/next');
};
```

## 🌐 Déploiement

### Q: L'application ne fonctionne pas en HTTPS

**Problèmes courants :**
- Certificat SSL expiré
- Configuration Nginx incorrecte  
- Cookies non sécurisés

**Vérifications :**
```bash
# 1. Certificat valide
sudo certbot certificates

# 2. Config Nginx
sudo nginx -t

# 3. Variables d'environnement
SECURE_COOKIES=true
CLIENT_URL=https://votre-domaine.com
```

### Q: PM2 redémarre constamment l'application

**Causes :**
- Erreur au démarrage (crash immédiat)
- Problème mémoire/CPU
- Variables d'environnement manquantes

**Debug :**
```bash
# Logs détaillés
pm2 logs spotify-connect --lines 100

# Monitoring ressources
pm2 monit

# Redémarrage manuel pour debug
pm2 stop spotify-connect
node server/index.js  # Démarrage direct pour voir erreurs
```

### Q: Les utilisateurs sont déconnectés aléatoirement

**Causes probables :**
- Sessions en mémoire perdues au redémarrage
- Timeout Socket.IO
- Problème réseau/proxy

**Configuration recommandée :**
```javascript
// Dans server/index.js, augmenter timeout Socket.IO
const io = new Server(server, {
  pingTimeout: 60000,
  pingInterval: 25000,
  cors: {
    origin: process.env.CLIENT_URL,
    credentials: true
  }
});
```

## 🐛 Erreurs spécifiques

### Q: "Cannot GET /" en production

**Problème :** Frontend React non servi correctement

**Solution Nginx :**
```nginx
# Dans /etc/nginx/sites-available/spotify-connect
location / {
    try_files $uri $uri/ @fallback;
}

location @fallback {
    proxy_pass http://localhost:3001;
    # ... autres directives proxy
}
```

### Q: "Invalid redirect URI" Spotify

**Solution :**
1. Vérifier Spotify Dashboard → App Settings → Redirect URIs
2. S'assurer que l'URI dans .env correspond exactement
3. Respecter http vs https

### Q: Chat messages en double

**Cause :** Multiple connexions Socket.IO du même utilisateur

**Solution :**
```javascript
// Côté client, s'assurer d'une seule connexion
useEffect(() => {
  if (!socket) return;
  
  socket.on('chat_message', handleMessage);
  
  return () => socket.off('chat_message', handleMessage);
}, [socket]);
```

## 📱 Mobile et responsive

### Q: L'interface mobile est cassée

**Vérifications :**
1. Viewport meta tag présent dans `public/index.html`
2. Composants mobiles utilisés (`.mobile.js`)
3. CSS responsive (Material-UI Grid)

**Debug mobile :**
- Chrome DevTools → Toggle device toolbar
- Tester sur vraie device
- Vérifier console erreurs

### Q: Touch events ne marchent pas

**Solution :**
```javascript
// Ajouter dans composants mobiles
const handleTouch = (e) => {
  e.preventDefault();
  // Logic
};

<Button onTouchEnd={handleTouch} onClick={handleClick}>
```

## 🔒 Sécurité

### Q: Comment sécuriser davantage l'application ?

**Mesures recommandées :**

1. **Variables d'environnement :**
```env
SESSION_SECRET=chaine-vraiment-aleatoire-et-longue-256bits
SECURE_COOKIES=true
```

2. **Headers sécurité Nginx :**
```nginx
add_header X-Frame-Options DENY;
add_header X-Content-Type-Options nosniff;
add_header X-XSS-Protection "1; mode=block";
add_header Strict-Transport-Security "max-age=63072000; includeSubdomains; preload";
```

3. **Rate limiting :**
```nginx
limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;
limit_req zone=api burst=20 nodelay;
```

## 📊 Performance

### Q: L'application est lente

**Optimisations possibles :**

1. **Frontend :**
   - Build production : `npm run build`
   - Lazy loading composants
   - Memo pour composants coûteux

2. **Backend :**
   - Cache réponses Spotify API
   - Compression gzip Nginx
   - Optimiser requêtes Socket.IO

3. **Infrastructure :**
   - CDN pour assets statiques
   - Redis pour sessions
   - Load balancer si multiple instances

### Q: Trop de requêtes vers Spotify API

**Rate limits Spotify :**
- Web API : ~100 req/min
- Playback : ~1 req/sec

**Solutions :**
```javascript
// Cache state local côté client
const [playbackState, setPlaybackState] = useState(null);

// Polling intelligent
useEffect(() => {
  const interval = setInterval(async () => {
    if (document.hasFocus()) {  // Seulement si tab active
      const state = await fetchPlaybackState();
      setPlaybackState(state);
    }
  }, 5000);  // Toutes les 5s max
  
  return () => clearInterval(interval);
}, []);
```

## 🛠️ Maintenance

### Q: Comment mettre à jour l'application ?

**Procédure sécurisée :**
```bash
# 1. Backup
pm2 stop spotify-connect
cp -r /var/www/spotify-connect /var/www/backup-$(date +%Y%m%d)

# 2. Update
cd /var/www/spotify-connect
git pull origin main
npm install
cd client && npm install && npm run build && cd ..

# 3. Restart
pm2 start spotify-connect
pm2 save
```

### Q: Nettoyage logs et maintenance

**Rotation logs automatique :**
```bash
# Créer /etc/logrotate.d/spotify-connect
/var/log/spotify-connect/*.log {
    daily
    missingok
    rotate 30
    compress
    notifempty
    postrotate
        pm2 reloadLogs
    endscript
}
```

**Monitoring disque :**
```bash
# Vérifier espace
df -h

# Nettoyer logs PM2 anciens
pm2 flush
```

## 📞 Support

### Obtenir de l'aide

**Logs à fournir :**
```bash
# Logs serveur
pm2 logs spotify-connect --lines 50

# Logs Nginx si déploiement
sudo tail -50 /var/log/nginx/error.log

# Version environnement
node --version
npm --version
pm2 --version
```

**Informations système :**
- OS et version
- Configuration serveur (RAM, CPU)
- URL de l'application
- Description du problème avec étapes pour reproduire

**Ressources utiles :**
- [Documentation Spotify Web API](https://developer.spotify.com/documentation/web-api/)
- [React Documentation](https://reactjs.org/docs/)
- [Material-UI Components](https://mui.com/components/)
- [Socket.IO Documentation](https://socket.io/docs/)

---
[← Déploiement](Deploiement) | [🏠 Accueil](Home)