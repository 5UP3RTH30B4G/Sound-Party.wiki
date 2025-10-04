# 🐛 Troubleshooting

Guide de résolution des problèmes courants de Spotify Connect.

## 🔍 Diagnostic rapide

### Script de diagnostic automatique
```bash
#!/bin/bash
# scripts/quick-diagnosis.sh

echo "🔍 Diagnostic rapide Spotify Connect"
echo "==================================="

# 1. Vérification des services
echo "📊 Services:"
echo "- Nginx: $(systemctl is-active nginx 2>/dev/null || echo 'N/A')"
echo "- Application: $(systemctl is-active spotify-connect 2>/dev/null || echo 'N/A')"
echo "- PM2: $(pm2 ping 2>/dev/null || echo 'N/A')"

# 2. Ports
echo ""
echo "🌐 Ports en écoute:"
netstat -tlnp 2>/dev/null | grep -E ":(80|443|3000|5000)" || echo "Aucun port trouvé"

# 3. Processus
echo ""
echo "⚙️ Processus Node.js:"
ps aux | grep -E "(node|npm)" | grep -v grep || echo "Aucun processus Node.js"

# 4. Test connectivité
echo ""
echo "🌍 Tests de connectivité:"
echo "- API locale: $(curl -s -o /dev/null -w "%{http_code}" http://localhost:5000/health || echo 'FAIL')"
echo "- API Spotify: $(curl -s -o /dev/null -w "%{http_code}" https://api.spotify.com/v1/me 2>/dev/null || echo 'FAIL')"

# 5. Logs d'erreur récents
echo ""
echo "📝 Erreurs récentes (5 dernières):"
journalctl -u spotify-connect -n 5 --no-pager | grep -i error || echo "Aucune erreur récente"

echo ""
echo "✅ Diagnostic terminé"
```

## 🚨 Problèmes fréquents

### 1. Application ne démarre pas

**Symptômes :**
- "Error: Cannot find module"
- "Port already in use"
- Process exit immédiatement

**Diagnostic :**
```bash
# Vérifier les dépendances
cd server && npm ls
cd client && npm ls

# Vérifier les ports
sudo netstat -tlnp | grep :5000
sudo netstat -tlnp | grep :3000

# Vérifier les logs
journalctl -u spotify-connect -f
pm2 logs spotify-connect-server
```

**Solutions :**
```bash
# Réinstaller les dépendances
cd server && rm -rf node_modules && npm install
cd client && rm -rf node_modules && npm install

# Changer de port si occupé
export PORT=5001

# Killer le processus occupant le port
sudo fuser -k 5000/tcp
```

---

### 2. Erreurs d'authentification Spotify

**Symptômes :**
- "Invalid client credentials"
- "Redirect URI mismatch"
- "Access token expired"

**Vérifications :**
```bash
# Variables d'environnement
echo $SPOTIFY_CLIENT_ID
echo $SPOTIFY_CLIENT_SECRET
echo $SPOTIFY_REDIRECT_URI

# Configuration Spotify Developer
curl -X POST "https://accounts.spotify.com/api/token" \
     -H "Content-Type: application/x-www-form-urlencoded" \
     -d "grant_type=client_credentials&client_id=$SPOTIFY_CLIENT_ID&client_secret=$SPOTIFY_CLIENT_SECRET"
```

**Solutions :**
1. **Vérifier les credentials sur Spotify Developer Dashboard**
2. **Corriger l'URL de redirection :**
   ```env
   # Développement
   SPOTIFY_REDIRECT_URI=http://localhost:5000/auth/callback
   
   # Production
   SPOTIFY_REDIRECT_URI=https://votre-domaine.com/auth/callback
   ```
3. **Vérifier les scopes requis :**
   ```javascript
   const scopes = [
     'user-read-private',
     'user-read-email',
     'user-read-playback-state',
     'user-modify-playback-state',
     'user-read-currently-playing'
   ];
   ```

---

### 3. Socket.IO ne fonctionne pas

**Symptômes :**
- Chat ne fonctionne pas
- Utilisateurs ne s'affichent pas
- Pas de synchronisation temps réel

**Diagnostic :**
```javascript
// Dans la console du navigateur
localStorage.debug = 'socket.io-client:socket';
// Recharger la page et vérifier les logs
```

**Vérifications serveur :**
```bash
# Vérifier les logs Socket.IO
grep "socket" logs/application.log

# Tester la connexion WebSocket
curl --include \
     --no-buffer \
     --header "Connection: Upgrade" \
     --header "Upgrade: websocket" \
     --header "Sec-WebSocket-Key: SGVsbG8sIHdvcmxkIQ==" \
     --header "Sec-WebSocket-Version: 13" \
     http://localhost:5000/socket.io/
```

