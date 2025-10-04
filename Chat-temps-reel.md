# 💬 Chat temps réel

Guide complet du système de chat collaboratif en temps réel.

## 🏗️ Architecture du chat

### Vue d'ensemble
Le système de chat utilise Socket.IO pour la communication bidirectionnelle en temps réel entre tous les utilisateurs connectés. Il supporte les messages texte, les emojis, les mentions, et les notifications contextuelles.

```
┌─────────────────────────────────┐
│         Client React            │
│  ┌─────────────────────────────┐│
│  │      ChatComponent          ││ 
│  │  ├─ MessageList             ││
│  │  ├─ MessageInput            ││
│  │  ├─ EmojiPicker             ││
│  │  ├─ UserMentions            ││
│  │  └─ TypingIndicator         ││
│  └─────────────────────────────┘│
└─────────────────────────────────┘
              │ Socket.IO
              ▼
┌─────────────────────────────────┐
│        Server Node.js           │
│  ┌─────────────────────────────┐│
│  │       ChatManager           ││
│  │  ├─ MessageValidation       ││
│  │  ├─ SpamProtection          ││
│  │  ├─ UserMentions            ││
│  │  ├─ MessageHistory          ││
│  │  └─ ModerationTools         ││
│  └─────────────────────────────┘│
└─────────────────────────────────┘
```

## 💬 Composant Chat React

