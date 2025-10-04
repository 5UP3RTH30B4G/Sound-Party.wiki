# 🏗️ Architecture

Documentation technique de Spotify Connect.

## 📁 Structure du projet

```
spotify-connect/
├── client/                    # Frontend React
│   ├── src/
│   │   ├── components/       # Composants React
│   │   ├── contexts/         # AuthContext, SocketContext
│   │   └── hooks/           # Hooks personnalisés
│   └── build/               # Build de production
├── server/                   # Backend Node.js
│   ├── routes/              # API routes (auth.js, spotify.js)
│   ├── socket/              # socketHandler.js
│   ├── utils/               # sessionManager.js
│   └── ssl/                 # Certificats HTTPS
└── ecosystem.config.js       # Configuration PM2
```

## 🧩 Composants Frontend

### Composants principaux
| Composant | Fonction |
|-----------|----------|
| `MainApp.js` | Application principale, layout |
| `LoginPage.js` | Authentification Spotify |
| `PlayerControls.js` | Contrôles lecture (play/pause/volume) |
| `SearchComponent.js` | Recherche musique |
| `QueueComponent.js` | File d'attente partagée |
| `ChatComponent.js` | Chat temps réel |
| `ConnectedUsers.js` | Liste utilisateurs connectés |

### Versions mobiles
Chaque composant a sa version mobile optimisée :
- `PlayerControls.mobile.js`
- `SearchComponent.mobile.js`
- `QueueComponent.mobile.js`
- `ChatComponent.mobile.js`

### Contextes React
```javascript
// AuthContext - Gestion authentification
const { user, authenticated, login, logout } = useAuth();

// SocketContext - Communication temps réel  
const { socket, connectedUsers, playbackState, messages } = useSocket();
```

## 🛣️ Backend API

### Routes d'authentification
```javascript
GET  /auth/login          // Redirection OAuth Spotify
GET  /auth/callback       // Callback OAuth
POST /auth/refresh        // Renouveler token
POST /auth/logout         // Déconnexion
GET  /auth/status         // Vérifier statut
```

### Routes Spotify API
```javascript
GET  /api/spotify/playback-state    // État lecture
PUT  /api/spotify/play              // Démarrer lecture
PUT  /api/spotify/pause             // Pause
POST /api/spotify/next              // Suivant
POST /api/spotify/previous          // Précédent
PUT  /api/spotify/volume            // Volume
GET  /api/spotify/search            // Recherche
```

## 🔌 Communication temps réel

### Socket.IO Events
| Événement | Direction | Description |
|-----------|-----------|-------------|
| `connection` | Auto | Connexion client |
| `user_connected` | Client → Serveur | Utilisateur s'identifie |
| `user_disconnected` | Serveur → Clients | Notification déconnexion |
| `chat_message` | Bidirectionnel | Messages chat |
| `playback_state_update` | Serveur → Clients | Synchronisation lecture |

### Implémentation Socket
```javascript
// Côté serveur
io.on('connection', (socket) => {
  socket.on('user_connected', (userData) => {
    // Stocker utilisateur
    connectedUsers.set(socket.id, userData);
    // Notifier autres clients
    socket.broadcast.emit('user_connected', userData);
  });
  
  socket.on('chat_message', (messageData) => {
    // Diffuser message à tous
    io.emit('chat_message', {
      user: socket.userData?.display_name,
      message: messageData.message,
      timestamp: Date.now()
    });
  });
});
```

## 🔐 Authentification et sécurité

### OAuth 2.0 Spotify
```
1. Client → GET /auth/login
2. Redirection → Spotify OAuth
3. Utilisateur autorise l'application  
4. Spotify → GET /auth/callback + code
5. Serveur échange code contre tokens
6. Session créée avec cookies sécurisés
```

### Sessions
```javascript
// sessionManager.js - Stockage en mémoire
class SessionManager {
  constructor() {
    this.sessions = new Map();
  }
  
  createSession(sessionId, userData) {
    this.sessions.set(sessionId, {
      ...userData,
      createdAt: new Date(),
      lastAccess: new Date()
    });
  }
}
```