**Solutions :**
1. **Vérifier la configuration CORS :**
   ```javascript
   const io = require('socket.io')(server, {
     cors: {
       origin: process.env.CLIENT_URL,
       credentials: true
     }
   });
   ```

2. **Configuration Nginx pour WebSocket :**
   ```nginx
   location /socket.io/ {
       proxy_pass http://localhost:5000/socket.io/;
       proxy_http_version 1.1;
       proxy_set_header Upgrade $http_upgrade;
       proxy_set_header Connection "upgrade";
   }
   ```

---

### 4. Problèmes de lecture Spotify

**Symptômes :**
- "No active device found"
- "Premium required"
- Contrôles ne répondent pas

**Vérifications :**
```javascript
// Test depuis la console navigateur
fetch('/api/spotify/player')
  .then(r => r.json())
  .then(console.log);
```

**Solutions :**
1. **Vérifier qu'un appareil Spotify est actif :**
   - Ouvrir Spotify sur téléphone/ordinateur
   - Lancer une chanson puis mettre en pause
   - L'appareil devient "actif" pour l'API

2. **Compte Premium requis :**
   - L'API Spotify Web Playback nécessite Premium
   - Comptes gratuits = lecture limitée

3. **Gestion des erreurs API :**
   ```javascript
   // Exemple de gestion robuste
   async function playTrack(uri) {
     try {
       await spotifyApi.play({ uris: [uri] });
     } catch (error) {
       if (error.status === 404) {
         alert('Aucun appareil Spotify actif trouvé');
       } else if (error.status === 403) {
         alert('Compte Spotify Premium requis');
       }
     }
   }
   ```

---

### 5. Problèmes de performance

**Symptômes :**
- Application lente
- Timeouts fréquents
- Utilisation mémoire élevée

**Diagnostic :**
```bash
# Mémoire
free -h
ps aux --sort=-%mem | head -10

# CPU
top -p $(pgrep node)

# Connexions réseau
ss -tuln | grep :5000

# Logs de performance
grep "slow" logs/application.log
```

**Solutions :**
1. **Optimiser Node.js :**
   ```bash
   export NODE_OPTIONS="--max-old-space-size=2048"
   export UV_THREADPOOL_SIZE=16
   ```

2. **Activer la compression :**
   ```javascript
   const compression = require('compression');
   app.use(compression());
   ```

3. **Cache Redis :**
   ```javascript
   const redis = require('redis');
   const client = redis.createClient();
   
   // Cache des réponses API Spotify
   app.use('/api/spotify', cacheMiddleware);
   ```

## 🔧 Outils de debug

### Debug mode Node.js
```bash
# Activer les logs debug
DEBUG=* node server/index.js

# Debug spécifique
DEBUG=spotify-connect:* node server/index.js

# Debug avec inspection
node --inspect server/index.js
```

### Monitoring en temps réel
```bash
# Surveiller les logs
tail -f logs/application.log logs/error.log

# Surveiller les processus
watch -n 1 'ps aux | grep node'

# Surveiller la mémoire
watch -n 1 'free -h'

# Surveiller les connexions
watch -n 1 'ss -tuln | grep :5000'
```

### Tests de charge
```bash
# Installer Apache Bench
sudo apt install apache2-utils

# Test de charge simple
ab -n 100 -c 10 http://localhost:5000/health

# Test WebSocket avec wscat
npm install -g wscat
wscat -c ws://localhost:5000/socket.io/?EIO=4&transport=websocket
```

## 🔍 Logs et debugging

### Activer les logs détaillés
```javascript
// server/config/logger.js
const logger = winston.createLogger({
  level: 'debug', // Niveau le plus détaillé
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.prettyPrint()
  )
});
```

### Debugging Spotify API
```javascript
// Middleware pour logger les appels API
app.use('/api/spotify', (req, res, next) => {
  const start = Date.now();
  
  res.on('finish', () => {
    const duration = Date.now() - start;
    logger.debug('Spotify API call', {
      method: req.method,
      url: req.url,
      statusCode: res.statusCode,
      duration,
      headers: req.headers,
      body: req.body
    });
  });
  
  next();
});
```

### Debugging Socket.IO
```javascript
// Côté serveur
io.on('connection', (socket) => {
  logger.debug('Socket connected', {
    id: socket.id,
    userAgent: socket.handshake.headers['user-agent'],
    ip: socket.handshake.address
  });
  
  socket.onAny((eventName, ...args) => {
    logger.debug('Socket event received', {
      event: eventName,
      args,
      socketId: socket.id
    });
  });
});
```

## 🚑 Mode récupération