### ChatComponent principal
```jsx
// client/src/components/ChatComponent.js
import React, { useState, useEffect, useRef } from 'react';
import { useSocket } from '../contexts/SocketContext';
import { useAuth } from '../contexts/AuthContext';
import MessageList from './chat/MessageList';
import MessageInput from './chat/MessageInput';
import TypingIndicator from './chat/TypingIndicator';
import EmojiPicker from './chat/EmojiPicker';
import './ChatComponent.css';

const ChatComponent = () => {
  const { socket } = useSocket();
  const { user } = useAuth();
  const [messages, setMessages] = useState([]);
  const [typingUsers, setTypingUsers] = useState([]);
  const [showEmojiPicker, setShowEmojiPicker] = useState(false);
  const [unreadCount, setUnreadCount] = useState(0);
  const [isVisible, setIsVisible] = useState(true);
  const messagesEndRef = useRef(null);
  const inputRef = useRef(null);

  useEffect(() => {
    if (!socket) return;

    // Événements de chat
    socket.on('chat:new_message', handleNewMessage);
    socket.on('chat:message_deleted', handleMessageDeleted);
    socket.on('chat:message_edited', handleMessageEdited);
    socket.on('chat:user_typing', handleUserTyping);
    socket.on('chat:user_stopped_typing', handleUserStoppedTyping);
    socket.on('chat:message_history', handleMessageHistory);

    // Charger l'historique des messages
    socket.emit('chat:get_history', { limit: 50 });

    return () => {
      socket.off('chat:new_message');
      socket.off('chat:message_deleted');
      socket.off('chat:message_edited');
      socket.off('chat:user_typing');
      socket.off('chat:user_stopped_typing');
      socket.off('chat:message_history');
    };
  }, [socket]);

  useEffect(() => {
    scrollToBottom();
  }, [messages]);

  // Gestion de la visibilité pour le compteur de non-lus
  useEffect(() => {
    const handleVisibilityChange = () => {
      setIsVisible(!document.hidden);
      if (!document.hidden) {
        setUnreadCount(0);
      }
    };

    document.addEventListener('visibilitychange', handleVisibilityChange);
    return () => document.removeEventListener('visibilitychange', handleVisibilityChange);
  }, []);

  const handleNewMessage = (message) => {
    setMessages(prev => [...prev, message]);
    
    // Incrémenter le compteur si la page n'est pas visible
    if (!isVisible && message.user.id !== user.id) {
      setUnreadCount(prev => prev + 1);
      
      // Notification système si supportée
      if ('Notification' in window && Notification.permission === 'granted') {
        new Notification(`${message.user.display_name}`, {
          body: message.content,
          icon: message.user.images?.[0]?.url || '/logo192.png',
          tag: 'spotify-chat'
        });
      }
    }
  };

  const handleMessageDeleted = ({ messageId }) => {
    setMessages(prev => prev.filter(msg => msg.id !== messageId));
  };

  const handleMessageEdited = (editedMessage) => {
    setMessages(prev => prev.map(msg => 
      msg.id === editedMessage.id ? editedMessage : msg
    ));
  };

  const handleUserTyping = ({ user: typingUser }) => {
    if (typingUser.id !== user.id) {
      setTypingUsers(prev => {
        if (!prev.find(u => u.id === typingUser.id)) {
          return [...prev, typingUser];
        }
        return prev;
      });
    }
  };

  const handleUserStoppedTyping = ({ user: typingUser }) => {
    setTypingUsers(prev => prev.filter(u => u.id !== typingUser.id));
  };

  const handleMessageHistory = (history) => {
    setMessages(history);
  };

  const sendMessage = (content, type = 'message') => {
    if (!socket || !content.trim()) return;

    socket.emit('chat:send_message', {
      content: content.trim(),
      type
    });
  };

  const editMessage = (messageId, newContent) => {
    if (!socket) return;

    socket.emit('chat:edit_message', {
      messageId,
      content: newContent.trim()
    });
  };

  const deleteMessage = (messageId) => {
    if (!socket) return;

    socket.emit('chat:delete_message', { messageId });
  };

  const scrollToBottom = () => {
    messagesEndRef.current?.scrollIntoView({ behavior: 'smooth' });
  };

  const handleEmojiSelect = (emoji) => {
    if (inputRef.current) {
      const input = inputRef.current;
      const start = input.selectionStart;
      const end = input.selectionEnd;
      const currentValue = input.value;
      
      const newValue = currentValue.slice(0, start) + emoji + currentValue.slice(end);
      input.value = newValue;
      
      // Repositionner le curseur
      input.focus();
      input.setSelectionRange(start + emoji.length, start + emoji.length);
    }
    setShowEmojiPicker(false);
  };

  return (
    <div className="chat-component">
      <div className="chat-header">
        <h3>
          Chat 
          {unreadCount > 0 && (
            <span className="unread-badge">{unreadCount}</span>
          )}
        </h3>
        <button
          className="emoji-toggle"
          onClick={() => setShowEmojiPicker(!showEmojiPicker)}
        >
          😊
        </button>
      </div>

      {showEmojiPicker && (
        <EmojiPicker 
          onEmojiSelect={handleEmojiSelect}
          onClose={() => setShowEmojiPicker(false)}
        />
      )}

      <MessageList
        messages={messages}
        currentUser={user}
        onEditMessage={editMessage}
        onDeleteMessage={deleteMessage}
      />

      <TypingIndicator users={typingUsers} />

      <div ref={messagesEndRef} />

      <MessageInput
        ref={inputRef}
        onSendMessage={sendMessage}
        placeholder="Tapez votre message..."
      />
    </div>
  );
};

export default ChatComponent;
```

### MessageList avec gestion des types de messages
```jsx
// client/src/components/chat/MessageList.js
import React from 'react';
import MessageItem from './MessageItem';
import SystemMessage from './SystemMessage';
import './MessageList.css';

const MessageList = ({ messages, currentUser, onEditMessage, onDeleteMessage }) => {
  const renderMessage = (message) => {
    switch (message.type) {
      case 'system':
        return (
          <SystemMessage
            key={message.id}
            message={message}
          />
        );
      case 'user_joined':
        return (
          <SystemMessage
            key={message.id}
            message={message}
            icon="👋"
            className="user-event"
          />
        );
      case 'user_left':
        return (
          <SystemMessage
            key={message.id}
            message={message}
            icon="👋"
            className="user-event"
          />
        );
      case 'track_added':
        return (
          <SystemMessage
            key={message.id}
            message={message}
            icon="🎵"
            className="track-event"
          />
        );
      case 'track_skipped':
        return (
          <SystemMessage
            key={message.id}
            message={message}
            icon="⏭️"
            className="track-event"
          />
        );
      default:
        return (
          <MessageItem
            key={message.id}
            message={message}
            isOwn={message.user.id === currentUser.id}
            onEdit={onEditMessage}
            onDelete={onDeleteMessage}
          />
        );
    }
  };

  return (
    <div className="message-list">
      {messages.length === 0 ? (
        <div className="no-messages">
          <p>Aucun message pour le moment...</p>
          <p>Soyez le premier à dire quelque chose ! 👋</p>
        </div>
      ) : (
        messages.map(renderMessage)
      )}
    </div>
  );
};

export default MessageList;
```

