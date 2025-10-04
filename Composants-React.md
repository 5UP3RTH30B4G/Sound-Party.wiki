# ⚛️ Composants React

Documentation des composants frontend de Spotify Connect avec exemples d'utilisation et API.

## 🏗️ Structure des composants

```
src/components/
├── MainApp.js                 # Composant principal
├── LoginPage.js              # Page de connexion
├── PlayerControls.js         # Contrôles de lecture (desktop)
├── PlayerControls.mobile.js  # Version mobile des contrôles
├── SearchComponent.js        # Recherche (desktop)
├── SearchComponent.mobile.js # Recherche mobile
├── QueueComponent.js         # File d'attente (desktop)
├── QueueComponent.mobile.js  # File d'attente mobile
├── ChatComponent.js          # Chat (desktop)
├── ChatComponent.mobile.js   # Chat mobile
└── ConnectedUsers.js         # Liste des utilisateurs connectés
```

## 🎮 MainApp.js

**Description :** Composant racine de l'application qui gère la logique globale et le routage.

### Props
Aucune prop externe (composant racine).

### État interne
```javascript
const [currentTrack, setCurrentTrack] = useState(null);
const [isPlaying, setIsPlaying] = useState(false);
const [queue, setQueue] = useState([]);
const [connectedUsers, setConnectedUsers] = useState([]);
const [isMobile, setIsMobile] = useState(false);
const [searchResults, setSearchResults] = useState([]);
const [chatMessages, setChatMessages] = useState([]);
```

### Hooks utilisés
- `useAuth()` - Gestion de l'authentification
- `useSocket()` - Communication Socket.IO
- `useSpotify()` - Intégration API Spotify
- `useResponsive()` - Détection mobile/desktop

### Exemple d'utilisation
```javascript
import MainApp from './components/MainApp';

function App() {
  return (
    <AuthProvider>
      <SocketProvider>
        <MainApp />
      </SocketProvider>
    </AuthProvider>
  );
}
```

### Méthodes principales
```javascript
// Gestion de la lecture
const handlePlay = useCallback((trackUri) => {
  spotifyApi.play(trackUri);
  socket.emit('player:play', { track_uri: trackUri });
}, [spotifyApi, socket]);

// Gestion de la file d'attente
const handleAddToQueue = useCallback((track) => {
  setQueue(prev => [...prev, { ...track, id: Date.now() }]);
  socket.emit('queue:add', { track });
}, [socket]);

// Gestion responsive
useEffect(() => {
  const checkMobile = () => {
    setIsMobile(window.innerWidth <= 768);
  };
  
  window.addEventListener('resize', checkMobile);
  checkMobile();
  
  return () => window.removeEventListener('resize', checkMobile);
}, []);
```

## 🔐 LoginPage.js

**Description :** Page de connexion avec authentification Spotify OAuth.

### Props
```javascript
LoginPage.propTypes = {
  onLogin: PropTypes.func.isRequired // Callback appelé après connexion réussie
};
```

### État interne
```javascript
const [isLoading, setIsLoading] = useState(false);
const [error, setError] = useState(null);
```

### Exemple d'utilisation
```javascript
<LoginPage
  onLogin={(user, tokens) => {
    setUser(user);
    setTokens(tokens);
    navigate('/app');
  }}
/>
```

### Méthodes
```javascript
const handleSpotifyLogin = async () => {
  setIsLoading(true);
  setError(null);
  
  try {
    // Redirection vers OAuth Spotify
    window.location.href = `${API_BASE_URL}/auth/login`;
  } catch (err) {
    setError('Erreur de connexion');
    setIsLoading(false);
  }
};
```

## 🎵 PlayerControls.js

**Description :** Contrôles de lecture Spotify pour desktop.

### Props
```javascript
PlayerControls.propTypes = {
  currentTrack: PropTypes.object,           // Chanson en cours
  isPlaying: PropTypes.bool.isRequired,     // État de lecture
  onPlay: PropTypes.func.isRequired,        // Callback lecture
  onPause: PropTypes.func.isRequired,       // Callback pause
  onNext: PropTypes.func.isRequired,        // Callback suivant
  onPrevious: PropTypes.func.isRequired,    // Callback précédent
  onSeek: PropTypes.func.isRequired,        // Callback navigation
  onVolumeChange: PropTypes.func.isRequired, // Callback volume
  volume: PropTypes.number,                 // Volume actuel (0-100)
  progress: PropTypes.number,               // Progression (ms)
  disabled: PropTypes.bool                  // Contrôles désactivés
};
```

