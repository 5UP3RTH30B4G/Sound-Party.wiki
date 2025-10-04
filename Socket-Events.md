# ⚡ Socket Events

Documentation complète des événements temps réel avec Socket.IO dans Spotify Connect.

## 🔌 Connexion Socket.IO

### Configuration client
```javascript
import { io } from 'socket.io-client';

const socket = io(process.env.REACT_APP_SOCKET_URL, {
  transports: ['websocket', 'polling'],
  autoConnect: true,
  reconnection: true,
  reconnectionAttempts: 5,
  reconnectionDelay: 1000
});
```

### Authentification Socket
```javascript
// Authentifier le socket avec le token Spotify
socket.emit('authenticate', {
  token: accessToken,
  user: userInfo
});

// Écouter la confirmation d'authentification
socket.on('authenticated', (data) => {
  console.log('Socket authentifié:', data);
});
```

## 👤 Événements utilisateur

### `user:connect`
**Direction :** Client → Serveur  
**Description :** Signale qu'un utilisateur se connecte

**Payload envoyé :**
```javascript
socket.emit('user:connect', {
  user: {
    id: 'spotify_user_id',
    display_name: 'Nom utilisateur',
    images: [...]
  },
  token: 'access_token'
});
```

**Réponse serveur :**
```javascript
socket.on('user:connected', {
  success: true,
  user_id: 'spotify_user_id',
  session_id: 'session_123'
});
```

---

### `user:disconnect`
**Direction :** Client → Serveur  
**Description :** Signale qu'un utilisateur se déconnecte

**Payload envoyé :**
```javascript
socket.emit('user:disconnect', {
  user_id: 'spotify_user_id'
});
```

---

### `users:list`
**Direction :** Serveur → Tous les clients  
**Description :** Diffuse la liste des utilisateurs connectés

**Payload reçu :**
```javascript
socket.on('users:list', {
  users: [
    {
      id: 'user_1',
      display_name: 'Alice',
      images: [...],
      connected_at: '2023-10-01T12:00:00Z',
      is_host: false
    },
    {
      id: 'user_2',
      display_name: 'Bob',
      images: [...],
      connected_at: '2023-10-01T12:05:00Z',
      is_host: true
    }
  ],
  total: 2
});
```

---

### `user:joined`
**Direction :** Serveur → Tous les clients  
**Description :** Notifie qu'un nouvel utilisateur a rejoint

**Payload reçu :**
```javascript
socket.on('user:joined', {
  user: {
    id: 'user_3',
    display_name: 'Charlie',
    images: [...],
    connected_at: '2023-10-01T12:10:00Z'
  },
  total_users: 3
});
```

---

### `user:left`
**Direction :** Serveur → Tous les clients  
**Description :** Notifie qu'un utilisateur a quitté

**Payload reçu :**
```javascript
socket.on('user:left', {
  user_id: 'user_3',
  display_name: 'Charlie',
  total_users: 2
});
```

## 🎵 Événements lecture

### `player:state`
**Direction :** Client → Serveur  
**Description :** Met à jour l'état de lecture

**Payload envoyé :**
```javascript
socket.emit('player:state', {
  is_playing: true,
  track: {
    id: '4iV5W9uYEdYUVa79Axb7Rh',
    name: 'One More Time',
    artists: ['Daft Punk'],
    album: 'Discovery',
    duration_ms: 320000,
    images: [...]
  },
  progress_ms: 45000,
  device: {
    id: 'device_id',
    name: 'Mon iPhone',
    type: 'Smartphone'
  },
  shuffle: false,
  repeat: 'off',
  volume: 80
});
```

---

### `player:updated`
**Direction :** Serveur → Tous les clients  
**Description :** Diffuse les changements d'état de lecture

**Payload reçu :**
```javascript
socket.on('player:updated', {
  is_playing: false,
  track: {
    id: '4iV5W9uYEdYUVa79Axb7Rh',
    name: 'One More Time',
    artists: ['Daft Punk'],
    duration_ms: 320000
  },
  progress_ms: 125000,
  updated_by: 'user_2',
  timestamp: '2023-10-01T12:15:00Z'
});
```

---

### `player:play`
**Direction :** Client → Serveur  
**Description :** Demande de lecture

**Payload envoyé :**
```javascript
socket.emit('player:play', {
  track_uri: 'spotify:track:4iV5W9uYEdYUVa79Axb7Rh',
  position_ms: 0
});
```

---

### `player:pause`
**Direction :** Client → Serveur  
**Description :** Demande de pause

**Payload envoyé :**
```javascript
socket.emit('player:pause');
```

---

### `player:next`
**Direction :** Client → Serveur  
**Description :** Chanson suivante

**Payload envoyé :**
```javascript
socket.emit('player:next');
```

---

### `player:previous`
**Direction :** Client → Serveur  
**Description :** Chanson précédente

**Payload envoyé :**
```javascript
socket.emit('player:previous');
```

---

### `player:seek`
**Direction :** Client → Serveur  
**Description :** Navigation dans la chanson

**Payload envoyé :**
```javascript
socket.emit('player:seek', {
  position_ms: 60000
});
```

