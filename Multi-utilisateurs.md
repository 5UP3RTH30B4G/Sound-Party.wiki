# 👥 Multi-utilisateurs

Guide complet de la gestion des sessions multiples dans Spotify Connect.

## 🏗️ Architecture multi-utilisateurs

### Vue d'ensemble
Spotify Connect permet à plusieurs utilisateurs de se connecter simultanément et de partager une expérience musicale collaborative. Chaque utilisateur a sa propre session Spotify tout en partageant la même file d'attente et le même chat.

```
┌─────────────────────────────────────┐
│            Spotify Connect          │
├─────────────────────────────────────┤
│  Utilisateur 1 (Host)               │
│  ├─ Session Spotify Premium         │
│  ├─ Contrôle de la lecture          │
│  └─ Gestion de la file d'attente    │
├─────────────────────────────────────┤
│  Utilisateur 2                      │
│  ├─ Session Spotify (Free/Premium)  │
│  ├─ Ajout à la file d'attente       │
│  └─ Chat temps réel                 │
├─────────────────────────────────────┤
│  Utilisateur N                      │
│  └─ Même capacités que User 2       │
└─────────────────────────────────────┘
```

## 🔑 Système d'authentification

### Gestion des sessions utilisateurs
```javascript
// server/auth/sessionManager.js
class SessionManager {
  constructor() {
    this.sessions = new Map(); // userId -> sessionData
    this.socketSessions = new Map(); // socketId -> userId
  }

  createSession(user, tokens) {
    const sessionId = this.generateSessionId();
    const sessionData = {
      id: sessionId,
      user: {
        id: user.id,
        display_name: user.display_name,
        email: user.email,
        images: user.images,
        product: user.product // free/premium
      },
      tokens: {
        access_token: tokens.access_token,
        refresh_token: tokens.refresh_token,
        expires_at: Date.now() + (tokens.expires_in * 1000)
      },
      connectedAt: new Date(),
      lastActivity: new Date(),
      isHost: false,
      permissions: this.getDefaultPermissions(user.product)
    };

    this.sessions.set(user.id, sessionData);
    return sessionData;
  }

  getDefaultPermissions(product) {
    const basePermissions = {
      canChat: true,
      canAddToQueue: true,
      canViewQueue: true,
      canSearch: true
    };

    if (product === 'premium') {
      return {
        ...basePermissions,
        canControlPlayback: true,
        canSkipSongs: true,
        canAdjustVolume: true,
        canReorderQueue: true
      };
    }

    return basePermissions;
  }

  setHost(userId) {
    // Retirer le statut host de l'ancien host
    for (const [id, session] of this.sessions) {
      session.isHost = (id === userId);
    }

    // Le host hérite de toutes les permissions
    const hostSession = this.sessions.get(userId);
    if (hostSession) {
      hostSession.permissions = {
        ...hostSession.permissions,
        canControlPlayback: true,
        canSkipSongs: true,
        canAdjustVolume: true,
        canReorderQueue: true,
        canKickUsers: true,
        canManagePermissions: true
      };
    }
  }

  updateActivity(userId) {
    const session = this.sessions.get(userId);
    if (session) {
      session.lastActivity = new Date();
    }
  }

  removeSession(userId) {
    this.sessions.delete(userId);
    
    // Nettoyer les associations socket
    for (const [socketId, sessionUserId] of this.socketSessions) {
      if (sessionUserId === userId) {
        this.socketSessions.delete(socketId);
      }
    }
  }

  getConnectedUsers() {
    return Array.from(this.sessions.values()).map(session => ({
      id: session.user.id,
      display_name: session.user.display_name,
      images: session.user.images,
      product: session.user.product,
      isHost: session.isHost,
      connectedAt: session.connectedAt,
      lastActivity: session.lastActivity,
      permissions: session.permissions
    }));
  }

  generateSessionId() {
    return require('crypto').randomBytes(32).toString('hex');
  }
}

module.exports = new SessionManager();
```