### État interne
```javascript
const [localProgress, setLocalProgress] = useState(0);
const [isDragging, setIsDragging] = useState(false);
const [showVolumeSlider, setShowVolumeSlider] = useState(false);
```

### Exemple d'utilisation
```javascript
<PlayerControls
  currentTrack={currentTrack}
  isPlaying={isPlaying}
  onPlay={() => spotifyApi.play()}
  onPause={() => spotifyApi.pause()}
  onNext={() => spotifyApi.skipToNext()}
  onPrevious={() => spotifyApi.skipToPrevious()}
  onSeek={(position) => spotifyApi.seek(position)}
  onVolumeChange={(volume) => spotifyApi.setVolume(volume)}
  volume={80}
  progress={currentTrack?.progress_ms || 0}
  disabled={!currentTrack}
/>
```

### Fonctionnalités
- Boutons play/pause avec icônes
- Barre de progression interactive
- Contrôle de volume avec slider
- Informations de la chanson (titre, artiste, album)
- Gestion du drag & drop pour la progression
- Raccourcis clavier (espace pour play/pause)

## 🔍 SearchComponent.js

**Description :** Interface de recherche Spotify pour desktop.

### Props
```javascript
SearchComponent.propTypes = {
  onTrackSelect: PropTypes.func.isRequired,  // Callback sélection de chanson
  onAddToQueue: PropTypes.func.isRequired,   // Callback ajout à la file d'attente
  placeholder: PropTypes.string,             // Texte de placeholder
  autoFocus: PropTypes.bool,                 // Focus automatique
  showCategories: PropTypes.bool             // Afficher les catégories
};
```

### État interne
```javascript
const [query, setQuery] = useState('');
const [results, setResults] = useState([]);
const [loading, setLoading] = useState(false);
const [selectedCategory, setSelectedCategory] = useState('track');
const [recentSearches, setRecentSearches] = useState([]);
```

### Exemple d'utilisation
```javascript
<SearchComponent
  onTrackSelect={(track) => handlePlay(track.uri)}
  onAddToQueue={(track) => handleAddToQueue(track)}
  placeholder="Rechercher des chansons, artistes, albums..."
  autoFocus={true}
  showCategories={true}
/>
```

### Fonctionnalités
```javascript
// Recherche avec debounce
const debouncedSearch = useMemo(
  () => debounce(async (searchQuery) => {
    if (!searchQuery.trim()) return;
    
    setLoading(true);
    try {
      const response = await spotifyApi.search(searchQuery, ['track', 'artist', 'album']);
      setResults(response);
      
      // Sauvegarder dans l'historique
      setRecentSearches(prev => 
        [searchQuery, ...prev.filter(q => q !== searchQuery)].slice(0, 5)
      );
    } catch (error) {
      console.error('Erreur recherche:', error);
    } finally {
      setLoading(false);
    }
  }, 300),
  [spotifyApi]
);

// Gestion du clavier
const handleKeyDown = (e) => {
  if (e.key === 'Enter' && results.length > 0) {
    onTrackSelect(results[0]);
  }
  if (e.key === 'Escape') {
    setQuery('');
    setResults([]);
  }
};
```

## 📋 QueueComponent.js

**Description :** Gestion de la file d'attente collaborative pour desktop.

### Props
```javascript
QueueComponent.propTypes = {
  queue: PropTypes.array.isRequired,         // Liste de la file d'attente
  currentTrack: PropTypes.object,            // Chanson en cours
  onPlay: PropTypes.func.isRequired,         // Callback lecture
  onRemove: PropTypes.func.isRequired,       // Callback suppression
  onReorder: PropTypes.func.isRequired,      // Callback réorganisation
  onClear: PropTypes.func.isRequired,        // Callback vider
  showAddedBy: PropTypes.bool,               // Afficher qui a ajouté
  allowReorder: PropTypes.bool               // Autoriser réorganisation
};
```

### État interne
```javascript
const [draggedItem, setDraggedItem] = useState(null);
const [dropTarget, setDropTarget] = useState(null);
const [expandedItems, setExpandedItems] = useState(new Set());
```

