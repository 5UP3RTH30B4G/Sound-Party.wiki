# 🎵 File d'attente collaborative

Guide complet du système de queue partagée pour la gestion collaborative de la musique.

## 🏗️ Architecture de la file d'attente

### Vue d'ensemble
La file d'attente collaborative permet à tous les utilisateurs connectés d'ajouter, organiser et voter pour les chansons. Le système gère les permissions, les conflits et maintient une synchronisation en temps réel.

```
┌─────────────────────────────────────┐
│      Client React (Utilisateur)     │
│  ┌─────────────────────────────────┐│
│  │    QueueComponent               ││
│  │  ├─ TrackList                   ││
│  │  ├─ AddTrackButton              ││
│  │  ├─ VotingSystem                ││
│  │  ├─ ReorderControls             ││
│  │  └─ QueueSettings               ││
│  └─────────────────────────────────┘│
└─────────────────────────────────────┘
              │ Socket.IO
              ▼
┌─────────────────────────────────────┐
│        Server Node.js               │
│  ┌─────────────────────────────────┐│
│  │      QueueManager               ││
│  │  ├─ TrackAddition               ││
│  │  ├─ VotingLogic                 ││
│  │  ├─ PermissionSystem            ││
│  │  ├─ AutoPlayNext                ││
│  │  └─ QueuePersistence            ││
│  └─────────────────────────────────┘│
└─────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────┐
│         Spotify Web API             │
│  ├─ Add to Queue                    │
│  ├─ Get Track Info                  │
│  ├─ Control Playback                │
│  └─ Get Recommendations             │
└─────────────────────────────────────┘
```

## 🎯 Composant Queue React

### QueueComponent principal
```jsx
// client/src/components/QueueComponent.js
import React, { useState, useEffect, useRef } from 'react';
import { useSocket } from '../contexts/SocketContext';
import { useAuth } from '../contexts/AuthContext';
import TrackList from './queue/TrackList';
import AddTrackModal from './queue/AddTrackModal';
import QueueControls from './queue/QueueControls';
import QueueStats from './queue/QueueStats';
import { DragDropContext } from 'react-beautiful-dnd';
import './QueueComponent.css';

const QueueComponent = () => {
  const { socket } = useSocket();
  const { user } = useAuth();
  const [queue, setQueue] = useState([]);
  const [currentTrack, setCurrentTrack] = useState(null);
  const [history, setHistory] = useState([]);
  const [showAddModal, setShowAddModal] = useState(false);
  const [queueStats, setQueueStats] = useState({});
  const [userLimits, setUserLimits] = useState({});
  const [autoPlay, setAutoPlay] = useState(true);

  useEffect(() => {
    if (!socket) return;

    // Événements de queue
    socket.on('queue:updated', handleQueueUpdate);
    socket.on('queue:track_added', handleTrackAdded);
    socket.on('queue:track_removed', handleTrackRemoved);
    socket.on('queue:track_voted', handleTrackVoted);
    socket.on('queue:reordered', handleQueueReordered);
    socket.on('queue:next_track', handleNextTrack);
    socket.on('queue:stats', handleStatsUpdate);
    socket.on('queue:limits_updated', handleLimitsUpdate);

    // Charger la queue initiale
    socket.emit('queue:get_current');

    return () => {
      socket.off('queue:updated');
      socket.off('queue:track_added');
      socket.off('queue:track_removed');
      socket.off('queue:track_voted');
      socket.off('queue:reordered');
      socket.off('queue:next_track');
      socket.off('queue:stats');
      socket.off('queue:limits_updated');
    };
  }, [socket]);

  const handleQueueUpdate = (data) => {
    setQueue(data.queue);
    setQueueStats(data.stats || {});
  };

  const handleTrackAdded = (data) => {
    setQueue(prev => [...prev, data.track]);
    
    // Notification pour les autres utilisateurs
    if (data.track.addedBy.id !== user.id) {
      showNotification(
        `${data.track.addedBy.display_name} a ajouté`,
        data.track.track.name,
        data.track.track.images?.[0]?.url
      );
    }
  };

  const handleTrackRemoved = (data) => {
    setQueue(prev => prev.filter(track => track.id !== data.trackId));
  };

  const handleTrackVoted = (data) => {
    setQueue(prev => prev.map(track => 
      track.id === data.trackId 
        ? { ...track, votes: data.votes }
        : track
    ));
  };

  const handleQueueReordered = (data) => {
    setQueue(data.queue);
  };

  const handleNextTrack = (data) => {
    setCurrentTrack(data.track);
    setHistory(prev => [data.track, ...prev.slice(0, 49)]); // Garder 50 éléments max
    
    if (autoPlay && data.track) {
      // Auto-play si activé
      socket.emit('player:play_track', { 
        uri: data.track.track.uri 
      });
    }
  };

  const handleStatsUpdate = (stats) => {
    setQueueStats(stats);
  };

  const handleLimitsUpdate = (limits) => {
    setUserLimits(limits);
  };

  const addTrack = (track, position = 'end') => {
    if (!socket) return;

    socket.emit('queue:add_track', {
      track,
      position
    });
  };

  const removeTrack = (trackId) => {
    if (!socket) return;

    socket.emit('queue:remove_track', { trackId });
  };

  const voteTrack = (trackId, voteType) => {
    if (!socket) return;

    socket.emit('queue:vote_track', {
      trackId,
      voteType // 'up' ou 'down'
    });
  };

  const reorderQueue = (result) => {
    if (!result.destination) return;

    const items = Array.from(queue);
    const [reorderedItem] = items.splice(result.source.index, 1);
    items.splice(result.destination.index, 0, reorderedItem);

    // Mise à jour optimiste
    setQueue(items);

    // Envoyer au serveur
    socket.emit('queue:reorder', {
      trackId: reorderedItem.id,
      newPosition: result.destination.index
    });
  };

  const skipToNext = () => {
    if (!socket) return;

    socket.emit('queue:skip_to_next');
  };

  const clearQueue = () => {
    if (!socket) return;
    
    if (window.confirm('Êtes-vous sûr de vouloir vider la file d\'attente ?')) {
      socket.emit('queue:clear');
    }
  };

  const showNotification = (title, body, icon) => {
    if ('Notification' in window && Notification.permission === 'granted') {
      new Notification(title, {
        body,
        icon: icon || '/logo192.png',
        tag: 'spotify-queue'
      });
    }
  };

  const getUserTrackCount = () => {
    return queue.filter(track => track.addedBy.id === user.id).length;
  };

  const canAddTrack = () => {
    const userTrackCount = getUserTrackCount();
    const maxTracks = userLimits.maxTracksPerUser || 10;
    return userTrackCount < maxTracks;
  };

  return (
    <div className="queue-component">
      <div className="queue-header">
        <h3>File d'attente ({queue.length})</h3>
        
        <QueueControls
          onAddTrack={() => setShowAddModal(true)}
          onSkipNext={skipToNext}
          onClearQueue={clearQueue}
          canAddTrack={canAddTrack()}
          autoPlay={autoPlay}
          onToggleAutoPlay={setAutoPlay}
        />
      </div>

      <QueueStats
        stats={queueStats}
        userTrackCount={getUserTrackCount()}
        maxTracks={userLimits.maxTracksPerUser || 10}
      />

      {currentTrack && (
        <div className="current-track">
          <h4>En cours de lecture</h4>
          <div className="track-info">
            <img 
              src={currentTrack.track.images?.[0]?.url} 
              alt={currentTrack.track.name}
              className="track-image"
            />
            <div>
              <div className="track-name">{currentTrack.track.name}</div>
              <div className="track-artists">
                {currentTrack.track.artists.join(', ')}
              </div>
            </div>
          </div>
        </div>
      )}

      <DragDropContext onDragEnd={reorderQueue}>
        <TrackList
          tracks={queue}
          currentUser={user}
          onRemoveTrack={removeTrack}
          onVoteTrack={voteTrack}
        />
      </DragDropContext>

      {showAddModal && (
        <AddTrackModal
          onClose={() => setShowAddModal(false)}
          onAddTrack={addTrack}
          canAddNext={userLimits.canAddNext || false}
        />
      )}
    </div>
  );
};

export default QueueComponent;
```