### Middleware d'authentification
```javascript
// server/middleware/auth.js
const sessionManager = require('../auth/sessionManager');

const authenticateUser = async (req, res, next) => {
  try {
    const authHeader = req.headers.authorization;
    if (!authHeader || !authHeader.startsWith('Bearer ')) {
      return res.status(401).json({ error: 'Token manquant' });
    }

    const token = authHeader.slice(7);
    
    // Vérifier le token et récupérer l'utilisateur
    const user = await verifySpotifyToken(token);
    if (!user) {
      return res.status(401).json({ error: 'Token invalide' });
    }

    // Vérifier si l'utilisateur a une session active
    const session = sessionManager.sessions.get(user.id);
    if (!session) {
      return res.status(401).json({ error: 'Session expirée' });
    }

    // Mettre à jour l'activité
    sessionManager.updateActivity(user.id);

    req.user = session.user;
    req.session = session;
    next();
  } catch (error) {
    res.status(401).json({ error: 'Authentification échouée' });
  }
};

const requirePermission = (permission) => {
  return (req, res, next) => {
    if (!req.session.permissions[permission]) {
      return res.status(403).json({ 
        error: `Permission requise: ${permission}` 
      });
    }
    next();
  };
};

module.exports = { authenticateUser, requirePermission };
```

## 🎭 Gestion des rôles et permissions

### Système de permissions
```javascript
// server/permissions/roleManager.js
class RoleManager {
  constructor() {
    this.roles = {
      host: {
        priority: 100,
        permissions: [
          'control_playback',
          'skip_songs', 
          'adjust_volume',
          'reorder_queue',
          'kick_users',
          'manage_permissions',
          'add_to_queue',
          'chat',
          'search'
        ]
      },
      premium_user: {
        priority: 50,
        permissions: [
          'control_playback',
          'skip_songs',
          'adjust_volume', 
          'add_to_queue',
          'chat',
          'search'
        ]
      },
      free_user: {
        priority: 10,
        permissions: [
          'add_to_queue',
          'chat',
          'search'
        ]
      }
    };
  }

  getUserRole(user, isHost = false) {
    if (isHost) return 'host';
    return user.product === 'premium' ? 'premium_user' : 'free_user';
  }

  hasPermission(user, permission) {
    const session = sessionManager.sessions.get(user.id);
    if (!session) return false;

    const role = this.getUserRole(session.user, session.isHost);
    return this.roles[role].permissions.includes(permission);
  }

  canOverride(actorUserId, targetUserId, action) {
    const actorSession = sessionManager.sessions.get(actorUserId);
    const targetSession = sessionManager.sessions.get(targetUserId);
    
    if (!actorSession || !targetSession) return false;

    const actorRole = this.getUserRole(actorSession.user, actorSession.isHost);
    const targetRole = this.getUserRole(targetSession.user, targetSession.isHost);

    // Le priority plus élevé peut override
    return this.roles[actorRole].priority > this.roles[targetRole].priority;
  }
}

module.exports = new RoleManager();
```

