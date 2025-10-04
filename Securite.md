# 🔒 Sécurité

Guide complet des mesures de sécurité implémentées dans Spotify Connect.

## 🔐 Authentification OAuth 2.0
```javascript
// server/routes/auth.js - OAuth 2.0 basique
router.get('/login', (req, res) => {
  const state = generateRandomString(16);
  const sessionId = generateRandomString(32);
  const scope = 'user-read-private user-read-email user-read-playback-state user-modify-playback-state user-read-currently-playing streaming';

  // Stockage des cookies de session
  res.cookie('spotify_auth_state', state);
  res.cookie('session_id', sessionId, { 
    httpOnly: true, 
    secure: process.env.NODE_ENV === 'production',
    maxAge: 30 * 24 * 60 * 60 * 1000 // 30 jours
  });

  const queryParams = querystring.stringify({
    response_type: 'code',
    client_id: CLIENT_ID,
    scope: scope,
    redirect_uri: REDIRECT_URI,
    state: state
  });

  res.redirect(`https://accounts.spotify.com/authorize?${queryParams}`);
});

// Callback après autorisation Spotify
router.get('/callback', async (req, res) => {
  const code = req.query.code || null;
  const state = req.query.state || null;
  const storedState = req.cookies ? req.cookies['spotify_auth_state'] : null;

  if (state === null || state !== storedState) {
    res.redirect('/error?error=state_mismatch');
    return;
  }

  // Échange du code contre les tokens
  const authOptions = {
    url: 'https://accounts.spotify.com/api/token',
    form: {
      code: code,
      redirect_uri: REDIRECT_URI,
      grant_type: 'authorization_code'
    },
    headers: {
      'Authorization': 'Basic ' + Buffer.from(CLIENT_ID + ':' + CLIENT_SECRET).toString('base64')
    }
  };
  
  // Suite du traitement...
});
```

### Gestion des sessions
```javascript
// server/utils/sessionManager.js - Sessions en mémoire
class SessionManager {
  constructor() {
    this.sessions = new Map(); // Stockage en mémoire simple
  }

  createSession(sessionId, sessionData) {
    this.sessions.set(sessionId, {
      ...sessionData,
      createdAt: new Date(),
      lastAccess: new Date()
    });
  }

  getSession(sessionId) {
    const session = this.sessions.get(sessionId);
    if (session) {
      session.lastAccess = new Date();
      return session;
    }
    return null;
  }

  updateSession(sessionId, updates) {
    const session = this.getSession(sessionId);
    if (session) {
      Object.assign(session, updates);
      return session;
    }
    return null;
  }

  deleteSession(sessionId) {
    return this.sessions.delete(sessionId);
  }

  // Nettoyage automatique toutes les heures
  cleanExpiredSessions(maxAge = 24 * 60 * 60 * 1000) {
    const now = new Date();
    let cleaned = 0;
    
    for (const [sessionId, session] of this.sessions.entries()) {
      if (now - session.lastAccess > maxAge) {
        this.deleteSession(sessionId);
        cleaned++;
      }
    }
    
    return cleaned;
  }
}
```

### AuthContext React
```javascript
// client/src/contexts/AuthContext.js
export const AuthProvider = ({ children }) => {
  const [user, setUser] = useState(null);
  const [authenticated, setAuthenticated] = useState(false);
  
  // Configuration axios basique
  axios.defaults.withCredentials = true;

  const checkAuthStatus = async () => {
    try {
      const response = await axios.get(`${API_BASE_URL}/auth/status`);
      if (response.data.authenticated) {
        setUser(response.data.user);
        setAuthenticated(true);
      }
    } catch (error) {
      setUser(null);
      setAuthenticated(false);
    }
  };

  const login = () => {
    window.location.href = `${API_BASE_URL}/auth/login`;
  };

  const logout = async () => {
    await axios.post(`${API_BASE_URL}/auth/logout`);
    setUser(null);
    setAuthenticated(false);
  };

  useEffect(() => {
    checkAuthStatus();
  }, []);

  return (
    <AuthContext.Provider value={{
      user,
      authenticated,
      login,
      logout,
      checkAuthStatus
    }}>
      {children}
    </AuthContext.Provider>
  );
};
```

## 🛡️ Sécurité HTTPS

### Configuration SSL/TLS
```javascript
// server/index.js - Configuration HTTPS basique
const https = require('https');
const fs = require('fs');

// Configuration HTTPS avec Let's Encrypt
const httpsOptions = {
  key: fs.readFileSync('./ssl/privkey.pem'),
  cert: fs.readFileSync('./ssl/fullchain.pem')
};

const server = https.createServer(httpsOptions, app);

// Configuration CORS basique
app.use(cors({
  origin: process.env.CLIENT_URL || 'http://localhost:3000',
  credentials: true
}));

server.listen(PORT, () => {
  console.log(`Server running on https://localhost:${PORT}`);
});
```

### Gestion des cookies de session
```javascript
// Configuration des cookies dans auth.js
res.cookie('spotify_auth_state', state);
res.cookie('session_id', sessionId, { 
  httpOnly: true, 
  secure: process.env.NODE_ENV === 'production',
  maxAge: 30 * 24 * 60 * 60 * 1000 // 30 jours
});
```

## 🔌 Sécurité WebSocket

### Gestion des connexions Socket.IO
```javascript
// server/socket/socketHandler.js - Gestion basique des sockets
const socketHandler = (io) => {
  io.on('connection', (socket) => {
    console.log('User connected:', socket.id);

    socket.on('user-connected', (userData) => {
      socket.userData = userData;
      socket.broadcast.emit('user-connected', userData);
    });

    socket.on('disconnect', () => {
      console.log('User disconnected:', socket.id);
      if (socket.userData) {
        socket.broadcast.emit('user-disconnected', socket.userData);
      }
    });
  });
};
```

---

*Dernière mise à jour : Basée sur l'analyse du code source réel (Octobre 2025)*