### TrackList avec drag & drop
```jsx
// client/src/components/queue/TrackList.js
import React from 'react';
import { Droppable, Draggable } from 'react-beautiful-dnd';
import TrackItem from './TrackItem';
import './TrackList.css';

const TrackList = ({ tracks, currentUser, onRemoveTrack, onVoteTrack }) => {
  if (tracks.length === 0) {
    return (
      <div className="empty-queue">
        <div className="empty-queue-icon">🎵</div>
        <h4>File d'attente vide</h4>
        <p>Ajoutez votre première chanson pour commencer !</p>
      </div>
    );
  }

  return (
    <Droppable droppableId="queue">
      {(provided, snapshot) => (
        <div
          {...provided.droppableProps}
          ref={provided.innerRef}
          className={`track-list ${snapshot.isDraggingOver ? 'dragging-over' : ''}`}
        >
          {tracks.map((track, index) => (
            <Draggable
              key={track.id}
              draggableId={track.id}
              index={index}
              isDragDisabled={!canReorderTrack(track, currentUser)}
            >
              {(provided, snapshot) => (
                <div
                  ref={provided.innerRef}
                  {...provided.draggableProps}
                  className={`track-item-container ${snapshot.isDragging ? 'dragging' : ''}`}
                >
                  <TrackItem
                    track={track}
                    index={index}
                    currentUser={currentUser}
                    onRemove={onRemoveTrack}
                    onVote={onVoteTrack}
                    dragHandleProps={provided.dragHandleProps}
                    canReorder={canReorderTrack(track, currentUser)}
                  />
                </div>
              )}
            </Draggable>
          ))}
          {provided.placeholder}
        </div>
      )}
    </Droppable>
  );
};

const canReorderTrack = (track, currentUser) => {
  // L'utilisateur peut réorganiser ses propres chansons ou s'il a les permissions
  return track.addedBy.id === currentUser.id || currentUser.permissions?.canReorderQueue;
};

export default TrackList;
```