### Gestion des conflits
```javascript
// server/conflicts/conflictResolver.js
class ConflictResolver {
  constructor() {
    this.pendingActions = new Map(); // actionId -> actionData
    this.conflictQueue = [];
  }

  async handlePlaybackAction(userId, action, data) {
    const session = sessionManager.sessions.get(userId);
    if (!session) throw new Error('Session invalide');

    // Vérifier les permissions
    if (!roleManager.hasPermission(session.user, action)) {
      throw new Error('Permission insuffisante');
    }

    // Détecter les conflits
    const conflictingActions = this.detectConflicts(action, data);
    
    if (conflictingActions.length > 0) {
      return await this.resolveConflict(userId, action, data, conflictingActions);
    }

    // Exécuter l'action directement
    return await this.executeAction(userId, action, data);
  }

  detectConflicts(action, data) {
    const conflictTypes = {
      'play': ['pause', 'skip', 'seek'],
      'pause': ['play', 'skip'],
      'skip': ['play', 'pause', 'seek'],
      'seek': ['play', 'pause', 'skip']
    };

    const conflicts = [];
    const conflictActions = conflictTypes[action] || [];

    for (const [actionId, pendingAction] of this.pendingActions) {
      if (conflictActions.includes(pendingAction.action)) {
        conflicts.push(pendingAction);
      }
    }

    return conflicts;
  }

  async resolveConflict(userId, action, data, conflicts) {
    const session = sessionManager.sessions.get(userId);
    const userRole = roleManager.getUserRole(session.user, session.isHost);
    const userPriority = roleManager.roles[userRole].priority;

    // Vérifier si l'utilisateur peut override les conflits
    const canOverride = conflicts.every(conflict => {
      const conflictSession = sessionManager.sessions.get(conflict.userId);
      const conflictRole = roleManager.getUserRole(conflictSession.user, conflictSession.isHost);
      const conflictPriority = roleManager.roles[conflictRole].priority;
      
      return userPriority >= conflictPriority;
    });

    if (canOverride) {
      // Annuler les actions en conflit
      conflicts.forEach(conflict => {
        this.pendingActions.delete(conflict.id);
        this.notifyActionCancelled(conflict);
      });

      // Exécuter la nouvelle action
      return await this.executeAction(userId, action, data);
    } else {
      // Mettre en queue
      const actionId = this.generateActionId();
      this.conflictQueue.push({
        id: actionId,
        userId,
        action,
        data,
        timestamp: Date.now()
      });

      throw new Error('Action mise en queue à cause de conflits');
    }
  }

  async executeAction(userId, action, data) {
    const actionId = this.generateActionId();
    
    this.pendingActions.set(actionId, {
      id: actionId,
      userId,
      action,
      data,
      timestamp: Date.now()
    });

    try {
      let result;
      switch (action) {
        case 'play':
          result = await spotifyApi.play(data);
          break;
        case 'pause':
          result = await spotifyApi.pause();
          break;
        case 'skip':
          result = await spotifyApi.skipToNext();
          break;
        case 'seek':
          result = await spotifyApi.seek(data.position_ms);
          break;
        default:
          throw new Error(`Action inconnue: ${action}`);
      }

      // Notifier tous les utilisateurs
      this.broadcastAction(userId, action, data, result);
      
      return result;
    } finally {
      this.pendingActions.delete(actionId);
      this.processConflictQueue();
    }
  }

  broadcastAction(userId, action, data, result) {
    const session = sessionManager.sessions.get(userId);
    
    io.emit('playback_action', {
      action,
      data,
      result,
      performedBy: {
        id: session.user.id,
        display_name: session.user.display_name
      },
      timestamp: Date.now()
    });
  }

  generateActionId() {
    return require('crypto').randomBytes(16).toString('hex');
  }
}

module.exports = new ConflictResolver();
```

## 💬 Chat multi-utilisateurs