### MessageItem avec mentions et réactions
```jsx
// client/src/components/chat/MessageItem.js
import React, { useState } from 'react';
import { formatDistanceToNow } from 'date-fns';
import { fr } from 'date-fns/locale';
import UserMention from './UserMention';
import MessageReactions from './MessageReactions';
import './MessageItem.css';

const MessageItem = ({ message, isOwn, onEdit, onDelete }) => {
  const [showActions, setShowActions] = useState(false);
  const [isEditing, setIsEditing] = useState(false);
  const [editContent, setEditContent] = useState(message.content);

  const handleEdit = () => {
    if (editContent.trim() !== message.content) {
      onEdit(message.id, editContent);
    }
    setIsEditing(false);
  };

  const handleKeyPress = (e) => {
    if (e.key === 'Enter' && !e.shiftKey) {
      e.preventDefault();
      handleEdit();
    } else if (e.key === 'Escape') {
      setIsEditing(false);
      setEditContent(message.content);
    }
  };

  const renderContent = () => {
    if (isEditing) {
      return (
        <textarea
          value={editContent}
          onChange={(e) => setEditContent(e.target.value)}
          onKeyDown={handleKeyPress}
          onBlur={handleEdit}
          className="edit-input"
          autoFocus
        />
      );
    }

    // Parser le contenu pour les mentions et emojis
    return parseMessageContent(message.content);
  };

  const parseMessageContent = (content) => {
    // Regex pour détecter les mentions @username
    const mentionRegex = /@(\w+)/g;
    const parts = content.split(mentionRegex);
    
    return parts.map((part, index) => {
      if (index % 2 === 1) {
        // C'est une mention
        return (
          <UserMention
            key={index}
            username={part}
            className="mention"
          />
        );
      }
      return part;
    });
  };

  return (
    <div 
      className={`message-item ${isOwn ? 'own-message' : ''}`}
      onMouseEnter={() => setShowActions(true)}
      onMouseLeave={() => setShowActions(false)}
    >
      <div className="message-avatar">
        <img
          src={message.user.images?.[0]?.url || '/default-avatar.png'}
          alt={message.user.display_name}
          loading="lazy"
        />
      </div>

      <div className="message-content">
        <div className="message-header">
          <span className="message-author">
            {message.user.display_name}
          </span>
          <span className="message-time">
            {formatDistanceToNow(new Date(message.timestamp), {
              addSuffix: true,
              locale: fr
            })}
          </span>
          {message.edited && (
            <span className="message-edited">(modifié)</span>
          )}
        </div>

        <div className="message-text">
          {renderContent()}
        </div>

        <MessageReactions
          messageId={message.id}
          reactions={message.reactions || []}
        />
      </div>

      {showActions && isOwn && (
        <div className="message-actions">
          <button
            onClick={() => setIsEditing(true)}
            className="action-edit"
            title="Modifier"
          >
            ✏️
          </button>
          <button
            onClick={() => onDelete(message.id)}
            className="action-delete"
            title="Supprimer"
          >
            🗑️
          </button>
        </div>
      )}
    </div>
  );
};

export default MessageItem;
```