### TrackItem avec votes et actions
```jsx
// client/src/components/queue/TrackItem.js
import React, { useState } from 'react';
import { formatDuration } from '../../utils/timeUtils';
import './TrackItem.css';

const TrackItem = ({ 
  track, 
  index, 
  currentUser, 
  onRemove, 
  onVote, 
  dragHandleProps,
  canReorder 
}) => {
  const [showActions, setShowActions] = useState(false);
  const [isVoting, setIsVoting] = useState(false);

  const handleVote = async (voteType) => {
    setIsVoting(true);
    try {
      await onVote(track.id, voteType);
    } finally {
      setIsVoting(false);
    }
  };

  const handleRemove = () => {
    if (window.confirm('Supprimer cette chanson de la file d\'attente ?')) {
      onRemove(track.id);
    }
  };

  const userHasVoted = track.votes?.voters?.find(v => v.userId === currentUser.id);
  const isOwn = track.addedBy.id === currentUser.id;
  const canRemove = isOwn || currentUser.permissions?.canRemoveAnyTrack;

  const getVoteScore = () => {
    return (track.votes?.up || 0) - (track.votes?.down || 0);
  };

  const getVoteScoreColor = () => {
    const score = getVoteScore();
    if (score > 0) return 'positive';
    if (score < 0) return 'negative';
    return 'neutral';
  };

  return (
    <div 
      className={`track-item ${isOwn ? 'own-track' : ''}`}
      onMouseEnter={() => setShowActions(true)}
      onMouseLeave={() => setShowActions(false)}
    >
      {canReorder && (
        <div className="drag-handle" {...dragHandleProps}>
          ⋮⋮
        </div>
      )}

      <div className="track-position">
        {index + 1}
      </div>

      <div className="track-image">
        <img
          src={track.track.images?.[2]?.url || track.track.images?.[0]?.url}
          alt={track.track.name}
          loading="lazy"
        />
      </div>

      <div className="track-info">
        <div className="track-name" title={track.track.name}>
          {track.track.name}
        </div>
        <div className="track-artists" title={track.track.artists.join(', ')}>
          {track.track.artists.join(', ')}
        </div>
        <div className="track-meta">
          <span className="track-duration">
            {formatDuration(track.track.duration_ms)}
          </span>
          <span className="track-added-by">
            par {track.addedBy.display_name}
          </span>
          <span className="track-added-time">
            {new Date(track.addedAt).toLocaleTimeString()}
          </span>
        </div>
      </div>

      <div className="track-voting">
        <button
          className={`vote-button vote-up ${userHasVoted?.vote === 'up' ? 'voted' : ''}`}
          onClick={() => handleVote('up')}
          disabled={isVoting || userHasVoted}
          title="J'aime cette chanson"
        >
          👍 {track.votes?.up || 0}
        </button>
        
        <div className={`vote-score ${getVoteScoreColor()}`}>
          {getVoteScore() > 0 ? '+' : ''}{getVoteScore()}
        </div>
        
        <button
          className={`vote-button vote-down ${userHasVoted?.vote === 'down' ? 'voted' : ''}`}
          onClick={() => handleVote('down')}
          disabled={isVoting || userHasVoted}
          title="Je n'aime pas cette chanson"
        >
          👎 {track.votes?.down || 0}
        </button>
      </div>

      {showActions && (
        <div className="track-actions">
          {canRemove && (
            <button
              className="action-remove"
              onClick={handleRemove}
              title="Supprimer de la file d'attente"
            >
              🗑️
            </button>
          )}
          
          <button
            className="action-info"
            onClick={() => openTrackInfo(track.track)}
            title="Informations sur la chanson"
          >
            ℹ️
          </button>
        </div>
      )}

      {track.votes?.down >= 3 && (
        <div className="track-warning">
          ⚠️ Risque de suppression automatique
        </div>
      )}
    </div>
  );
};

const openTrackInfo = (track) => {
  // Ouvrir une modal avec les informations détaillées
  console.log('Track info:', track);
};

export default TrackItem;
```

## 🔧 Gestionnaire de queue côté serveur