### Exemple d'utilisation
```javascript
<QueueComponent
  queue={queue}
  currentTrack={currentTrack}
  onPlay={(track) => handlePlay(track.uri)}
  onRemove={(itemId) => handleRemoveFromQueue(itemId)}
  onReorder={(itemId, newPosition) => handleReorderQueue(itemId, newPosition)}
  onClear={() => handleClearQueue()}
  showAddedBy={true}
  allowReorder={true}
/>
```

### Fonctionnalités drag & drop
```javascript
// Gestion du drag & drop
const handleDragStart = (e, item) => {
  setDraggedItem(item);
  e.dataTransfer.effectAllowed = 'move';
  e.dataTransfer.setData('text/html', e.target.outerHTML);
};

const handleDragOver = (e, targetItem) => {
  e.preventDefault();
  e.dataTransfer.dropEffect = 'move';
  setDropTarget(targetItem);
};

const handleDrop = (e, targetItem) => {
  e.preventDefault();
  
  if (draggedItem && targetItem && draggedItem.id !== targetItem.id) {
    const dragIndex = queue.findIndex(item => item.id === draggedItem.id);
    const dropIndex = queue.findIndex(item => item.id === targetItem.id);
    
    onReorder(draggedItem.id, dropIndex);
  }
  
  setDraggedItem(null);
  setDropTarget(null);
};
```

## 💬 ChatComponent.js

**Description :** Chat temps réel pour desktop.

### Props
```javascript
ChatComponent.propTypes = {
  messages: PropTypes.array.isRequired,      // Liste des messages
  onSendMessage: PropTypes.func.isRequired,  // Callback envoi message
  currentUser: PropTypes.object.isRequired,  // Utilisateur connecté
  connectedUsers: PropTypes.array,           // Utilisateurs connectés
  showTimestamps: PropTypes.bool,            // Afficher les timestamps
  showUserAvatars: PropTypes.bool,           // Afficher les avatars
  maxHeight: PropTypes.number                // Hauteur max du chat
};
```

### État interne
```javascript
const [messageInput, setMessageInput] = useState('');
const [isTyping, setIsTyping] = useState(false);
const [typingUsers, setTypingUsers] = useState([]);
const [showEmojiPicker, setShowEmojiPicker] = useState(false);
```

### Exemple d'utilisation
```javascript
<ChatComponent
  messages={chatMessages}
  onSendMessage={(content) => {
    socket.emit('chat:message', { content });
    setChatMessages(prev => [...prev, {
      id: Date.now(),
      user: currentUser,
      content,
      timestamp: new Date().toISOString()
    }]);
  }}
  currentUser={currentUser}
  connectedUsers={connectedUsers}
  showTimestamps={true}
  showUserAvatars={true}
  maxHeight={400}
/>
```

### Fonctionnalités avancées
```javascript
// Indicateur de frappe
const handleInputChange = (e) => {
  setMessageInput(e.target.value);
  
  if (!isTyping) {
    setIsTyping(true);
    socket.emit('chat:typing', { is_typing: true });
    
    // Arrêter l'indicateur après 3 secondes
    setTimeout(() => {
      setIsTyping(false);
      socket.emit('chat:typing', { is_typing: false });
    }, 3000);
  }
};

// Auto-scroll vers le bas
const messagesEndRef = useRef(null);
useEffect(() => {
  messagesEndRef.current?.scrollIntoView({ behavior: 'smooth' });
}, [messages]);

// Formatage des messages avec liens et emojis
const formatMessage = (content) => {
  return content
    .replace(/https?:\/\/[^\s]+/g, '<a href="$&" target="_blank">$&</a>')
    .replace(/:\w+:/g, (match) => {
      const emojiMap = {
        ':heart:': '❤️',
        ':fire:': '🔥',
        ':music:': '🎵'
      };
      return emojiMap[match] || match;
    });
};
```

## 👥 ConnectedUsers.js

**Description :** Liste des utilisateurs connectés avec leurs statuts.

### Props
```javascript
ConnectedUsers.propTypes = {
  users: PropTypes.array.isRequired,         // Utilisateurs connectés
  currentUser: PropTypes.object.isRequired,  // Utilisateur actuel
  onUserClick: PropTypes.func,               // Callback clic utilisateur
  showStatus: PropTypes.bool,                // Afficher le statut
  showCount: PropTypes.bool,                 // Afficher le nombre
  layout: PropTypes.oneOf(['list', 'grid', 'compact']) // Layout
};
```