### Sécurité HTTPS
```javascript
// Configuration SSL
const httpsOptions = {
  key: fs.readFileSync('./ssl/privkey.pem'),
  cert: fs.readFileSync('./ssl/fullchain.pem')
};
const server = https.createServer(httpsOptions, app);
```

## 💬 Chat temps réel

### Fonctionnalités
- Messages texte instantanés
- Avatars utilisateurs Spotify
- Timestamps des messages
- Auto-scroll vers nouveaux messages

### Implémentation
```javascript
// Envoi message
const sendMessage = (text) => {
  socket.emit('chat_message', { message: text });
};

// Réception messages
socket.on('chat_message', (message) => {
  setMessages(prev => [...prev, message]);
});
```

## 🎵 File d'attente collaborative

### Fonctionnalités
- Affichage queue partagée
- Suppression de morceaux
- Lecture directe d'un morceau
- Informations pistes (titre, artiste, durée)

### Structure d'un morceau
```javascript
{
  id: "spotify_track_id",
  name: "Titre",
  artists: [{ name: "Artiste" }],
  album: { name: "Album", images: [...] },
  duration_ms: 180000,
  uri: "spotify:track:xxx"
}
```

## 👥 Multi-utilisateurs

### Gestion des sessions
- Connexion simultanée de plusieurs utilisateurs
- Sessions individuelles via cookies
- Partage d'état en temps réel via Socket.IO
- Liste des utilisateurs connectés

### Synchronisation
```javascript
// État global partagé
let currentPlaybackState = {
  isPlaying: false,
  currentTrack: null,
  queue: [],
  controller: null
};

// Diffusion mises à jour
io.emit('playback_state_update', currentPlaybackState);
```

## 🎨 Interface utilisateur

### Material-UI
- Composants Material-UI v5
- Thème sombre par défaut
- Couleurs Spotify (#1db954)
- Layout responsive Grid

### Responsive Design
```javascript
// Layout desktop (3 colonnes)
<Grid container spacing={2}>
  <Grid item xs={12} md={4}>PlayerControls + Search</Grid>
  <Grid item xs={12} md={4}>Queue</Grid>  
  <Grid item xs={12} md={4}>Users + Chat</Grid>
</Grid>

// Layout mobile (vertical)
- Interface adaptée tactile
- Navigation par onglets
- Boutons plus grands
```

## 🚀 Technologies

### Frontend Stack
- **React** 18 - Framework UI
- **Material-UI** 5 - Composants et thème
- **Socket.IO Client** - Communication temps réel
- **Axios** - Requêtes HTTP avec credentials

### Backend Stack  
- **Node.js** - Runtime JavaScript
- **Express** - Framework web
- **Socket.IO** - WebSocket bidirectionnel
- **Axios** - Requêtes vers Spotify API

### Infrastructure
- **HTTPS** - Sécurité transport (Let's Encrypt)
- **PM2** - Gestionnaire de processus
- **Nginx** - Proxy inverse (production)

### APIs externes
- **Spotify Web API** - Contrôle musique et données utilisateur
- **OAuth 2.0** - Authentification sécurisée

## 📊 Flux de données

### Authentification
```
LoginPage → window.location.href = '/auth/login'
→ OAuth Spotify → Callback → Session → MainApp
```

### Contrôle lecture
```
PlayerControls → axios.put('/api/spotify/play')
→ Spotify API → Réponse → Interface mise à jour
```

### Chat
```
ChatComponent → socket.emit('chat_message')
→ Serveur → io.emit() → Tous les clients
```

## ⚡ Performance

### Limitations
- **Sessions en mémoire** - Perdues au redémarrage
- **Rate limiting Spotify** - ~100 req/min
- **Stockage temporaire** - Pas de persistance

### Améliorations possibles
- Redis pour sessions persistantes
- Cache pour requêtes API
- Base de données pour historique
- Load balancing

---
[← Installation](Installation) | [Suivant : Déploiement →](Deploiement)