### QueueManager principal
```javascript
// server/queue/queueManager.js
const EventEmitter = require('events');
const QueuePersistence = require('./queuePersistence');
const VotingSystem = require('./votingSystem');
const TrackValidator = require('./trackValidator');

class QueueManager extends EventEmitter {
  constructor() {
    super();
    this.queue = [];
    this.history = [];
    this.currentTrack = null;
    this.settings = {
      maxQueueSize: 100,
      maxTracksPerUser: 10,
      autoRemoveThreshold: 3, // Votes négatifs pour suppression auto
      duplicateCheckEnabled: true,
      votingEnabled: true
    };
    
    this.userLimits = new Map();
    this.trackCache = new Map();
    this.persistence = new QueuePersistence();
    this.voting = new VotingSystem();
    this.validator = new TrackValidator();
    
    this.init();
  }

  async init() {
    try {
      // Charger la queue persistante
      const savedQueue = await this.persistence.loadQueue();
      if (savedQueue) {
        this.queue = savedQueue.tracks || [];
        this.currentTrack = savedQueue.currentTrack;
        this.history = savedQueue.history || [];
      }
      
      // Démarrer le nettoyage automatique
      this.startCleanupInterval();
      
      logger.info('QueueManager initialized', {
        queueSize: this.queue.length,
        currentTrack: this.currentTrack?.track?.name
      });
    } catch (error) {
      logger.error('Failed to initialize QueueManager:', error);
    }
  }

  async addTrack(userId, track, position = 'end') {
    try {
      // Validation de l'utilisateur
      const session = sessionManager.sessions.get(userId);
      if (!session) {
        throw new Error('Session utilisateur invalide');
      }

      // Vérifier les permissions
      if (!session.permissions.canAddToQueue) {
        throw new Error('Permission insuffisante pour ajouter des chansons');
      }

      // Valider la chanson
      const validationResult = await this.validator.validateTrack(track);
      if (!validationResult.valid) {
        throw new Error(`Chanson invalide: ${validationResult.reason}`);
      }

      // Vérifier les limites
      const limitCheck = this.checkUserLimits(userId);
      if (!limitCheck.canAdd) {
        throw new Error(`Limite atteinte: ${limitCheck.reason}`);
      }

      // Vérifier les doublons si activé
      if (this.settings.duplicateCheckEnabled) {
        const isDuplicate = this.queue.some(item => 
          item.track.id === track.id || item.track.uri === track.uri
        );
        if (isDuplicate) {
          throw new Error('Cette chanson est déjà dans la file d\'attente');
        }
      }

      // Créer l'élément de queue
      const queueItem = {
        id: this.generateQueueId(),
        track: {
          id: track.id,
          uri: track.uri,
          name: track.name,
          artists: track.artists.map(a => ({ name: a.name, id: a.id })),
          album: {
            name: track.album.name,
            id: track.album.id,
            images: track.album.images
          },
          duration_ms: track.duration_ms,
          preview_url: track.preview_url,
          external_urls: track.external_urls
        },
        addedBy: {
          id: session.user.id,
          display_name: session.user.display_name,
          images: session.user.images
        },
        addedAt: new Date().toISOString(),
        votes: this.voting.createVoteObject(),
        metadata: {
          source: 'user_add',
          popularity: track.popularity,
          explicit: track.explicit
        }
      };

      // Ajouter à la position spécifiée
      this.insertTrack(queueItem, position);

      // Mettre à jour les limites utilisateur
      this.updateUserLimits(userId);

      // Persister les changements
      await this.persistence.saveQueue({
        tracks: this.queue,
        currentTrack: this.currentTrack,
        history: this.history
      });

      // Émettre les événements
      this.emit('trackAdded', queueItem);
      this.broadcastQueueUpdate();

      // Analytics
      analytics.trackQueueAction('track_added', {
        userId,
        trackId: track.id,
        queueSize: this.queue.length
      });

      logger.info('Track added to queue', {
        userId,
        trackName: track.name,
        position,
        queueSize: this.queue.length
      });

      return queueItem;

    } catch (error) {
      logger.error('Failed to add track:', error);
      throw error;
    }
  }

  removeTrack(trackId, actorUserId) {
    try {
      const trackIndex = this.queue.findIndex(item => item.id === trackId);
      if (trackIndex === -1) {
        throw new Error('Chanson non trouvée dans la file d\'attente');
      }

      const track = this.queue[trackIndex];
      const actorSession = sessionManager.sessions.get(actorUserId);

      // Vérifier les permissions
      const canRemove = 
        track.addedBy.id === actorUserId || // Propriétaire
        actorSession.isHost || // Host
        actorSession.permissions.canRemoveAnyTrack; // Permission spéciale

      if (!canRemove) {
        throw new Error('Permission insuffisante pour supprimer cette chanson');
      }

      // Supprimer de la queue
      const removedTrack = this.queue.splice(trackIndex, 1)[0];

      // Mettre à jour les limites utilisateur
      this.updateUserLimits(track.addedBy.id);

      // Persister les changements
      this.persistence.saveQueue({
        tracks: this.queue,
        currentTrack: this.currentTrack,
        history: this.history
      });

      // Émettre les événements
      this.emit('trackRemoved', { trackId, removedBy: actorUserId });
      this.broadcastQueueUpdate();

      // Analytics
      analytics.trackQueueAction('track_removed', {
        actorUserId,
        trackId: removedTrack.track.id,
        reason: track.addedBy.id === actorUserId ? 'owner' : 'moderator'
      });

      logger.info('Track removed from queue', {
        actorUserId,
        trackName: removedTrack.track.name,
        removedBy: track.addedBy.id === actorUserId ? 'owner' : 'moderator'
      });

      return removedTrack;

    } catch (error) {
      logger.error('Failed to remove track:', error);
      throw error;
    }
  }

  async voteTrack(trackId, userId, voteType) {
    try {
      const track = this.queue.find(item => item.id === trackId);
      if (!track) {
        throw new Error('Chanson non trouvée');
      }

      if (!this.settings.votingEnabled) {
        throw new Error('Le vote est désactivé');
      }

      // Traiter le vote
      const voteResult = this.voting.processVote(track.votes, userId, voteType);
      track.votes = voteResult.votes;

      // Vérifier la suppression automatique
      if (voteResult.negativeScore >= this.settings.autoRemoveThreshold) {
        await this.autoRemoveTrack(trackId, 'negative_votes');
        return { removed: true, reason: 'negative_votes' };
      }

      // Persister les changements
      await this.persistence.saveQueue({
        tracks: this.queue,
        currentTrack: this.currentTrack,
        history: this.history
      });

      // Émettre les événements
      this.emit('trackVoted', { trackId, votes: track.votes, userId, voteType });
      this.broadcastQueueUpdate();

      // Analytics
      analytics.trackQueueAction('track_voted', {
        userId,
        trackId,
        voteType,
        score: voteResult.score
      });

      return { votes: track.votes };

    } catch (error) {
      logger.error('Failed to vote track:', error);
      throw error;
    }
  }

  reorderQueue(trackId, newPosition, actorUserId) {
    try {
      const actorSession = sessionManager.sessions.get(actorUserId);
      if (!actorSession.permissions.canReorderQueue) {
        throw new Error('Permission insuffisante pour réorganiser la file d\'attente');
      }

      const trackIndex = this.queue.findIndex(item => item.id === trackId);
      if (trackIndex === -1) {
        throw new Error('Chanson non trouvée');
      }

      // Effectuer le réarrangement
      const track = this.queue.splice(trackIndex, 1)[0];
      this.queue.splice(newPosition, 0, track);

      // Persister les changements
      this.persistence.saveQueue({
        tracks: this.queue,
        currentTrack: this.currentTrack,
        history: this.history
      });

      // Émettre les événements
      this.emit('queueReordered', { 
        trackId, 
        oldPosition: trackIndex, 
        newPosition, 
        actorUserId 
      });
      this.broadcastQueueUpdate();

      logger.info('Queue reordered', {
        actorUserId,
        trackId,
        oldPosition: trackIndex,
        newPosition
      });

      return true;

    } catch (error) {
      logger.error('Failed to reorder queue:', error);
      throw error;
    }
  }

  getNextTrack() {
    if (this.queue.length === 0) {
      return null;
    }

    // Prendre la première chanson de la queue
    const nextTrack = this.queue.shift();
    
    // Ajouter à l'historique
    this.history.unshift(nextTrack);
    
    // Maintenir l'historique à 50 éléments
    if (this.history.length > 50) {
      this.history = this.history.slice(0, 50);
    }

    // Mettre à jour la chanson actuelle
    this.currentTrack = nextTrack;

    // Persister les changements
    this.persistence.saveQueue({
      tracks: this.queue,
      currentTrack: this.currentTrack,
      history: this.history
    });

    // Émettre les événements
    this.emit('nextTrack', nextTrack);
    this.broadcastQueueUpdate();

    // Analytics
    analytics.trackQueueAction('track_played', {
      trackId: nextTrack.track.id,
      queueSize: this.queue.length
    });

    return nextTrack;
  }

  insertTrack(queueItem, position) {
    switch (position) {
      case 'end':
        this.queue.push(queueItem);
        break;
      case 'next':
        this.queue.unshift(queueItem);
        break;
      default:
        if (typeof position === 'number') {
          this.queue.splice(position, 0, queueItem);
        } else {
          this.queue.push(queueItem);
        }
        break;
    }
  }

  checkUserLimits(userId) {
    const userTracks = this.queue.filter(item => item.addedBy.id === userId);
    const maxTracks = this.settings.maxTracksPerUser;

    if (userTracks.length >= maxTracks) {
      return {
        canAdd: false,
        reason: `Maximum ${maxTracks} chansons par utilisateur atteint`
      };
    }

    return { canAdd: true };
  }

  updateUserLimits(userId) {
    const userTracks = this.queue.filter(item => item.addedBy.id === userId);
    this.userLimits.set(userId, {
      current: userTracks.length,
      max: this.settings.maxTracksPerUser,
      canAdd: userTracks.length < this.settings.maxTracksPerUser
    });
  }

  async autoRemoveTrack(trackId, reason) {
    try {
      const track = this.removeTrack(trackId, 'system');
      
      // Notifier tous les utilisateurs
      io.emit('notification:track_auto_removed', {
        track: track.track,
        reason,
        votes: track.votes
      });

      logger.info('Track auto-removed', {
        trackId,
        reason,
        trackName: track.track.name
      });

    } catch (error) {
      logger.error('Failed to auto-remove track:', error);
    }
  }

  broadcastQueueUpdate() {
    const queueData = {
      queue: this.queue,
      currentTrack: this.currentTrack,
      stats: this.getQueueStats()
    };

    io.emit('queue:updated', queueData);
  }

  getQueueStats() {
    const totalDuration = this.queue.reduce(
      (sum, item) => sum + item.track.duration_ms, 0
    );

    const userCounts = new Map();
    this.queue.forEach(item => {
      const count = userCounts.get(item.addedBy.id) || 0;
      userCounts.set(item.addedBy.id, count + 1);
    });

    return {
      totalTracks: this.queue.length,
      totalDuration,
      estimatedPlayTime: this.formatDuration(totalDuration),
      uniqueUsers: userCounts.size,
      topContributors: Array.from(userCounts.entries())
        .sort((a, b) => b[1] - a[1])
        .slice(0, 3)
    };
  }

  formatDuration(ms) {
    const minutes = Math.floor(ms / 60000);
    const hours = Math.floor(minutes / 60);
    
    if (hours > 0) {
      return `${hours}h ${minutes % 60}m`;
    }
    return `${minutes}m`;
  }

  startCleanupInterval() {
    // Nettoyage toutes les heures
    setInterval(() => {
      this.cleanup();
    }, 60 * 60 * 1000);
  }

  cleanup() {
    // Nettoyer les anciennes données
    const cutoff = Date.now() - (24 * 60 * 60 * 1000); // 24 heures
    
    this.history = this.history.filter(item => 
      new Date(item.addedAt).getTime() > cutoff
    );

    // Nettoyer le cache
    for (const [key, data] of this.trackCache) {
      if (data.timestamp < cutoff) {
        this.trackCache.delete(key);
      }
    }
  }

  generateQueueId() {
    return require('crypto').randomBytes(16).toString('hex');
  }
}

module.exports = new QueueManager();
```