### MessageInput avec autocomplétion
```jsx
// client/src/components/chat/MessageInput.js
import React, { useState, useRef, forwardRef, useImperativeHandle } from 'react';
import { useSocket } from '../../contexts/SocketContext';
import UserSuggestions from './UserSuggestions';
import './MessageInput.css';

const MessageInput = forwardRef(({ onSendMessage, placeholder }, ref) => {
  const { socket } = useSocket();
  const [content, setContent] = useState('');
  const [suggestions, setSuggestions] = useState([]);
  const [showSuggestions, setShowSuggestions] = useState(false);
  const [cursorPosition, setCursorPosition] = useState(0);
  const inputRef = useRef(null);
  const typingTimeoutRef = useRef(null);
  const isTypingRef = useRef(false);

  useImperativeHandle(ref, () => inputRef.current);

  const handleSubmit = (e) => {
    e.preventDefault();
    
    if (content.trim()) {
      onSendMessage(content);
      setContent('');
      stopTyping();
    }
  };

  const handleChange = (e) => {
    const newContent = e.target.value;
    setContent(newContent);
    setCursorPosition(e.target.selectionStart);

    // Détecter les mentions
    checkForMentions(newContent, e.target.selectionStart);

    // Gérer l'indicateur de frappe
    handleTyping();
  };

  const checkForMentions = (text, position) => {
    const beforeCursor = text.slice(0, position);
    const mentionMatch = beforeCursor.match(/@(\w*)$/);
    
    if (mentionMatch) {
      const query = mentionMatch[1].toLowerCase();
      // Récupérer la liste des utilisateurs connectés
      socket?.emit('chat:get_users_for_mention', { query });
      setShowSuggestions(true);
    } else {
      setShowSuggestions(false);
      setSuggestions([]);
    }
  };

  const handleTyping = () => {
    if (!isTypingRef.current) {
      socket?.emit('chat:typing_start');
      isTypingRef.current = true;
    }

    // Réinitialiser le timeout
    if (typingTimeoutRef.current) {
      clearTimeout(typingTimeoutRef.current);
    }

    typingTimeoutRef.current = setTimeout(() => {
      stopTyping();
    }, 3000);
  };

  const stopTyping = () => {
    if (isTypingRef.current) {
      socket?.emit('chat:typing_stop');
      isTypingRef.current = false;
    }
    
    if (typingTimeoutRef.current) {
      clearTimeout(typingTimeoutRef.current);
    }
  };

  const selectSuggestion = (user) => {
    const beforeCursor = content.slice(0, cursorPosition);
    const afterCursor = content.slice(cursorPosition);
    const mentionMatch = beforeCursor.match(/(.*)@\w*$/);
    
    if (mentionMatch) {
      const newContent = mentionMatch[1] + `@${user.display_name} ` + afterCursor;
      setContent(newContent);
      
      // Positionner le curseur après la mention
      setTimeout(() => {
        const newPosition = mentionMatch[1].length + user.display_name.length + 2;
        inputRef.current?.setSelectionRange(newPosition, newPosition);
      }, 0);
    }
    
    setShowSuggestions(false);
    setSuggestions([]);
  };

  const handleKeyDown = (e) => {
    if (e.key === 'Enter' && !e.shiftKey) {
      e.preventDefault();
      handleSubmit(e);
    } else if (e.key === 'Escape' && showSuggestions) {
      setShowSuggestions(false);
    }
  };

  // Écouter les suggestions d'utilisateurs
  React.useEffect(() => {
    if (!socket) return;

    const handleUserSuggestions = (users) => {
      setSuggestions(users);
    };

    socket.on('chat:user_suggestions', handleUserSuggestions);
    
    return () => {
      socket.off('chat:user_suggestions', handleUserSuggestions);
      stopTyping();
    };
  }, [socket]);

  return (
    <div className="message-input-container">
      {showSuggestions && suggestions.length > 0 && (
        <UserSuggestions
          suggestions={suggestions}
          onSelect={selectSuggestion}
          onClose={() => setShowSuggestions(false)}
        />
      )}
      
      <form onSubmit={handleSubmit} className="message-input-form">
        <textarea
          ref={inputRef}
          value={content}
          onChange={handleChange}
          onKeyDown={handleKeyDown}
          placeholder={placeholder}
          className="message-input"
          rows={1}
          maxLength={500}
        />
        <button
          type="submit"
          disabled={!content.trim()}
          className="send-button"
        >
          📤
        </button>
      </form>
    </div>
  );
});

MessageInput.displayName = 'MessageInput';

export default MessageInput;
```

## 🛡️ Protection anti-spam côté serveur

