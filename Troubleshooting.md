# ⚠️ Issues connues

Problèmes connus de Spotify Connect et leurs solutions ou contournements.

## 🎵 Limitations API Spotify

### 1. Compte Premium requis
**Problème :** La lecture via l'API Web Playback nécessite un compte Spotify Premium.

**Impact :**
- Comptes gratuits ne peuvent pas contrôler la lecture
- Erreur 403 "Premium required" fréquente
- Fonctionnalités limitées pour les utilisateurs gratuits

**Contournement :**
```javascript
// Détection du type de compte
const checkPremium = async (accessToken) => {
  try {
    const response = await fetch('https://api.spotify.com/v1/me', {
      headers: { 'Authorization': `Bearer ${accessToken}` }
    });
    const user = await response.json();
    return user.product === 'premium';
  } catch (error) {
    return false;
  }
};

// Interface adaptée
if (!isPremium) {
  // Masquer les contrôles de lecture
  // Afficher un message informatif
  showMessage('Compte Spotify Premium requis pour contrôler la lecture');
}
```

**Status :** Limitation Spotify - Pas de solution

---

### 2. Rate Limiting agressif
**Problème :** L'API Spotify limite à 100 requêtes par minute.

**Impact :**
- Erreurs 429 fréquentes avec plusieurs utilisateurs
- Fonctionnalités temporairement indisponibles
- Recherche ralentie

**Solution :**
```javascript
// Implémentation d'un cache Redis
const redis = require('redis');
const client = redis.createClient();

const cacheSpotifyCall = async (key, apiCall, ttl = 300) => {
  // Vérifier le cache
  const cached = await client.get(key);
  if (cached) {
    return JSON.parse(cached);
  }
  
  // Appel API avec retry
  let result;
  let retries = 3;
  
  while (retries > 0) {
    try {
      result = await apiCall();
      break;
    } catch (error) {
      if (error.status === 429) {
        const retryAfter = error.headers['retry-after'] || 60;
        await new Promise(resolve => setTimeout(resolve, retryAfter * 1000));
        retries--;
      } else {
        throw error;
      }
    }
  }
  
  // Mettre en cache
  await client.setex(key, ttl, JSON.stringify(result));
  return result;
};
```

**Status :** Solution implémentée

---

### 3. "No active device" fréquent
**Problème :** L'API ne trouve pas d'appareil Spotify actif.

**Impact :**
- Impossible de contrôler la lecture
- Erreur frustrante pour les utilisateurs
- Nécessite intervention manuelle