## 🗳️ Système de vote avancé

### VotingSystem
```javascript
// server/queue/votingSystem.js
class VotingSystem {
  constructor() {
    this.voteWeights = new Map(); // userId -> weight (basé sur l'historique)
    this.voteHistory = new Map(); // userId -> votes history
  }

  createVoteObject() {
    return {
      up: 0,
      down: 0,
      score: 0,
      voters: [], // { userId, vote, timestamp, weight }
    };
  }

  processVote(currentVotes, userId, voteType) {
    // Vérifier si l'utilisateur a déjà voté
    const existingVoteIndex = currentVotes.voters.findIndex(v => v.userId === userId);
    
    if (existingVoteIndex !== -1) {
      // Retirer l'ancien vote
      const oldVote = currentVotes.voters[existingVoteIndex];
      this.removeVote(currentVotes, oldVote);
    }

    // Ajouter le nouveau vote si différent de null
    if (voteType === 'up' || voteType === 'down') {
      const weight = this.getUserVoteWeight(userId);
      const newVote = {
        userId,
        vote: voteType,
        timestamp: Date.now(),
        weight
      };

      currentVotes.voters.push(newVote);
      this.addVote(currentVotes, newVote);
    }

    // Mettre à jour l'historique de vote
    this.updateVoteHistory(userId, voteType);

    // Calculer le score final
    currentVotes.score = this.calculateWeightedScore(currentVotes);
    currentVotes.negativeScore = this.calculateNegativeScore(currentVotes);

    return {
      votes: currentVotes,
      score: currentVotes.score,
      negativeScore: currentVotes.negativeScore
    };
  }

  addVote(votes, vote) {
    if (vote.vote === 'up') {
      votes.up += vote.weight;
    } else if (vote.vote === 'down') {
      votes.down += vote.weight;
    }
  }

  removeVote(votes, vote) {
    if (vote.vote === 'up') {
      votes.up = Math.max(0, votes.up - vote.weight);
    } else if (vote.vote === 'down') {
      votes.down = Math.max(0, votes.down - vote.weight);
    }
  }

  getUserVoteWeight(userId) {
    // Poids basé sur l'historique de l'utilisateur
    let weight = this.voteWeights.get(userId);
    
    if (!weight) {
      weight = this.calculateUserWeight(userId);
      this.voteWeights.set(userId, weight);
    }
    
    return weight;
  }

  calculateUserWeight(userId) {
    const history = this.voteHistory.get(userId) || [];
    const baseWeight = 1.0;
    
    // Facteurs qui influencent le poids
    const factors = {
      participation: this.calculateParticipationFactor(history),
      consistency: this.calculateConsistencyFactor(history),
      recency: this.calculateRecencyFactor(history)
    };
    
    // Calcul du poids final
    const finalWeight = baseWeight * 
      factors.participation * 
      factors.consistency * 
      factors.recency;
    
    // Limiter entre 0.5 et 2.0
    return Math.max(0.5, Math.min(2.0, finalWeight));
  }

  calculateParticipationFactor(history) {
    // Plus l'utilisateur vote, plus son poids augmente (jusqu'à un plafond)
    const voteCount = history.length;
    const maxBonus = 1.5;
    const midPoint = 50; // 50 votes pour atteindre la moitié du bonus
    
    return 1 + (maxBonus - 1) * (voteCount / (voteCount + midPoint));
  }

  calculateConsistencyFactor(history) {
    if (history.length < 10) return 1.0;
    
    // Analyser la cohérence des votes (éviter les votes aléatoires)
    const recentVotes = history.slice(-20); // 20 derniers votes
    const upVotes = recentVotes.filter(v => v.vote === 'up').length;
    const downVotes = recentVotes.filter(v => v.vote === 'down').length;
    
    // Éviter les extrêmes (que des up ou que des down)
    const balance = Math.min(upVotes, downVotes) / Math.max(upVotes, downVotes, 1);
    
    return 0.8 + (balance * 0.4); // Entre 0.8 et 1.2
  }

  calculateRecencyFactor(history) {
    if (history.length === 0) return 1.0;
    
    const now = Date.now();
    const dayMs = 24 * 60 * 60 * 1000;
    const recentVotes = history.filter(v => (now - v.timestamp) < (7 * dayMs));
    
    // Bonus pour l'activité récente
    const recencyRatio = recentVotes.length / Math.min(history.length, 10);
    return 0.8 + (recencyRatio * 0.4); // Entre 0.8 et 1.2
  }

  calculateWeightedScore(votes) {
    return votes.up - votes.down;
  }

  calculateNegativeScore(votes) {
    // Compter uniquement les votes négatifs simples pour la suppression auto
    return votes.voters.filter(v => v.vote === 'down').length;
  }

  updateVoteHistory(userId, voteType) {
    let history = this.voteHistory.get(userId) || [];
    
    history.push({
      vote: voteType,
      timestamp: Date.now()
    });
    
    // Garder seulement les 100 derniers votes
    if (history.length > 100) {
      history = history.slice(-100);
    }
    
    this.voteHistory.set(userId, history);
    
    // Recalculer le poids si nécessaire
    if (history.length % 10 === 0) {
      const newWeight = this.calculateUserWeight(userId);
      this.voteWeights.set(userId, newWeight);
    }
  }

  getVoteAnalytics(userId) {
    const history = this.voteHistory.get(userId) || [];
    const weight = this.getUserVoteWeight(userId);
    
    return {
      totalVotes: history.length,
      weight,
      upVotes: history.filter(v => v.vote === 'up').length,
      downVotes: history.filter(v => v.vote === 'down').length,
      averageVotesPerDay: this.calculateAverageVotesPerDay(history),
      rank: this.getUserVoteRank(userId)
    };
  }

  calculateAverageVotesPerDay(history) {
    if (history.length === 0) return 0;
    
    const firstVote = history[0].timestamp;
    const lastVote = history[history.length - 1].timestamp;
    const daysDiff = Math.max(1, (lastVote - firstVote) / (24 * 60 * 60 * 1000));
    
    return history.length / daysDiff;
  }

  getUserVoteRank(userId) {
    const allWeights = Array.from(this.voteWeights.values()).sort((a, b) => b - a);
    const userWeight = this.getUserVoteWeight(userId);
    const rank = allWeights.indexOf(userWeight) + 1;
    
    return {
      rank,
      total: allWeights.length,
      percentile: ((allWeights.length - rank) / allWeights.length) * 100
    };
  }

  // Système de badges pour l'engagement
  getUserBadges(userId) {
    const analytics = this.getVoteAnalytics(userId);
    const badges = [];
    
    if (analytics.totalVotes >= 100) badges.push('🗳️ Voteur actif');
    if (analytics.totalVotes >= 500) badges.push('🏆 Super voteur');
    if (analytics.weight > 1.5) badges.push('⭐ Vote de qualité');
    if (analytics.rank.percentile >= 90) badges.push('👑 Top voteur');
    if (analytics.averageVotesPerDay >= 5) badges.push('🔥 Voteur quotidien');
    
    return badges;
  }
}

module.exports = VotingSystem;
```