### Système de rate limiting avancé
```javascript
// server/chat/spamProtection.js
class SpamProtection {
  constructor() {
    this.userLimits = new Map(); // userId -> limitData
    this.globalLimits = new Map(); // action -> limitData
    this.suspiciousPatterns = [
      /(.)\1{10,}/, // Répétition excessive de caractères
      /[A-Z]{20,}/, // Texte en majuscules excessif
      /(.{1,10})\1{5,}/, // Répétition de patterns
    ];
    this.bannedPhrases = new Set([
      'spam', 'flood', 'advertisement'
    ]);
  }

  checkRateLimit(userId, action = 'message') {
    const now = Date.now();
    const windowMs = this.getWindowMs(action);
    const maxRequests = this.getMaxRequests(action);

    if (!this.userLimits.has(userId)) {
      this.userLimits.set(userId, new Map());
    }

    const userLimits = this.userLimits.get(userId);
    const actionData = userLimits.get(action) || {
      count: 0,
      resetTime: now + windowMs,
      violations: 0
    };

    // Réinitialiser si la fenêtre est expirée
    if (now > actionData.resetTime) {
      actionData.count = 0;
      actionData.resetTime = now + windowMs;
    }

    // Vérifier la limite
    if (actionData.count >= maxRequests) {
      actionData.violations++;
      userLimits.set(action, actionData);

      // Suspension temporaire si trop de violations
      if (actionData.violations >= 3) {
        this.suspendUser(userId, windowMs * 2);
      }

      return {
        allowed: false,
        reason: 'Rate limit exceeded',
        resetTime: actionData.resetTime,
        violations: actionData.violations
      };
    }

    actionData.count++;
    userLimits.set(action, actionData);

    return { allowed: true };
  }

  validateContent(content, userId) {
    const issues = [];

    // Vérifier la longueur
    if (content.length > 500) {
      issues.push('Message trop long');
    }

    // Vérifier les patterns suspects
    for (const pattern of this.suspiciousPatterns) {
      if (pattern.test(content)) {
        issues.push('Pattern suspect détecté');
        break;
      }
    }

    // Vérifier les phrases bannies
    const lowerContent = content.toLowerCase();
    for (const phrase of this.bannedPhrases) {
      if (lowerContent.includes(phrase)) {
        issues.push('Contenu interdit');
        break;
      }
    }

    // Vérifier la duplication récente
    if (this.isDuplicateMessage(userId, content)) {
      issues.push('Message dupliqué');
    }

    return {
      valid: issues.length === 0,
      issues,
      sanitized: this.sanitizeContent(content)
    };
  }

  isDuplicateMessage(userId, content) {
    const userLimits = this.userLimits.get(userId);
    if (!userLimits) return false;

    const recentMessages = userLimits.get('recent_messages') || [];
    const normalizedContent = content.toLowerCase().trim();

    return recentMessages.some(msg => 
      msg.content === normalizedContent && 
      Date.now() - msg.timestamp < 60000 // 1 minute
    );
  }

  sanitizeContent(content) {
    return content
      .replace(/</g, '&lt;')
      .replace(/>/g, '&gt;')
      .replace(/"/g, '&quot;')
      .replace(/'/g, '&#x27;')
      .trim();
  }

  recordMessage(userId, content) {
    if (!this.userLimits.has(userId)) {
      this.userLimits.set(userId, new Map());
    }

    const userLimits = this.userLimits.get(userId);
    const recentMessages = userLimits.get('recent_messages') || [];
    
    recentMessages.push({
      content: content.toLowerCase().trim(),
      timestamp: Date.now()
    });

    // Garder seulement les 10 derniers messages
    if (recentMessages.length > 10) {
      recentMessages.shift();
    }

    userLimits.set('recent_messages', recentMessages);
  }

  suspendUser(userId, durationMs) {
    const userLimits = this.userLimits.get(userId);
    if (userLimits) {
      userLimits.set('suspended_until', Date.now() + durationMs);
    }

    // Notifier les administrateurs
    this.notifyModerators('user_suspended', {
      userId,
      duration: durationMs,
      reason: 'Spam protection'
    });
  }

  isUserSuspended(userId) {
    const userLimits = this.userLimits.get(userId);
    if (!userLimits) return false;

    const suspendedUntil = userLimits.get('suspended_until');
    return suspendedUntil && Date.now() < suspendedUntil;
  }

  getWindowMs(action) {
    const windows = {
      message: 60000, // 1 minute
      mention: 30000, // 30 secondes
      emoji: 10000    // 10 secondes
    };
    return windows[action] || 60000;
  }

  getMaxRequests(action) {
    const limits = {
      message: 20,    // 20 messages par minute
      mention: 5,     // 5 mentions par 30 secondes
      emoji: 10       // 10 émojis par 10 secondes
    };
    return limits[action] || 10;
  }

  notifyModerators(event, data) {
    // Envoyer notification aux modérateurs/admins
    io.to('moderators').emit('moderation:alert', {
      event,
      data,
      timestamp: Date.now()
    });
  }

  // Nettoyage périodique
  cleanup() {
    const now = Date.now();
    const cleanupAge = 24 * 60 * 60 * 1000; // 24 heures

    for (const [userId, userLimits] of this.userLimits) {
      for (const [action, data] of userLimits) {
        if (data.resetTime && now - data.resetTime > cleanupAge) {
          userLimits.delete(action);
        }
      }

      if (userLimits.size === 0) {
        this.userLimits.delete(userId);
      }
    }
  }
}

module.exports = new SpamProtection();
```