**Solution :**
```javascript
// Auto-détection et activation d'appareil
const findOrCreateDevice = async () => {
  try {
    // Lister les appareils
    const devices = await spotifyApi.getMyDevices();
    
    // Chercher un appareil actif
    let activeDevice = devices.body.devices.find(d => d.is_active);
    
    if (!activeDevice) {
      // Essayer d'activer le premier appareil disponible
      const availableDevice = devices.body.devices[0];
      if (availableDevice) {
        await spotifyApi.transferMyPlayback([availableDevice.id]);
        activeDevice = availableDevice;
      }
    }
    
    return activeDevice;
  } catch (error) {
    // Suggérer à l'utilisateur d'ouvrir Spotify
    showDeviceInstructions();
    return null;
  }
};

const showDeviceInstructions = () => {
  const modal = document.createElement('div');
  modal.innerHTML = `
    <div class="device-instructions">
      <h3>Aucun appareil Spotify trouvé</h3>
      <p>Pour utiliser les contrôles :</p>
      <ol>
        <li>Ouvrez Spotify sur votre téléphone ou ordinateur</li>
        <li>Lancez n'importe quelle chanson</li>
        <li>Mettez en pause (l'appareil reste "actif")</li>
        <li>Revenez ici et réessayez</li>
      </ol>
      <button onclick="location.reload()">Réessayer</button>
    </div>
  `;
  document.body.appendChild(modal);
};
```

**Status :** Solution partielle - Dépend du comportement utilisateur

---

## 🌐 Problèmes navigateur

### 4. Safari et autoplay
**Problème :** Safari bloque l'autoplay, affectant l'expérience utilisateur.

**Impact :**
- Lecture ne démarre pas automatiquement
- Nécessite interaction utilisateur
- UX dégradée sur iOS/macOS

**Contournement :**
```javascript
// Détection Safari
const isSafari = /^((?!chrome|android).)*safari/i.test(navigator.userAgent);

if (isSafari) {
  // Demander interaction utilisateur avant lecture
  const playWithUserInteraction = async () => {
    const userConfirmed = confirm('Lancer la lecture ?');
    if (userConfirmed) {
      await spotifyApi.play();
    }
  };
  
  // Afficher un bouton play explicite
  showExplicitPlayButton();
}
```

**Status :** Contournement en place

---

### 5. WebSocket sur réseaux d'entreprise
**Problème :** Certains firewalls bloquent les WebSockets.

**Impact :**
- Socket.IO ne fonctionne pas
- Pas de chat temps réel
- Pas de synchronisation utilisateurs

**Solution :**
```javascript
// Fallback automatique vers polling
const socket = io(serverUrl, {
  transports: ['websocket', 'polling'], // Essaie WebSocket puis polling
  upgrade: true,
  rememberUpgrade: true,
  timeout: 5000
});

// Détection de problèmes de connectivité
socket.on('connect_error', (error) => {
  console.warn('WebSocket failed, falling back to polling:', error);
  
  // Forcer le polling
  socket.io.opts.transports = ['polling'];
  socket.connect();
});
```

**Status :** Solution implémentée

---

## 🖥️ Problèmes serveur

### 6. Mémoire qui augmente progressivement
**Problème :** Fuite mémoire lente due aux listeners Socket.IO.

**Impact :**
- Utilisation mémoire croissante
- Performance dégradée
- Redémarrages fréquents nécessaires

**Solution :**
```javascript
// Nettoyage approprié des listeners
io.on('connection', (socket) => {
  const userId = socket.handshake.query.userId;
  
  // Nettoyer les anciens listeners pour cet utilisateur
  const existingSockets = getUserSockets(userId);
  existingSockets.forEach(oldSocket => {
    oldSocket.removeAllListeners();
    oldSocket.disconnect();
  });
  
  // Enregistrer le nouveau socket
  registerUserSocket(userId, socket);
  
  socket.on('disconnect', () => {
    // Nettoyer à la déconnexion
    unregisterUserSocket(userId, socket);
    socket.removeAllListeners();
  });
});

// Monitoring mémoire
setInterval(() => {
  const memUsage = process.memoryUsage();
  const memMB = memUsage.heapUsed / 1024 / 1024;
  
  if (memMB > 512) { // Alerte si > 512MB
    logger.warn('High memory usage', { memoryMB: memMB });
    
    if (memMB > 1024) { // Redémarrage si > 1GB
      logger.error('Memory limit reached, restarting');
      process.exit(1); // PM2 va redémarrer
    }
  }
}, 60000);
```

**Status :** Solution implémentée

---

### 7. Sessions perdues après redémarrage
**Problème :** Les sessions utilisateur sont perdues au redémarrage du serveur.

**Impact :**
- Utilisateurs déconnectés
- Perte de l'état de l'application
- Re-authentification nécessaire

**Solution :**
```javascript
// Persistance des sessions avec Redis
const session = require('express-session');
const RedisStore = require('connect-redis')(session);
const redis = require('redis');

const redisClient = redis.createClient();

app.use(session({
  store: new RedisStore({ client: redisClient }),
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: {
    secure: process.env.NODE_ENV === 'production',
    maxAge: 24 * 60 * 60 * 1000 // 24h
  }
}));

// Sauvegarde de l'état application
const saveAppState = () => {
  const state = {
    connectedUsers: Array.from(connectedUsers.values()),
    currentTrack,
    queue,
    timestamp: Date.now()
  };
  
  redisClient.set('app:state', JSON.stringify(state));
};

// Restauration au démarrage
const restoreAppState = async () => {
  try {
    const state = await redisClient.get('app:state');
    if (state) {
      const parsed = JSON.parse(state);
      
      // Vérifier que l'état n'est pas trop ancien (max 1h)
      if (Date.now() - parsed.timestamp < 3600000) {
        currentTrack = parsed.currentTrack;
        queue = parsed.queue;
        logger.info('App state restored');
      }
    }
  } catch (error) {
    logger.warn('Failed to restore app state', error);
  }
};
```

**Status :** Solution implémentée

---

## 📱 Problèmes mobile

### 8. Interface mobile dégradée
**Problème :** Certains éléments ne s'affichent pas correctement sur mobile.

**Impact :**
- UX mobile dégradée
- Contrôles difficiles d'accès
- Performance ralentie

**Solution :**
```css
/* Responsive design amélioré */
@media (max-width: 768px) {
  .player-controls {
    flex-direction: column;
    gap: 10px;
  }
  
  .search-component {
    width: 100%;
    font-size: 16px; /* Évite le zoom sur iOS */
  }
  
  .queue-component {
    height: 50vh;
    overflow-y: auto;
  }
}

/* Touch targets plus grands */
.mobile-button {
  min-height: 44px;
  min-width: 44px;
  touch-action: manipulation;
}
```

```javascript
// Détection mobile et adaptations
const isMobile = /Android|iPhone|iPad|iPod|BlackBerry|IEMobile|Opera Mini/i.test(navigator.userAgent);

if (isMobile) {
  // Désactiver certaines animations coûteuses
  document.body.classList.add('mobile-optimized');
  
  // Gestion différente des événements tactiles
  setupTouchHandlers();
}
```

**Status :** Solution partielle - Améliorations continues

---

### 9. Problèmes de cache navigateur
**Problème :** Ancienne version cachée après mise à jour.

**Impact :**
- Utilisateurs voient l'ancienne version
- Fonctionnalités manquantes
- Erreurs JavaScript

**Solution :**
```javascript
// Service Worker pour gestion du cache
// public/sw.js
const CACHE_NAME = 'spotify-connect-v1.2.0';
const urlsToCache = [
  '/',
  '/static/js/bundle.js',
  '/static/css/main.css'
];

self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME)
      .then((cache) => cache.addAll(urlsToCache))
  );
});

self.addEventListener('activate', (event) => {
  event.waitUntil(
    caches.keys().then((cacheNames) => {
      return Promise.all(
        cacheNames.map((cacheName) => {
          if (cacheName !== CACHE_NAME) {
            return caches.delete(cacheName);
          }
        })
      );
    })
  );
});
```

```html
<!-- Forcer le rechargement avec version -->
<script>
  const APP_VERSION = '1.2.0';
  const savedVersion = localStorage.getItem('app-version');
  
  if (savedVersion !== APP_VERSION) {
    localStorage.setItem('app-version', APP_VERSION);
    if (savedVersion) {
      // Force reload sans cache
      location.reload(true);
    }
  }
</script>
```

**Status :** Solution implémentée

---

## 🔧 Problèmes de déploiement

### 10. Variables d'environnement manquantes en production
**Problème :** Variables non chargées correctement en production.

**Impact :**
- Application ne démarre pas
- Erreurs de configuration
- Fonctionnalités cassées

**Solution :**
```javascript
// Validation stricte au démarrage
const requiredEnvVars = [
  'SPOTIFY_CLIENT_ID',
  'SPOTIFY_CLIENT_SECRET',
  'SESSION_SECRET',
  'CLIENT_URL'
];

const validateEnvironment = () => {
  const missing = requiredEnvVars.filter(varName => !process.env[varName]);
  
  if (missing.length > 0) {
    console.error('❌ Variables d\'environnement manquantes:');
    missing.forEach(varName => {
      console.error(`   - ${varName}`);
    });
    console.error('\n💡 Vérifiez votre fichier .env ou les variables système');
    process.exit(1);
  }
  
  console.log('✅ Variables d\'environnement validées');
};

// Valider avant de démarrer le serveur
validateEnvironment();
```

**Status :** Solution implémentée

---

## 📊 Monitoring des issues

### Script de surveillance automatique
```bash
#!/bin/bash
# scripts/monitor-known-issues.sh

echo "🔍 Surveillance des issues connues - $(date)"

# 1. Vérifier l'utilisation mémoire
MEM_USAGE=$(ps -p $(pgrep node) -o %mem --no-headers | head -1)
if (( $(echo "$MEM_USAGE > 80" | bc -l) )); then
    echo "⚠️  Issue #6: Mémoire élevée détectée ($MEM_USAGE%)"
fi

# 2. Vérifier les erreurs rate limiting
RATE_LIMIT_ERRORS=$(grep -c "429" logs/error.log)
if [ $RATE_LIMIT_ERRORS -gt 10 ]; then
    echo "⚠️  Issue #2: Rate limiting fréquent ($RATE_LIMIT_ERRORS erreurs)"
fi

# 3. Vérifier les erreurs "No active device"
NO_DEVICE_ERRORS=$(grep -c "No active device" logs/error.log)
if [ $NO_DEVICE_ERRORS -gt 5 ]; then
    echo "⚠️  Issue #3: Problèmes d'appareils fréquents ($NO_DEVICE_ERRORS erreurs)"
fi

# 4. Vérifier les déconnexions WebSocket
WS_ERRORS=$(grep -c "WebSocket.*error" logs/error.log)
if [ $WS_ERRORS -gt 3 ]; then
    echo "⚠️  Issue #5: Problèmes WebSocket détectés ($WS_ERRORS erreurs)"
fi

echo "✅ Surveillance terminée"
```

## 🔄 Workarounds temporaires

### Configuration de fallback
```javascript
// config/fallbacks.js
const fallbackConfig = {
  // Si Redis indisponible
  session: {
    useMemoryStore: true,
    maxSessions: 100
  },
  
  // Si Spotify API rate limited
  spotify: {
    enableCache: true,
    cacheTTL: 300,
    retryAttempts: 3
  },
  
  // Si WebSocket échoue
  realtime: {
    fallbackToPolling: true,
    pollingInterval: 2000
  }
};

module.exports = fallbackConfig;
```

## 📋 Issue tracking

| Issue | Sévérité | Status | Contournement | ETA Fix |
|-------|----------|--------|---------------|----------|
| #1 Premium requis | Haute | Bloqué | Interface adaptée | N/A |
| #2 Rate limiting | Moyenne | Résolu | Cache Redis | ✅ |
| #3 No active device | Haute | Partiel | Auto-détection | Q1 2024 |
| #4 Safari autoplay | Faible | Résolu | Bouton explicite | ✅ |
| #5 WebSocket firewall | Moyenne | Résolu | Fallback polling | ✅ |
| #6 Fuite mémoire | Haute | Résolu | Monitoring + cleanup | ✅ |
| #7 Sessions perdues | Moyenne | Résolu | Redis persistence | ✅ |
| #8 Mobile UX | Faible | En cours | Responsive fixes | Q2 2024 |
| #9 Cache navigateur | Faible | Résolu | Service Worker | ✅ |
| #10 Variables env | Haute | Résolu | Validation startup | ✅ |

---

[← Retour à Troubleshooting](Troubleshooting) | [Retour au wiki](Home) | [Suivant : Multi-utilisateurs →](Multi-utilisateurs)