## 📱 Version mobile responsive

### QueueComponent.mobile.js
```jsx
// client/src/components/QueueComponent.mobile.js
import React, { useState, useEffect } from 'react';
import { useSocket } from '../contexts/SocketContext';
import { Swiper, SwiperSlide } from 'swiper/react';
import { Virtual, Navigation } from 'swiper/modules';
import TrackItemMobile from './queue/TrackItemMobile';
import AddTrackSheet from './queue/AddTrackSheet';
import './QueueComponent.mobile.css';

const QueueComponentMobile = () => {
  const { socket } = useSocket();
  const [queue, setQueue] = useState([]);
  const [currentTrack, setCurrentTrack] = useState(null);
  const [showAddSheet, setShowAddSheet] = useState(false);
  const [swipeDirection, setSwipeDirection] = useState(null);

  useEffect(() => {
    if (!socket) return;

    socket.on('queue:updated', (data) => {
      setQueue(data.queue);
    });

    socket.on('queue:next_track', (data) => {
      setCurrentTrack(data.track);
    });

    return () => {
      socket.off('queue:updated');
      socket.off('queue:next_track');
    };
  }, [socket]);

  const handleSwipe = (direction, trackId) => {
    setSwipeDirection(direction);
    
    if (direction === 'left') {
      // Voter contre
      socket?.emit('queue:vote_track', { trackId, voteType: 'down' });
    } else if (direction === 'right') {
      // Voter pour
      socket?.emit('queue:vote_track', { trackId, voteType: 'up' });
    }
    
    setTimeout(() => setSwipeDirection(null), 300);
  };

  return (
    <div className="queue-mobile">
      <div className="queue-mobile-header">
        <h3>File d'attente</h3>
        <button 
          className="add-track-btn"
          onClick={() => setShowAddSheet(true)}
        >
          +
        </button>
      </div>

      {currentTrack && (
        <div className="current-track-mobile">
          <div className="current-track-info">
            <img 
              src={currentTrack.track.images?.[0]?.url}
              alt={currentTrack.track.name}
            />
            <div>
              <div className="track-name">{currentTrack.track.name}</div>
              <div className="track-artist">
                {currentTrack.track.artists.join(', ')}
              </div>
            </div>
          </div>
        </div>
      )}

      <div className="queue-mobile-list">
        {queue.length === 0 ? (
          <div className="empty-queue-mobile">
            <div className="empty-icon">🎵</div>
            <p>File d'attente vide</p>
            <button onClick={() => setShowAddSheet(true)}>
              Ajouter une chanson
            </button>
          </div>
        ) : (
          <Swiper
            modules={[Virtual, Navigation]}
            spaceBetween={8}
            slidesPerView="auto"
            virtual
            direction="vertical"
            className="queue-swiper"
          >
            {queue.map((track, index) => (
              <SwiperSlide key={track.id} virtualIndex={index}>
                <TrackItemMobile
                  track={track}
                  index={index}
                  onSwipe={handleSwipe}
                  swipeDirection={swipeDirection}
                />
              </SwiperSlide>
            ))}
          </Swiper>
        )}
      </div>

      {showAddSheet && (
        <AddTrackSheet
          onClose={() => setShowAddSheet(false)}
          onAddTrack={(track) => {
            socket?.emit('queue:add_track', { track });
            setShowAddSheet(false);
          }}
        />
      )}
    </div>
  );
};

export default QueueComponentMobile;
```