## 🎨 Personnalisation et thèmes

### Système de thèmes pour le chat
```css
/* client/src/components/ChatComponent.css */
.chat-component {
  display: flex;
  flex-direction: column;
  height: 100%;
  background: var(--chat-bg, #1a1a1a);
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
}

.chat-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 20px;
  background: var(--chat-header-bg, #2a2a2a);
  border-bottom: 1px solid var(--chat-border, #333);
}

.chat-header h3 {
  margin: 0;
  color: var(--chat-text, #ffffff);
  display: flex;
  align-items: center;
  gap: 8px;
}

.unread-badge {
  background: var(--accent-color, #1db954);
  color: white;
  border-radius: 50%;
  padding: 2px 6px;
  font-size: 0.75rem;
  min-width: 18px;
  text-align: center;
}

.message-list {
  flex: 1;
  overflow-y: auto;
  padding: 16px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.message-item {
  display: flex;
  gap: 12px;
  padding: 8px 12px;
  border-radius: 8px;
  transition: background-color 0.2s;
}

.message-item:hover {
  background: var(--chat-hover-bg, rgba(255, 255, 255, 0.05));
}

.message-item.own-message {
  margin-left: 40px;
}

.message-item.own-message .message-content {
  background: var(--own-message-bg, #1db954);
  border-radius: 18px 18px 4px 18px;
  padding: 12px 16px;
}

.message-avatar img {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  object-fit: cover;
}

.message-content {
  flex: 1;
  min-width: 0;
}

.message-header {
  display: flex;
  align-items: baseline;
  gap: 8px;
  margin-bottom: 4px;
}

.message-author {
  font-weight: 600;
  color: var(--chat-author-color, #1db954);
  font-size: 0.875rem;
}

.message-time {
  font-size: 0.75rem;
  color: var(--chat-muted-text, #888);
}

.message-edited {
  font-size: 0.75rem;
  color: var(--chat-muted-text, #888);
  font-style: italic;
}

.message-text {
  color: var(--chat-text, #ffffff);
  line-height: 1.4;
  word-wrap: break-word;
}

.mention {
  background: var(--mention-bg, rgba(29, 185, 84, 0.2));
  color: var(--mention-color, #1db954);
  padding: 2px 4px;
  border-radius: 4px;
  font-weight: 500;
}

.no-messages {
  text-align: center;
  color: var(--chat-muted-text, #888);
  padding: 40px 20px;
}

.no-messages p:first-child {
  font-size: 1.1rem;
  margin-bottom: 8px;
}

/* Thème sombre (par défaut) */
:root {
  --chat-bg: #1a1a1a;
  --chat-header-bg: #2a2a2a;
  --chat-border: #333;
  --chat-text: #ffffff;
  --chat-author-color: #1db954;
  --chat-muted-text: #888;
  --chat-hover-bg: rgba(255, 255, 255, 0.05);
  --own-message-bg: #1db954;
  --mention-bg: rgba(29, 185, 84, 0.2);
  --mention-color: #1db954;
  --accent-color: #1db954;
}

/* Thème clair */
[data-theme="light"] {
  --chat-bg: #ffffff;
  --chat-header-bg: #f5f5f5;
  --chat-border: #e0e0e0;
  --chat-text: #333333;
  --chat-author-color: #1db954;
  --chat-muted-text: #666;
  --chat-hover-bg: rgba(0, 0, 0, 0.05);
  --own-message-bg: #1db954;
  --mention-bg: rgba(29, 185, 84, 0.1);
  --mention-color: #1db954;
}

/* Thème Spotify */
[data-theme="spotify"] {
  --chat-bg: #121212;
  --chat-header-bg: #1f1f1f;
  --chat-border: #2a2a2a;
  --chat-text: #ffffff;
  --chat-author-color: #1ed760;
  --chat-muted-text: #b3b3b3;
  --chat-hover-bg: rgba(255, 255, 255, 0.1);
  --own-message-bg: #1ed760;
  --mention-bg: rgba(30, 215, 96, 0.2);
  --mention-color: #1ed760;
  --accent-color: #1ed760;
}
```