### Exemple d'utilisation
```javascript
<ConnectedUsers
  users={connectedUsers}
  currentUser={currentUser}
  onUserClick={(user) => console.log('Utilisateur cliqué:', user)}
  showStatus={true}
  showCount={true}
  layout="list"
/>
```

## 📱 Composants mobiles

### PlayerControls.mobile.js
Version optimisée pour mobile avec :
- Interface tactile adaptée
- Contrôles plus grands
- Gestes de swipe
- Interface compacte

### SearchComponent.mobile.js
Version mobile avec :
- Clavier virtuel optimisé
- Interface plein écran
- Résultats en liste simple
- Recherche vocale (optionnel)

### QueueComponent.mobile.js
Version mobile avec :
- Interface en liste simple
- Gestes de swipe pour actions
- Pas de drag & drop complexe
- Actions contextuelles

### ChatComponent.mobile.js
Version mobile avec :
- Interface plein écran
- Clavier virtuel adapté
- Messages plus compacts
- Émojis tactiles

## 🎨 Styling et thèmes

### CSS Modules
```javascript
// PlayerControls.module.css
.playerControls {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem;
  background: var(--bg-secondary);
  border-radius: 8px;
}

.playButton {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: var(--spotify-green);
  border: none;
  color: white;
  cursor: pointer;
  transition: transform 0.2s;
}

.playButton:hover {
  transform: scale(1.05);
}
```

### Thème sombre/clair
```javascript
// hooks/useTheme.js
export function useTheme() {
  const [theme, setTheme] = useState(
    localStorage.getItem('theme') || 'dark'
  );

  useEffect(() => {
    document.documentElement.setAttribute('data-theme', theme);
    localStorage.setItem('theme', theme);
  }, [theme]);

  return { theme, setTheme };
}
```

## 🧪 Tests des composants

### Tests unitaires avec Jest
```javascript
// __tests__/PlayerControls.test.js
import { render, fireEvent, screen } from '@testing-library/react';
import PlayerControls from '../PlayerControls';

describe('PlayerControls', () => {
  const mockProps = {
    currentTrack: {
      name: 'Test Song',
      artists: ['Test Artist']
    },
    isPlaying: false,
    onPlay: jest.fn(),
    onPause: jest.fn(),
    onNext: jest.fn(),
    onPrevious: jest.fn(),
    onSeek: jest.fn(),
    onVolumeChange: jest.fn()
  };

  test('affiche le bouton play quand pas en lecture', () => {
    render(<PlayerControls {...mockProps} />);
    expect(screen.getByText('Play')).toBeInTheDocument();
  });

  test('appelle onPlay au clic sur play', () => {
    render(<PlayerControls {...mockProps} />);
    fireEvent.click(screen.getByText('Play'));
    expect(mockProps.onPlay).toHaveBeenCalled();
  });
});
```

### Tests d'intégration
```javascript
// __tests__/MainApp.integration.test.js
import { render, waitFor } from '@testing-library/react';
import { AuthProvider } from '../contexts/AuthContext';
import MainApp from '../components/MainApp';

test('intégration complète de l\'application', async () => {
  render(
    <AuthProvider>
      <MainApp />
    </AuthProvider>
  );

  await waitFor(() => {
    expect(screen.getByText('Se connecter avec Spotify')).toBeInTheDocument();
  });
});
```

## 🔧 Hooks personnalisés

### useDebounce
```javascript
export function useDebounce(value, delay) {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const handler = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => {
      clearTimeout(handler);
    };
  }, [value, delay]);

  return debouncedValue;
}
```

### useLocalStorage
```javascript
export function useLocalStorage(key, initialValue) {
  const [storedValue, setStoredValue] = useState(() => {
    try {
      const item = window.localStorage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch (error) {
      return initialValue;
    }
  });

  const setValue = (value) => {
    try {
      setStoredValue(value);
      window.localStorage.setItem(key, JSON.stringify(value));
    } catch (error) {
      console.error('Erreur localStorage:', error);
    }
  };

  return [storedValue, setValue];
}
```

---

[← Retour à Socket Events](Socket-Events) | [Retour au wiki](Home) | [Suivant : Configuration serveur →](Configuration-serveur)