### Gestion des messages
```javascript
// server/chat/chatManager.js
class ChatManager {
  constructor() {
    this.messages = [];
    this.maxMessages = 1000;
    this.bannedWords = ['spam', 'abuse']; // À configurer
    this.rateLimits = new Map(); // userId -> { count, resetTime }
  }

  async sendMessage(userId, content, type = 'message') {
    // Vérifier rate limiting
    if (!this.checkRateLimit(userId)) {
      throw new Error('Trop de messages envoyés');
    }

    const session = sessionManager.sessions.get(userId);
    if (!session) {
      throw new Error('Session invalide');
    }

    // Vérifier les permissions
    if (!session.permissions.canChat) {
      throw new Error('Permission de chat refusée');
    }

    // Filtrer le contenu
    const filteredContent = this.filterContent(content);
    
    const message = {
      id: this.generateMessageId(),
      user: {
        id: session.user.id,
        display_name: session.user.display_name,
        images: session.user.images
      },
      content: filteredContent,
      type,
      timestamp: new Date().toISOString(),
      edited: false
    };

    this.messages.push(message);
    
    // Maintenir la limite de messages
    if (this.messages.length > this.maxMessages) {
      this.messages = this.messages.slice(-this.maxMessages);
    }

    // Diffuser le message
    io.emit('chat:new_message', message);
    
    return message;
  }

  checkRateLimit(userId) {
    const now = Date.now();
    const limit = this.rateLimits.get(userId);
    
    if (!limit || now > limit.resetTime) {
      // Nouvelle fenêtre de rate limiting (1 minute)
      this.rateLimits.set(userId, {
        count: 1,
        resetTime: now + 60000
      });
      return true;
    }
    
    if (limit.count >= 10) { // Max 10 messages par minute
      return false;
    }
    
    limit.count++;
    return true;
  }

  filterContent(content) {
    let filtered = content;
    
    // Filtrer les mots bannis
    this.bannedWords.forEach(word => {
      const regex = new RegExp(word, 'gi');
      filtered = filtered.replace(regex, '*'.repeat(word.length));
    });
    
    // Limiter la longueur
    if (filtered.length > 500) {
      filtered = filtered.slice(0, 500) + '...';
    }
    
    return filtered.trim();
  }

  getRecentMessages(limit = 50) {
    return this.messages.slice(-limit);
  }

  deleteMessage(messageId, actorUserId) {
    const messageIndex = this.messages.findIndex(m => m.id === messageId);
    if (messageIndex === -1) return false;

    const message = this.messages[messageIndex];
    const actorSession = sessionManager.sessions.get(actorUserId);
    
    // Seul l'auteur ou un host peut supprimer
    if (message.user.id !== actorUserId && !actorSession.isHost) {
      throw new Error('Permission insuffisante');
    }

    this.messages.splice(messageIndex, 1);
    
    io.emit('chat:message_deleted', {
      messageId,
      deletedBy: actorUserId
    });
    
    return true;
  }

  generateMessageId() {
    return require('crypto').randomBytes(12).toString('hex');
  }
}

module.exports = new ChatManager();
```

## 🎵 File d'attente collaborative