### Démarrage en mode sécurisé
```bash
#!/bin/bash
# scripts/safe-mode.sh

echo "🚑 Démarrage en mode sécurisé"

# Variables minimales
export NODE_ENV=development
export LOG_LEVEL=debug
export PORT=5000

# Désactiver les features optionnelles
export DISABLE_REDIS=true
export DISABLE_ANALYTICS=true
export DISABLE_WEBHOOKS=true

# Démarrage avec retry
for i in {1..3}; do
    echo "Tentative $i/3"
    if node server/index.js; then
        echo "✅ Démarrage réussi"
        break
    else
        echo "❌ Échec, retry dans 5s..."
        sleep 5
    fi
done
```

### Reset complet
```bash
#!/bin/bash
# scripts/reset-app.sh

echo "🔄 Reset complet de l'application"

# Arrêter tous les services
sudo systemctl stop nginx spotify-connect
pm2 stop all
pm2 delete all

# Nettoyer les processus
sudo fuser -k 3000/tcp 5000/tcp

# Réinstaller les dépendances
rm -rf node_modules server/node_modules client/node_modules
npm install
cd server && npm install && cd ..
cd client && npm install && npm run build && cd ..

# Reconfigurer PM2
pm2 start ecosystem.config.js
pm2 save

# Redémarrer les services
sudo systemctl start nginx

echo "✅ Reset terminé"
```

## 📞 Support et escalade

### Niveau 1 - Auto-diagnostic
1. Exécuter `./scripts/quick-diagnosis.sh`
2. Vérifier les logs récents
3. Tenter un redémarrage simple
4. Vérifier la configuration

### Niveau 2 - Intervention manuelle
1. Analyse approfondie des logs
2. Tests de connectivité spécifiques
3. Vérification des ressources système
4. Démarrage en mode debug

### Niveau 3 - Escalade
1. Collecte complète d'informations
2. Sauvegarde d'urgence
3. Contact support technique
4. Restauration depuis backup

### Collecte d'informations pour support
```bash
#!/bin/bash
# scripts/collect-debug-info.sh

DEBUG_DIR="debug-info-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$DEBUG_DIR"

echo "📋 Collecte des informations de debug..."

# Informations système
uname -a > "$DEBUG_DIR/system.txt"
df -h > "$DEBUG_DIR/disk.txt"
free -h > "$DEBUG_DIR/memory.txt"
ps aux > "$DEBUG_DIR/processes.txt"

# Configuration
cp server/.env "$DEBUG_DIR/" 2>/dev/null || echo "No .env file" > "$DEBUG_DIR/env-missing.txt"
cp ecosystem.config.js "$DEBUG_DIR/" 2>/dev/null || true

# Logs récents
tail -1000 logs/application.log > "$DEBUG_DIR/app.log" 2>/dev/null || true
tail -1000 logs/error.log > "$DEBUG_DIR/error.log" 2>/dev/null || true
journalctl -u spotify-connect -n 1000 > "$DEBUG_DIR/systemd.log" 2>/dev/null || true

# Network
netstat -tlnp > "$DEBUG_DIR/network.txt"
ss -tuln > "$DEBUG_DIR/sockets.txt"

# Services
systemctl status nginx > "$DEBUG_DIR/nginx-status.txt" 2>&1
systemctl status spotify-connect > "$DEBUG_DIR/app-status.txt" 2>&1
pm2 status > "$DEBUG_DIR/pm2-status.txt" 2>&1

# Archive
tar -czf "$DEBUG_DIR.tar.gz" "$DEBUG_DIR"
rm -rf "$DEBUG_DIR"

echo "✅ Informations collectées dans: $DEBUG_DIR.tar.gz"
echo "📧 Envoyez ce fichier au support technique"
```

## 📋 Checklist de troubleshooting

### Vérifications de base
- [ ] Services actifs (nginx, app)
- [ ] Ports libres et en écoute
- [ ] Variables d'environnement configurées
- [ ] Logs sans erreurs critiques
- [ ] Connectivité réseau OK

### Problèmes Spotify
- [ ] Credentials valides
- [ ] Redirect URI correcte
- [ ] Compte Premium (si nécessaire)
- [ ] Appareil Spotify actif
- [ ] Scopes appropriés

### Problèmes techniques
- [ ] Dépendances installées
- [ ] Build client à jour
- [ ] Configuration Nginx/reverse proxy
- [ ] Certificats SSL valides
- [ ] Firewall configuré

### Performance
- [ ] Utilisation mémoire normale
- [ ] CPU usage acceptable
- [ ] Espace disque suffisant
- [ ] Pas de fuite mémoire
- [ ] Cache configuré

---

[← Retour à Maintenance](Maintenance) | [Retour au wiki](Home) | [Suivant : Issues connues →](Issues-connues)