---

### `player:volume`
**Direction :** Client → Serveur  
**Description :** Changement de volume

**Payload envoyé :**
```javascript
socket.emit('player:volume', {
  volume_percent: 75
});
```

## 📋 Événements file d'attente

### `queue:add`
**Direction :** Client → Serveur  
**Description :** Ajouter une chanson à la file d'attente

**Payload envoyé :**
```javascript
socket.emit('queue:add', {
  track: {
    id: '4iV5W9uYEdYUVa79Axb7Rh',
    uri: 'spotify:track:4iV5W9uYEdYUVa79Axb7Rh',
    name: 'One More Time',
    artists: ['Daft Punk'],
    album: 'Discovery',
    duration_ms: 320000,
    images: [...]
  },
  position: 'end' // ou un index spécifique
});
```

---

### `queue:updated`
**Direction :** Serveur → Tous les clients  
**Description :** File d'attente mise à jour

**Payload reçu :**
```javascript
socket.on('queue:updated', {
  queue: [
    {
      id: 'queue_item_1',
      track: {
        id: '4iV5W9uYEdYUVa79Axb7Rh',
        name: 'One More Time',
        artists: ['Daft Punk']
      },
      added_by: {
        id: 'user_1',
        display_name: 'Alice'
      },
      added_at: '2023-10-01T12:00:00Z',
      position: 0
    }
  ],
  total: 1,
  updated_by: 'user_1'
});
```

---

### `queue:remove`
**Direction :** Client → Serveur  
**Description :** Supprimer un élément de la file d'attente

**Payload envoyé :**
```javascript
socket.emit('queue:remove', {
  queue_item_id: 'queue_item_1'
});
```

---

### `queue:reorder`
**Direction :** Client → Serveur  
**Description :** Réorganiser la file d'attente

**Payload envoyé :**
```javascript
socket.emit('queue:reorder', {
  item_id: 'queue_item_1',
  new_position: 2
});
```

---

### `queue:clear`
**Direction :** Client → Serveur  
**Description :** Vider la file d'attente

**Payload envoyé :**
```javascript
socket.emit('queue:clear');
```

## 💬 Événements chat

### `chat:message`
**Direction :** Client → Serveur  
**Description :** Envoyer un message

**Payload envoyé :**
```javascript
socket.emit('chat:message', {
  content: 'Salut tout le monde !',
  type: 'message' // ou 'system', 'notification'
});
```

---

### `chat:new_message`
**Direction :** Serveur → Tous les clients  
**Description :** Nouveau message reçu

**Payload reçu :**
```javascript
socket.on('chat:new_message', {
  id: 'msg_123',
  user: {
    id: 'user_1',
    display_name: 'Alice',
    images: [...]
  },
  content: 'Salut tout le monde !',
  type: 'message',
  timestamp: '2023-10-01T12:00:00Z'
});
```

---

### `chat:typing`
**Direction :** Client → Serveur  
**Description :** Indicateur de frappe

**Payload envoyé :**
```javascript
socket.emit('chat:typing', {
  is_typing: true
});
```

---

### `chat:user_typing`
**Direction :** Serveur → Autres clients  
**Description :** Utilisateur en train de taper

**Payload reçu :**
```javascript
socket.on('chat:user_typing', {
  user: {
    id: 'user_2',
    display_name: 'Bob'
  },
  is_typing: true
});
```

## 🔍 Événements recherche

### `search:query`
**Direction :** Client → Serveur  
**Description :** Recherche collaborative

**Payload envoyé :**
```javascript
socket.emit('search:query', {
  query: 'daft punk',
  type: 'track',
  limit: 20
});
```

---

### `search:results`
**Direction :** Serveur → Client demandeur  
**Description :** Résultats de recherche

**Payload reçu :**
```javascript
socket.on('search:results', {
  query: 'daft punk',
  results: {
    tracks: [
      {
        id: '4iV5W9uYEdYUVa79Axb7Rh',
        name: 'One More Time',
        artists: ['Daft Punk'],
        album: 'Discovery',
        duration_ms: 320000
      }
    ]
  },
  total: 1000
});
```

## 🔔 Événements notifications

### `notification:show`
**Direction :** Serveur → Clients spécifiques  
**Description :** Afficher une notification

**Payload reçu :**
```javascript
socket.on('notification:show', {
  type: 'info', // 'success', 'warning', 'error'
  title: 'Nouvelle chanson',
  message: 'Alice a ajouté "One More Time" à la file d\'attente',
  duration: 5000, // ms
  actions: [
    {
      label: 'Voir',
      action: 'queue:show'
    }
  ]
});
```

---

### `notification:track_added`
**Direction :** Serveur → Tous les clients  
**Description :** Notification d'ajout de chanson

**Payload reçu :**
```javascript
socket.on('notification:track_added', {
  track: {
    name: 'One More Time',
    artists: ['Daft Punk']
  },
  added_by: {
    display_name: 'Alice'
  },
  queue_position: 3
});
```

## 🎛️ Événements système

### `system:sync`
**Direction :** Serveur → Tous les clients  
**Description :** Synchronisation générale