## 📊 Analytics et optimisation

### QueueAnalytics
```javascript
// server/analytics/queueAnalytics.js
class QueueAnalytics {
  constructor() {
    this.metrics = {
      tracksAdded: 0,
      tracksRemoved: 0,
      tracksSkipped: 0,
      votingActivity: new Map(),
      popularGenres: new Map(),
      peakQueueSize: 0,
      averageQueueSize: 0,
      userContributions: new Map()
    };
    
    this.hourlyStats = new Array(24).fill(0).map(() => ({
      tracksAdded: 0,
      votes: 0,
      activeUsers: new Set()
    }));
  }

  trackQueueAction(action, data) {
    const hour = new Date().getHours();
    
    switch (action) {
      case 'track_added':
        this.metrics.tracksAdded++;
        this.hourlyStats[hour].tracksAdded++;
        this.hourlyStats[hour].activeUsers.add(data.userId);
        this.trackUserContribution(data.userId, 'add');
        break;
        
      case 'track_removed':
        this.metrics.tracksRemoved++;
        break;
        
      case 'track_voted':
        const userVotes = this.metrics.votingActivity.get(data.userId) || 0;
        this.metrics.votingActivity.set(data.userId, userVotes + 1);
        this.hourlyStats[hour].votes++;
        break;
        
      case 'track_played':
        this.updateQueueSize(data.queueSize);
        break;
    }
  }

  trackUserContribution(userId, type) {
    const userStats = this.metrics.userContributions.get(userId) || {
      tracksAdded: 0,
      votes: 0,
      joinDate: Date.now()
    };
    
    if (type === 'add') {
      userStats.tracksAdded++;
    } else if (type === 'vote') {
      userStats.votes++;
    }
    
    this.metrics.userContributions.set(userId, userStats);
  }

  updateQueueSize(size) {
    this.metrics.peakQueueSize = Math.max(this.metrics.peakQueueSize, size);
    
    // Calcul de la moyenne mobile
    const currentAvg = this.metrics.averageQueueSize;
    this.metrics.averageQueueSize = (currentAvg * 0.9) + (size * 0.1);
  }

  getTopContributors(limit = 10) {
    return Array.from(this.metrics.userContributions.entries())
      .map(([userId, stats]) => ({
        userId,
        ...stats,
        score: stats.tracksAdded * 2 + stats.votes
      }))
      .sort((a, b) => b.score - a.score)
      .slice(0, limit);
  }

  getActivityReport() {
    const now = new Date();
    const activeHours = this.hourlyStats.filter(stat => stat.tracksAdded > 0);
    
    return {
      overview: {
        totalTracksAdded: this.metrics.tracksAdded,
        totalVotes: Array.from(this.metrics.votingActivity.values())
          .reduce((sum, votes) => sum + votes, 0),
        peakQueueSize: this.metrics.peakQueueSize,
        averageQueueSize: Math.round(this.metrics.averageQueueSize),
        activeHours: activeHours.length
      },
      hourlyBreakdown: this.hourlyStats.map((stat, hour) => ({
        hour,
        tracksAdded: stat.tracksAdded,
        votes: stat.votes,
        activeUsers: stat.activeUsers.size
      })),
      topContributors: this.getTopContributors(),
      predictions: this.generatePredictions()
    };
  }

  generatePredictions() {
    const currentHour = new Date().getHours();
    const historicalData = this.hourlyStats[currentHour];
    
    return {
      expectedTracksNextHour: Math.round(historicalData.tracksAdded * 1.2),
      expectedActiveUsers: Math.round(historicalData.activeUsers.size * 1.1),
      peakHours: this.hourlyStats
        .map((stat, hour) => ({ hour, activity: stat.tracksAdded + stat.votes }))
        .sort((a, b) => b.activity - a.activity)
        .slice(0, 3)
        .map(item => item.hour)
    };
  }

  generateRecommendations() {
    const report = this.getActivityReport();
    const recommendations = [];
    
    if (report.overview.averageQueueSize > 50) {
      recommendations.push({
        type: 'optimization',
        message: 'Queue size élevée - considérer une limite plus stricte'
      });
    }
    
    if (report.overview.totalVotes < report.overview.totalTracksAdded * 0.5) {
      recommendations.push({
        type: 'engagement',
        message: 'Peu de votes - encourager la participation'
      });
    }
    
    const activeHours = report.hourlyBreakdown.filter(h => h.activeUsers > 0).length;
    if (activeHours < 6) {
      recommendations.push({
        type: 'activity',
        message: 'Activité concentrée - élargir les heures d\'utilisation'
      });
    }
    
    return recommendations;
  }
}

module.exports = new QueueAnalytics();
```

## 📋 Checklist File d'attente collaborative

### Fonctionnalités principales
- [ ] Ajout de chansons avec validation
- [ ] Système de votes pondérés
- [ ] Réorganisation par drag & drop
- [ ] Suppression automatique basée sur les votes
- [ ] Historique et statistiques
- [ ] Limites par utilisateur configurables

### Interface utilisateur
- [ ] Liste interactive avec actions rapides
- [ ] Modal d'ajout avec recherche
- [ ] Affichage des votes en temps réel
- [ ] Indicateurs visuels (position, durée, votes)
- [ ] Version mobile avec swipe gestures

### Backend et synchronisation
- [ ] Persistence de la queue
- [ ] Gestion des permissions
- [ ] Analytics et métriques
- [ ] Rate limiting et validation
- [ ] Événements Socket.IO

### Performance et optimisation
- [ ] Pagination pour grandes queues
- [ ] Cache des métadonnées
- [ ] Nettoyage automatique
- [ ] Optimisation mobile
- [ ] Monitoring des performances

---

[← Retour à Chat temps réel](Chat-temps-reel) | [Retour au wiki](Home) | [Suivant : Interface responsive →](Interface-responsive)