### Gestion de la queue partagée
```javascript
// server/queue/queueManager.js
class QueueManager {
  constructor() {
    this.queue = [];
    this.history = [];
    this.maxQueueSize = 100;
    this.maxUserTracks = 10; // Max par utilisateur
  }

  async addTrack(userId, track, position = 'end') {
    const session = sessionManager.sessions.get(userId);
    if (!session || !session.permissions.canAddToQueue) {
      throw new Error('Permission insuffisante');
    }

    // Vérifier la limite par utilisateur
    const userTracksCount = this.queue.filter(item => item.addedBy.id === userId).length;
    if (userTracksCount >= this.maxUserTracks) {
      throw new Error(`Maximum ${this.maxUserTracks} chansons par utilisateur`);
    }

    // Vérifier la taille totale de la queue
    if (this.queue.length >= this.maxQueueSize) {
      throw new Error('File d\\'attente pleine');
    }

    const queueItem = {
      id: this.generateQueueId(),
      track: {
        id: track.id,
        uri: track.uri,
        name: track.name,
        artists: track.artists.map(a => a.name),
        album: track.album.name,
        duration_ms: track.duration_ms,
        images: track.album.images
      },
      addedBy: {
        id: session.user.id,
        display_name: session.user.display_name
      },
      addedAt: new Date().toISOString(),
      votes: { up: 0, down: 0, voters: [] }
    };

    // Ajouter à la position spécifiée
    if (position === 'end') {
      this.queue.push(queueItem);
    } else if (position === 'next') {
      this.queue.unshift(queueItem);
    } else if (typeof position === 'number') {
      this.queue.splice(position, 0, queueItem);
    }

    // Diffuser la mise à jour
    this.broadcastQueueUpdate();
    
    // Notification
    io.emit('notification:track_added', {
      track: queueItem.track,
      addedBy: queueItem.addedBy,
      queuePosition: this.queue.length
    });

    return queueItem;
  }

  removeTrack(itemId, actorUserId) {
    const itemIndex = this.queue.findIndex(item => item.id === itemId);
    if (itemIndex === -1) return false;

    const item = this.queue[itemIndex];
    const actorSession = sessionManager.sessions.get(actorUserId);

    // Vérifier les permissions
    const canRemove = 
      item.addedBy.id === actorUserId || // Propriétaire
      actorSession.isHost || // Host
      actorSession.permissions.canReorderQueue; // Permission spéciale

    if (!canRemove) {
      throw new Error('Permission insuffisante');
    }

    const removedItem = this.queue.splice(itemIndex, 1)[0];
    this.broadcastQueueUpdate();

    return removedItem;
  }

  reorderQueue(itemId, newPosition, actorUserId) {
    const actorSession = sessionManager.sessions.get(actorUserId);
    if (!actorSession.permissions.canReorderQueue) {
      throw new Error('Permission insuffisante');
    }

    const itemIndex = this.queue.findIndex(item => item.id === itemId);
    if (itemIndex === -1) return false;

    const item = this.queue.splice(itemIndex, 1)[0];
    this.queue.splice(newPosition, 0, item);

    this.broadcastQueueUpdate();
    return true;
  }

  voteTrack(itemId, userId, voteType) {
    const item = this.queue.find(item => item.id === itemId);
    if (!item) return false;

    // Retirer le vote précédent de cet utilisateur
    item.votes.voters = item.votes.voters.filter(v => v.userId !== userId);

    if (voteType === 'up') {
      item.votes.up++;
      item.votes.voters.push({ userId, vote: 'up' });
    } else if (voteType === 'down') {
      item.votes.down++;
      item.votes.voters.push({ userId, vote: 'down' });
    }

    // Auto-suppression si trop de votes négatifs
    if (item.votes.down >= 3) {
      this.removeTrack(itemId, 'system');
      io.emit('notification:track_voted_out', {
        track: item.track,
        votes: item.votes
      });
    }

    this.broadcastQueueUpdate();
    return true;
  }

  getNextTrack() {
    if (this.queue.length === 0) return null;
    
    const nextTrack = this.queue.shift();
    this.history.unshift(nextTrack);
    
    // Maintenir l'historique à 50 éléments
    if (this.history.length > 50) {
      this.history = this.history.slice(0, 50);
    }

    this.broadcastQueueUpdate();
    return nextTrack;
  }

  broadcastQueueUpdate() {
    io.emit('queue:updated', {
      queue: this.queue,
      total: this.queue.length
    });
  }

  generateQueueId() {
    return require('crypto').randomBytes(12).toString('hex');
  }
}

module.exports = new QueueManager();
```

## 🔄 Synchronisation temps réel