**Payload reçu :**
```javascript
socket.on('system:sync', {
  timestamp: '2023-10-01T12:00:00Z',
  player_state: { ... },
  queue: [ ... ],
  users: [ ... ],
  chat_messages: [ ... ]
});
```

---

### `system:host_changed`
**Direction :** Serveur → Tous les clients  
**Description :** Changement d'hôte

**Payload reçu :**
```javascript
socket.on('system:host_changed', {
  old_host: {
    id: 'user_1',
    display_name: 'Alice'
  },
  new_host: {
    id: 'user_2',
    display_name: 'Bob'
  },
  reason: 'previous_host_disconnected'
});
```

---

### `system:error`
**Direction :** Serveur → Client spécifique  
**Description :** Erreur système

**Payload reçu :**
```javascript
socket.on('system:error', {
  code: 'SPOTIFY_API_ERROR',
  message: 'Impossible de se connecter à l\'API Spotify',
  details: 'Token d\'accès expiré',
  action_required: 'reconnect'
});
```

## 🔄 Événements synchronisation

### `sync:request`
**Direction :** Client → Serveur  
**Description :** Demande de synchronisation

**Payload envoyé :**
```javascript
socket.emit('sync:request', {
  components: ['player', 'queue', 'users'] // ou 'all'
});
```

---

### `sync:response`
**Direction :** Serveur → Client demandeur  
**Description :** Données de synchronisation

**Payload reçu :**
```javascript
socket.on('sync:response', {
  timestamp: '2023-10-01T12:00:00Z',
  data: {
    player: { ... },
    queue: [ ... ],
    users: [ ... ]
  }
});
```

## 📊 Événements analytics

### `analytics:track`
**Direction :** Client → Serveur  
**Description :** Suivi d'événement analytics

**Payload envoyé :**
```javascript
socket.emit('analytics:track', {
  event: 'track_played',
  properties: {
    track_id: '4iV5W9uYEdYUVa79Axb7Rh',
    track_name: 'One More Time',
    artist: 'Daft Punk',
    duration_played: 45000
  }
});
```

## 🔧 Implémentation côté client

### Hook React personnalisé
```javascript
// hooks/useSocket.js
import { useEffect, useCallback } from 'react';
import { useAuth } from './useAuth';

export function useSocket(socket) {
  const { user, token } = useAuth();

  // Authentification automatique
  useEffect(() => {
    if (socket && user && token) {
      socket.emit('user:connect', { user, token });
    }
  }, [socket, user, token]);

  // Écouter les événements player
  const onPlayerUpdate = useCallback((callback) => {
    socket?.on('player:updated', callback);
    return () => socket?.off('player:updated', callback);
  }, [socket]);

  // Écouter les messages chat
  const onNewMessage = useCallback((callback) => {
    socket?.on('chat:new_message', callback);
    return () => socket?.off('chat:new_message', callback);
  }, [socket]);

  // Envoyer un message
  const sendMessage = useCallback((content) => {
    socket?.emit('chat:message', { content, type: 'message' });
  }, [socket]);

  // Contrôles lecture
  const playTrack = useCallback((trackUri) => {
    socket?.emit('player:play', { track_uri: trackUri });
  }, [socket]);

  const pauseTrack = useCallback(() => {
    socket?.emit('player:pause');
  }, [socket]);

  return {
    onPlayerUpdate,
    onNewMessage,
    sendMessage,
    playTrack,
    pauseTrack
  };
}
```

### Composant d'exemple
```javascript
// components/PlayerControls.js
import { useSocket } from '../hooks/useSocket';

function PlayerControls({ socket }) {
  const { playTrack, pauseTrack, onPlayerUpdate } = useSocket(socket);
  const [playerState, setPlayerState] = useState(null);

  useEffect(() => {
    const cleanup = onPlayerUpdate((state) => {
      setPlayerState(state);
    });
    return cleanup;
  }, [onPlayerUpdate]);

  return (
    <div>
      <button onClick={() => playTrack()}>Play</button>
      <button onClick={pauseTrack}>Pause</button>
      {playerState && (
        <div>
          En cours : {playerState.track.name}
        </div>
      )}
    </div>
  );
}
```

## 🐛 Debugging des événements

### Console de debug
```javascript
// Activer le debug Socket.IO
localStorage.debug = 'socket.io-client:socket';

// Logger tous les événements
socket.onAny((eventName, ...args) => {
  console.log(`[Socket] ${eventName}:`, args);
});

// Logger les événements envoyés
const originalEmit = socket.emit;
socket.emit = function(...args) {
  console.log(`[Socket OUT] ${args[0]}:`, args.slice(1));
  return originalEmit.apply(this, args);
};
```

### Monitoring des connexions
```javascript
socket.on('connect', () => {
  console.log('✅ Socket connecté:', socket.id);
});

socket.on('disconnect', (reason) => {
  console.warn('❌ Socket déconnecté:', reason);
});

socket.on('connect_error', (error) => {
  console.error('🔥 Erreur connexion:', error);
});
```

---

[← Retour à API Endpoints](API-Endpoints) | [Retour au wiki](Home) | [Suivant : Composants React →](Composants-React)