## 📱 Version mobile responsive

### ChatComponent.mobile.js
```jsx
// client/src/components/ChatComponent.mobile.js
import React, { useState, useEffect } from 'react';
import { useSocket } from '../contexts/SocketContext';
import { useSwipeable } from 'react-swipeable';
import './ChatComponent.mobile.css';

const ChatComponentMobile = () => {
  const { socket } = useSocket();
  const [isOpen, setIsOpen] = useState(false);
  const [messages, setMessages] = useState([]);
  const [newMessage, setNewMessage] = useState('');
  const [unreadCount, setUnreadCount] = useState(0);

  const swipeHandlers = useSwipeable({
    onSwipedUp: () => setIsOpen(true),
    onSwipedDown: () => setIsOpen(false),
    preventDefaultTouchmoveEvent: true,
    trackMouse: true
  });

  useEffect(() => {
    if (!socket) return;

    socket.on('chat:new_message', (message) => {
      setMessages(prev => [...prev, message]);
      if (!isOpen) {
        setUnreadCount(prev => prev + 1);
      }
    });

    return () => {
      socket.off('chat:new_message');
    };
  }, [socket, isOpen]);

  useEffect(() => {
    if (isOpen) {
      setUnreadCount(0);
    }
  }, [isOpen]);

  const sendMessage = () => {
    if (newMessage.trim() && socket) {
      socket.emit('chat:send_message', {
        content: newMessage.trim(),
        type: 'message'
      });
      setNewMessage('');
    }
  };

  return (
    <div className={`chat-mobile ${isOpen ? 'open' : 'closed'}`}>
      <div className="chat-mobile-handle" {...swipeHandlers}>
        <div className="handle-bar" />
        <div className="chat-preview">
          <span>Chat</span>
          {unreadCount > 0 && (
            <span className="unread-count">{unreadCount}</span>
          )}
        </div>
      </div>

      <div className="chat-mobile-content">
        <div className="messages-mobile">
          {messages.map((message) => (
            <div key={message.id} className="message-mobile">
              <div className="message-mobile-header">
                <span className="author">{message.user.display_name}</span>
                <span className="time">
                  {new Date(message.timestamp).toLocaleTimeString()}
                </span>
              </div>
              <div className="message-mobile-content">
                {message.content}
              </div>
            </div>
          ))}
        </div>

        <div className="input-mobile">
          <input
            type="text"
            value={newMessage}
            onChange={(e) => setNewMessage(e.target.value)}
            onKeyPress={(e) => e.key === 'Enter' && sendMessage()}
            placeholder="Tapez votre message..."
            className="message-input-mobile"
          />
          <button onClick={sendMessage} className="send-button-mobile">
            📤
          </button>
        </div>
      </div>
    </div>
  );
};

export default ChatComponentMobile;
```

## 📊 Analytics et modération