### Gestionnaire de synchronisation
```javascript
// server/sync/syncManager.js
class SyncManager {
  constructor() {
    this.state = {
      currentTrack: null,
      isPlaying: false,
      progress: 0,
      lastUpdate: Date.now()
    };
    
    this.syncInterval = null;
    this.startSync();
  }

  startSync() {
    // Synchronisation toutes les 5 secondes
    this.syncInterval = setInterval(() => {
      this.syncState();
    }, 5000);
  }

  async syncState() {
    try {
      // Récupérer l'état depuis Spotify (utilisateur host)
      const hostUser = this.getHostUser();
      if (!hostUser) return;

      const spotifyState = await this.getSpotifyState(hostUser);
      if (!spotifyState) return;

      const newState = {
        currentTrack: spotifyState.item,
        isPlaying: spotifyState.is_playing,
        progress: spotifyState.progress_ms,
        lastUpdate: Date.now()
      };

      // Détecter les changements
      const hasChanged = this.hasStateChanged(newState);
      if (hasChanged) {
        this.state = newState;
        this.broadcastState();
      }

    } catch (error) {
      logger.error('Sync error:', error);
    }
  }

  hasStateChanged(newState) {
    return (
      this.state.currentTrack?.id !== newState.currentTrack?.id ||
      this.state.isPlaying !== newState.isPlaying ||
      Math.abs(this.state.progress - newState.progress) > 2000 // 2 secondes de différence
    );
  }

  broadcastState() {
    io.emit('player:sync', {
      ...this.state,
      connectedUsers: sessionManager.getConnectedUsers().length
    });
  }

  getHostUser() {
    for (const session of sessionManager.sessions.values()) {
      if (session.isHost) return session;
    }
    return null;
  }

  async getSpotifyState(hostSession) {
    try {
      const response = await fetch('https://api.spotify.com/v1/me/player', {
        headers: {
          'Authorization': `Bearer ${hostSession.tokens.access_token}`
        }
      });

      if (response.status === 204) return null;
      return await response.json();
    } catch (error) {
      throw error;
    }
  }

  stop() {
    if (this.syncInterval) {
      clearInterval(this.syncInterval);
    }
  }
}

module.exports = new SyncManager();
```

## 📊 Statistiques et analytics

### Collecte de métriques
```javascript
// server/analytics/userAnalytics.js
class UserAnalytics {
  constructor() {
    this.sessionStats = new Map();
    this.globalStats = {
      totalSessions: 0,
      totalTracksPlayed: 0,
      totalMessages: 0,
      peakConcurrentUsers: 0
    };
  }

  trackUserJoin(userId) {
    const currentUsers = sessionManager.getConnectedUsers().length;
    this.globalStats.peakConcurrentUsers = Math.max(
      this.globalStats.peakConcurrentUsers,
      currentUsers
    );

    this.sessionStats.set(userId, {
      joinedAt: Date.now(),
      tracksAdded: 0,
      messagesSent: 0,
      actionsPerformed: 0
    });

    this.globalStats.totalSessions++;
  }

  trackUserAction(userId, action) {
    const stats = this.sessionStats.get(userId);
    if (stats) {
      stats.actionsPerformed++;
      
      if (action === 'add_track') {
        stats.tracksAdded++;
        this.globalStats.totalTracksPlayed++;
      } else if (action === 'send_message') {
        stats.messagesSent++;
        this.globalStats.totalMessages++;
      }
    }
  }

  getUserStats(userId) {
    return this.sessionStats.get(userId) || null;
  }

  getGlobalStats() {
    return {
      ...this.globalStats,
      currentUsers: sessionManager.getConnectedUsers().length,
      averageSessionDuration: this.calculateAverageSessionDuration()
    };
  }

  calculateAverageSessionDuration() {
    const sessions = Array.from(this.sessionStats.values());
    if (sessions.length === 0) return 0;

    const totalDuration = sessions.reduce((sum, session) => {
      return sum + (Date.now() - session.joinedAt);
    }, 0);

    return Math.round(totalDuration / sessions.length / 1000); // en secondes
  }
}

module.exports = new UserAnalytics();
```

## 📋 Checklist multi-utilisateurs

### Configuration
- [ ] SessionManager configuré et testé
- [ ] Système de permissions en place
- [ ] Gestion des conflits implémentée
- [ ] Chat multi-utilisateurs fonctionnel
- [ ] File d'attente collaborative active

### Tests
- [ ] Connexion simultanée de plusieurs utilisateurs
- [ ] Gestion des permissions Premium/Free
- [ ] Résolution des conflits de contrôle
- [ ] Synchronisation temps réel
- [ ] Chat et notifications

### Performance
- [ ] Rate limiting configuré
- [ ] Nettoyage automatique des sessions
- [ ] Monitoring des utilisateurs actifs
- [ ] Analytics en place

---

[← Retour à Issues connues](Issues-connues) | [Retour au wiki](Home) | [Suivant : Chat temps réel →](Chat-temps-reel)