### Statistiques de chat
```javascript
// server/analytics/chatAnalytics.js
class ChatAnalytics {
  constructor() {
    this.stats = {
      totalMessages: 0,
      messagesByUser: new Map(),
      messagesByHour: new Array(24).fill(0),
      popularWords: new Map(),
      averageMessageLength: 0,
      emotionsAnalysis: new Map()
    };
  }

  trackMessage(message) {
    this.stats.totalMessages++;
    
    // Messages par utilisateur
    const userCount = this.stats.messagesByUser.get(message.user.id) || 0;
    this.stats.messagesByUser.set(message.user.id, userCount + 1);
    
    // Messages par heure
    const hour = new Date(message.timestamp).getHours();
    this.stats.messagesByHour[hour]++;
    
    // Analyse des mots
    this.analyzeWords(message.content);
    
    // Longueur moyenne
    this.updateAverageLength(message.content);
    
    // Analyse d'émotion simple
    this.analyzeEmotion(message.content);
  }

  analyzeWords(content) {
    const words = content.toLowerCase()
      .replace(/[^\w\s]/g, '')
      .split(/\s+/)
      .filter(word => word.length > 2);
    
    words.forEach(word => {
      const count = this.stats.popularWords.get(word) || 0;
      this.stats.popularWords.set(word, count + 1);
    });
  }

  updateAverageLength(content) {
    const currentTotal = this.stats.averageMessageLength * (this.stats.totalMessages - 1);
    this.stats.averageMessageLength = (currentTotal + content.length) / this.stats.totalMessages;
  }

  analyzeEmotion(content) {
    const emotions = {
      happy: /😊|😄|😃|🎉|❤️|😍/g,
      sad: /😢|😭|💔|😞/g,
      angry: /😡|🤬|😠/g,
      surprised: /😮|😲|🤯/g
    };

    Object.entries(emotions).forEach(([emotion, regex]) => {
      const matches = content.match(regex);
      if (matches) {
        const count = this.stats.emotionsAnalysis.get(emotion) || 0;
        this.stats.emotionsAnalysis.set(emotion, count + matches.length);
      }
    });
  }

  getTopUsers(limit = 10) {
    return Array.from(this.stats.messagesByUser.entries())
      .sort((a, b) => b[1] - a[1])
      .slice(0, limit);
  }

  getPopularWords(limit = 20) {
    return Array.from(this.stats.popularWords.entries())
      .sort((a, b) => b[1] - a[1])
      .slice(0, limit);
  }

  getHourlyActivity() {
    return this.stats.messagesByHour.map((count, hour) => ({
      hour,
      count,
      percentage: (count / this.stats.totalMessages) * 100
    }));
  }

  generateReport() {
    return {
      overview: {
        totalMessages: this.stats.totalMessages,
        averageLength: Math.round(this.stats.averageMessageLength),
        activeUsers: this.stats.messagesByUser.size
      },
      topUsers: this.getTopUsers(),
      popularWords: this.getPopularWords(),
      hourlyActivity: this.getHourlyActivity(),
      emotions: Object.fromEntries(this.stats.emotionsAnalysis)
    };
  }
}

module.exports = new ChatAnalytics();
```

## 📋 Checklist Chat temps réel

### Fonctionnalités principales
- [ ] Messages en temps réel avec Socket.IO
- [ ] Indicateurs de frappe
- [ ] Mentions d'utilisateurs avec autocomplete
- [ ] Historique des messages persistant
- [ ] Édition et suppression de messages
- [ ] Réactions aux messages (émojis)

### Sécurité et modération
- [ ] Protection anti-spam configurée
- [ ] Rate limiting par utilisateur
- [ ] Filtrage de contenu automatique
- [ ] Système de suspension temporaire
- [ ] Logs de modération

### Interface utilisateur
- [ ] Design responsive (desktop/mobile)
- [ ] Thèmes multiples
- [ ] Notifications push
- [ ] Compteur de messages non lus
- [ ] Scroll automatique

### Performance
- [ ] Pagination des messages
- [ ] Nettoyage automatique de l'historique
- [ ] Optimisation mobile
- [ ] Compression des images/avatars

---

[← Retour à Multi-utilisateurs](Multi-utilisateurs) | [Retour au wiki](Home) | [Suivant : File d'attente collaborative →](File-attente-collaborative)