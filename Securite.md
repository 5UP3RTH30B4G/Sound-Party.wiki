# 🔒 Sécurité

Guide complet des mesures de sécurité implémentées dans Spotify Connect.

## 🏗️ Architecture de sécurité

### Vue d'ensemble
Spotify Connect implémente une approche de sécurité multicouche pour protéger les données utilisateurs, les sessions et les communications. La sécurité couvre l'authentification, l'autorisation, la protection des données et la prévention des attaques.

```
┌─────────────────────────────────────┐
│            Client React             │
│  ┌─────────────────────────────────┐│
│  │      Sécurité Frontend          ││
│  │  ├─ Token Management            ││
│  │  ├─ HTTPS Enforcement           ││
│  │  ├─ Input Validation            ││
│  │  ├─ XSS Protection              ││
│  │  └─ CSRF Protection             ││
│  └─────────────────────────────────┘│
└─────────────────────────────────────┘
              │ HTTPS/WSS
              ▼
┌─────────────────────────────────────┐
│        Server Node.js               │
│  ┌─────────────────────────────────┐│
│  │      Sécurité Backend           ││
│  │  ├─ OAuth 2.0 / PKCE            ││
│  │  ├─ Session Management          ││
│  │  ├─ Rate Limiting               ││
│  │  ├─ Input Sanitization          ││
│  │  ├─ SQL Injection Prevention    ││
│  │  ├─ CORS Configuration          ││
│  │  └─ Security Headers            ││
│  └─────────────────────────────────┘│
└─────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────┐
│       Infrastructure               │
│  ├─ SSL/TLS Termination             │
│  ├─ Firewall Rules                  │
│  ├─ DDoS Protection                 │
│  └─ Security Monitoring             │
└─────────────────────────────────────┘
```

## 🔐 Authentification et autorisation

### OAuth 2.0 avec PKCE
```javascript
// server/auth/spotifyAuth.js
const crypto = require('crypto');
const querystring = require('querystring');

class SpotifyAuth {
  constructor() {
    this.client_id = process.env.SPOTIFY_CLIENT_ID;
    this.client_secret = process.env.SPOTIFY_CLIENT_SECRET;
    this.redirect_uri = process.env.SPOTIFY_REDIRECT_URI;
    this.scopes = [
      'user-read-private',
      'user-read-email',
      'user-read-playback-state',
      'user-modify-playback-state',
      'user-read-currently-playing',
      'streaming',
      'user-library-read',
      'user-library-modify',
      'playlist-read-private',
      'playlist-modify-public',
      'playlist-modify-private'
    ];
  }

  // Génération d'un code challenge PKCE
  generatePKCE() {
    const codeVerifier = crypto.randomBytes(32).toString('base64url');
    const codeChallenge = crypto
      .createHash('sha256')
      .update(codeVerifier)
      .digest('base64url');

    return {
      codeVerifier,
      codeChallenge,
      codeChallengeMethod: 'S256'
    };
  }

  // URL d'autorisation sécurisée
  getAuthURL(state) {
    const pkce = this.generatePKCE();
    
    // Stocker le code verifier de manière sécurisée (Redis recommandé)
    this.storePKCEVerifier(state, pkce.codeVerifier);

    const params = {
      response_type: 'code',
      client_id: this.client_id,
      scope: this.scopes.join(' '),
      redirect_uri: this.redirect_uri,
      state: state,
      code_challenge: pkce.codeChallenge,
      code_challenge_method: pkce.codeChallengeMethod,
      show_dialog: true // Force l'affichage du dialogue de consent
    };

    return `https://accounts.spotify.com/authorize?${querystring.stringify(params)}`;
  }

  // Échange de code sécurisé
  async exchangeCodeForTokens(code, state) {
    try {
      // Récupérer et valider le code verifier
      const codeVerifier = await this.getPKCEVerifier(state);
      if (!codeVerifier) {
        throw new Error('Invalid state or expired PKCE verifier');
      }

      const tokenParams = {
        grant_type: 'authorization_code',
        code: code,
        redirect_uri: this.redirect_uri,
        client_id: this.client_id,
        code_verifier: codeVerifier
      };

      const response = await fetch('https://accounts.spotify.com/api/token', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/x-www-form-urlencoded',
          'Authorization': `Basic ${Buffer.from(
            `${this.client_id}:${this.client_secret}`
          ).toString('base64')}`
        },
        body: querystring.stringify(tokenParams)
      });

      if (!response.ok) {
        const error = await response.json();
        throw new Error(`Token exchange failed: ${error.error_description}`);
      }

      const tokens = await response.json();
      
      // Valider les tokens
      const validatedTokens = await this.validateTokens(tokens);
      
      // Nettoyer le code verifier
      await this.cleanupPKCEVerifier(state);

      return validatedTokens;

    } catch (error) {
      logger.error('Token exchange failed:', error);
      throw error;
    }
  }

  // Validation des tokens
  async validateTokens(tokens) {
    // Vérifier la structure des tokens
    if (!tokens.access_token || !tokens.refresh_token) {
      throw new Error('Invalid token structure');
    }

    // Vérifier la validité du token auprès de Spotify
    try {
      const userResponse = await fetch('https://api.spotify.com/v1/me', {
        headers: {
          'Authorization': `Bearer ${tokens.access_token}`
        }
      });

      if (!userResponse.ok) {
        throw new Error('Invalid access token');
      }

      const userData = await userResponse.json();
      
      return {
        ...tokens,
        expires_at: Date.now() + (tokens.expires_in * 1000),
        user: userData,
        validated_at: Date.now()
      };

    } catch (error) {
      throw new Error('Token validation failed');
    }
  }

  // Renouvellement sécurisé des tokens
  async refreshToken(refreshToken) {
    try {
      const refreshParams = {
        grant_type: 'refresh_token',
        refresh_token: refreshToken,
        client_id: this.client_id
      };

      const response = await fetch('https://accounts.spotify.com/api/token', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/x-www-form-urlencoded',
          'Authorization': `Basic ${Buffer.from(
            `${this.client_id}:${this.client_secret}`
          ).toString('base64')}`
        },
        body: querystring.stringify(refreshParams)
      });

      if (!response.ok) {
        const error = await response.json();
        throw new Error(`Token refresh failed: ${error.error_description}`);
      }

      const newTokens = await response.json();
      
      return {
        ...newTokens,
        expires_at: Date.now() + (newTokens.expires_in * 1000),
        refresh_token: newTokens.refresh_token || refreshToken, // Spotify peut ne pas renvoyer un nouveau refresh token
        refreshed_at: Date.now()
      };

    } catch (error) {
      logger.error('Token refresh failed:', error);
      throw error;
    }
  }

  // Stockage sécurisé des code verifiers (Redis recommandé)
  async storePKCEVerifier(state, codeVerifier) {
    // Implémentation avec Redis pour la production
    if (process.env.REDIS_URL) {
      const redis = require('redis').createClient(process.env.REDIS_URL);
      await redis.setex(`pkce:${state}`, 600, codeVerifier); // 10 minutes TTL
      await redis.quit();
    } else {
      // Fallback en mémoire pour le développement
      this._memoryStore = this._memoryStore || new Map();
      this._memoryStore.set(state, {
        codeVerifier,
        expires: Date.now() + (10 * 60 * 1000) // 10 minutes
      });
    }
  }

  async getPKCEVerifier(state) {
    if (process.env.REDIS_URL) {
      const redis = require('redis').createClient(process.env.REDIS_URL);
      const verifier = await redis.get(`pkce:${state}`);
      await redis.quit();
      return verifier;
    } else {
      const stored = this._memoryStore?.get(state);
      if (stored && stored.expires > Date.now()) {
        return stored.codeVerifier;
      }
      return null;
    }
  }

  async cleanupPKCEVerifier(state) {
    if (process.env.REDIS_URL) {
      const redis = require('redis').createClient(process.env.REDIS_URL);
      await redis.del(`pkce:${state}`);
      await redis.quit();
    } else {
      this._memoryStore?.delete(state);
    }
  }

  // Génération d'état sécurisé
  generateSecureState() {
    return crypto.randomBytes(32).toString('hex');
  }

  // Validation d'état
  validateState(receivedState, expectedState) {
    return crypto.timingSafeEqual(
      Buffer.from(receivedState, 'hex'),
      Buffer.from(expectedState, 'hex')
    );
  }
}

module.exports = new SpotifyAuth();
```

### Gestion sécurisée des sessions
```javascript
// server/auth/sessionSecurity.js
const crypto = require('crypto');
const jwt = require('jsonwebtoken');

class SessionSecurity {
  constructor() {
    this.jwtSecret = process.env.JWT_SECRET || crypto.randomBytes(64).toString('hex');
    this.sessionTimeout = 24 * 60 * 60 * 1000; // 24 heures
    this.refreshThreshold = 2 * 60 * 60 * 1000; // 2 heures avant expiration
  }

  // Création de token JWT sécurisé
  createSecureToken(user, sessionData) {
    const payload = {
      sub: user.id, // Subject
      iss: 'spotify-connect', // Issuer
      aud: 'spotify-connect-client', // Audience
      iat: Math.floor(Date.now() / 1000), // Issued at
      exp: Math.floor((Date.now() + this.sessionTimeout) / 1000), // Expiration
      jti: crypto.randomUUID(), // JWT ID unique
      user: {
        id: user.id,
        display_name: user.display_name,
        email: user.email,
        product: user.product
      },
      session: {
        id: sessionData.id,
        created_at: sessionData.connectedAt,
        last_activity: sessionData.lastActivity,
        permissions: sessionData.permissions
      }
    };

    return jwt.sign(payload, this.jwtSecret, {
      algorithm: 'HS256',
      issuer: 'spotify-connect',
      audience: 'spotify-connect-client'
    });
  }

  // Validation de token JWT
  validateToken(token) {
    try {
      const decoded = jwt.verify(token, this.jwtSecret, {
        algorithms: ['HS256'],
        issuer: 'spotify-connect',
        audience: 'spotify-connect-client'
      });

      // Vérifications supplémentaires
      if (!decoded.sub || !decoded.user || !decoded.session) {
        throw new Error('Invalid token structure');
      }

      // Vérifier si le token doit être renouvelé
      const timeUntilExpiry = (decoded.exp * 1000) - Date.now();
      const shouldRefresh = timeUntilExpiry < this.refreshThreshold;

      return {
        valid: true,
        decoded,
        shouldRefresh
      };

    } catch (error) {
      logger.warn('Token validation failed:', error.message);
      return {
        valid: false,
        error: error.message
      };
    }
  }

  // Chiffrement des données sensibles
  encryptSensitiveData(data) {
    const algorithm = 'aes-256-gcm';
    const key = crypto.scryptSync(this.jwtSecret, 'salt', 32);
    const iv = crypto.randomBytes(16);
    
    const cipher = crypto.createCipher(algorithm, key);
    cipher.setAAD(Buffer.from('spotify-connect-data'));
    
    let encrypted = cipher.update(JSON.stringify(data), 'utf8', 'hex');
    encrypted += cipher.final('hex');
    
    const authTag = cipher.getAuthTag();
    
    return {
      encrypted,
      iv: iv.toString('hex'),
      authTag: authTag.toString('hex')
    };
  }

  // Déchiffrement des données sensibles
  decryptSensitiveData(encryptedData) {
    try {
      const algorithm = 'aes-256-gcm';
      const key = crypto.scryptSync(this.jwtSecret, 'salt', 32);
      
      const decipher = crypto.createDecipher(algorithm, key);
      decipher.setAAD(Buffer.from('spotify-connect-data'));
      decipher.setAuthTag(Buffer.from(encryptedData.authTag, 'hex'));
      
      let decrypted = decipher.update(encryptedData.encrypted, 'hex', 'utf8');
      decrypted += decipher.final('utf8');
      
      return JSON.parse(decrypted);
    } catch (error) {
      throw new Error('Decryption failed');
    }
  }

  // Détection d'anomalies de session
  detectSessionAnomalies(currentSession, request) {
    const anomalies = [];
    
    // Vérifier le changement d'IP
    if (currentSession.lastIP && currentSession.lastIP !== request.ip) {
      anomalies.push({
        type: 'ip_change',
        severity: 'medium',
        details: {
          previous: currentSession.lastIP,
          current: request.ip
        }
      });
    }
    
    // Vérifier le User-Agent
    if (currentSession.userAgent && currentSession.userAgent !== request.headers['user-agent']) {
      anomalies.push({
        type: 'user_agent_change',
        severity: 'high',
        details: {
          previous: currentSession.userAgent,
          current: request.headers['user-agent']
        }
      });
    }
    
    // Vérifier les tentatives de connexion suspectes
    const timeSinceLastActivity = Date.now() - new Date(currentSession.lastActivity).getTime();
    if (timeSinceLastActivity > 12 * 60 * 60 * 1000) { // 12 heures
      anomalies.push({
        type: 'long_inactivity',
        severity: 'low',
        details: {
          lastActivity: currentSession.lastActivity,
          inactiveTime: timeSinceLastActivity
        }
      });
    }
    
    return anomalies;
  }

  // Invalidation de session
  invalidateSession(sessionId, reason = 'logout') {
    try {
      // Supprimer de la session store
      sessionManager.removeSession(sessionId);
      
      // Ajouter à la blacklist des tokens
      this.addToTokenBlacklist(sessionId);
      
      // Logger l'événement
      logger.info('Session invalidated', {
        sessionId,
        reason,
        timestamp: new Date().toISOString()
      });
      
      return true;
    } catch (error) {
      logger.error('Session invalidation failed:', error);
      return false;
    }
  }

  // Blacklist des tokens
  addToTokenBlacklist(jti) {
    // Implémentation avec Redis pour la production
    if (process.env.REDIS_URL) {
      const redis = require('redis').createClient(process.env.REDIS_URL);
      redis.sadd('token_blacklist', jti);
      redis.expire('token_blacklist', this.sessionTimeout / 1000);
      redis.quit();
    } else {
      this._tokenBlacklist = this._tokenBlacklist || new Set();
      this._tokenBlacklist.add(jti);
    }
  }

  async isTokenBlacklisted(jti) {
    if (process.env.REDIS_URL) {
      const redis = require('redis').createClient(process.env.REDIS_URL);
      const isBlacklisted = await redis.sismember('token_blacklist', jti);
      await redis.quit();
      return isBlacklisted;
    } else {
      return this._tokenBlacklist?.has(jti) || false;
    }
  }
}

module.exports = new SessionSecurity();
```

## 🛡️ Protection contre les attaques

### Rate Limiting avancé
```javascript
// server/security/rateLimiter.js
const rateLimit = require('express-rate-limit');
const RedisStore = require('rate-limit-redis');
const redis = require('redis');

class RateLimiter {
  constructor() {
    this.redisClient = process.env.REDIS_URL ? 
      redis.createClient(process.env.REDIS_URL) : null;
  }

  // Rate limiting général
  createGeneralLimiter() {
    return rateLimit({
      windowMs: 15 * 60 * 1000, // 15 minutes
      max: 1000, // 1000 requêtes par IP
      message: {
        error: 'Trop de requêtes, réessayez plus tard',
        retryAfter: '15 minutes'
      },
      standardHeaders: true,
      legacyHeaders: false,
      store: this.redisClient ? new RedisStore({
        sendCommand: (...args) => this.redisClient.sendCommand(args),
      }) : undefined,
      keyGenerator: (req) => {
        // Utiliser IP + User-Agent pour un fingerprinting basique
        return `${req.ip}:${req.get('User-Agent') || 'unknown'}`;
      }
    });
  }

  // Rate limiting pour l'authentification
  createAuthLimiter() {
    return rateLimit({
      windowMs: 15 * 60 * 1000, // 15 minutes
      max: 5, // 5 tentatives de connexion par IP
      message: {
        error: 'Trop de tentatives de connexion, réessayez plus tard',
        retryAfter: '15 minutes'
      },
      skipSuccessfulRequests: true,
      store: this.redisClient ? new RedisStore({
        sendCommand: (...args) => this.redisClient.sendCommand(args),
      }) : undefined
    });
  }

  // Rate limiting pour les API sensibles
  createStrictLimiter() {
    return rateLimit({
      windowMs: 60 * 1000, // 1 minute
      max: 10, // 10 requêtes par minute
      message: {
        error: 'Rate limit dépassé pour cette API',
        retryAfter: '1 minute'
      },
      store: this.redisClient ? new RedisStore({
        sendCommand: (...args) => this.redisClient.sendCommand(args),
      }) : undefined
    });
  }

  // Rate limiting adaptatif basé sur l'utilisateur
  createAdaptiveLimiter() {
    return rateLimit({
      windowMs: 60 * 1000, // 1 minute
      max: (req) => {
        // Plus de limite pour les utilisateurs Premium
        if (req.user?.product === 'premium') {
          return 100;
        }
        return 50;
      },
      message: (req) => ({
        error: 'Rate limit dépassé',
        limit: req.user?.product === 'premium' ? 100 : 50,
        retryAfter: '1 minute'
      }),
      keyGenerator: (req) => {
        // Rate limit par utilisateur si connecté, sinon par IP
        return req.user?.id || req.ip;
      }
    });
  }

  // Protection contre les attaques par force brute
  createBruteForceLimiter() {
    const attempts = new Map();
    
    return (req, res, next) => {
      const key = `${req.ip}:${req.body?.email || 'unknown'}`;
      const now = Date.now();
      const windowMs = 30 * 60 * 1000; // 30 minutes
      
      // Nettoyer les anciens essais
      for (const [attemptKey, data] of attempts.entries()) {
        if (now - data.firstAttempt > windowMs) {
          attempts.delete(attemptKey);
        }
      }
      
      const attempt = attempts.get(key) || {
        count: 0,
        firstAttempt: now,
        lastAttempt: now
      };
      
      // Vérifier si l'IP est bloquée
      if (attempt.count >= 5) {
        const timeRemaining = windowMs - (now - attempt.firstAttempt);
        if (timeRemaining > 0) {
          return res.status(429).json({
            error: 'Compte temporairement bloqué',
            retryAfter: Math.ceil(timeRemaining / 1000),
            reason: 'Trop de tentatives de connexion échouées'
          });
        } else {
          // Réinitialiser après expiration
          attempts.delete(key);
        }
      }
      
      // Enregistrer cette tentative
      req.recordFailedAttempt = () => {
        attempt.count++;
        attempt.lastAttempt = now;
        attempts.set(key, attempt);
        
        // Logger les tentatives suspectes
        if (attempt.count >= 3) {
          logger.warn('Suspected brute force attack', {
            ip: req.ip,
            email: req.body?.email,
            attempts: attempt.count,
            userAgent: req.get('User-Agent')
          });
        }
      };
      
      next();
    };
  }
}

module.exports = new RateLimiter();
```

### Protection XSS et injection
```javascript
// server/security/inputValidation.js
const validator = require('validator');
const xss = require('xss');
const sqlstring = require('sqlstring');

class InputValidation {
  constructor() {
    this.xssOptions = {
      allowList: {
        // Pas de HTML autorisé par défaut
      },
      stripIgnoreTag: true,
      stripIgnoreTagBody: ['script']
    };
  }

  // Validation et nettoyage des entrées
  sanitizeInput(input, type = 'text') {
    if (typeof input !== 'string') {
      input = String(input);
    }

    // Nettoyage XSS
    input = xss(input, this.xssOptions);

    switch (type) {
      case 'email':
        return this.sanitizeEmail(input);
      case 'url':
        return this.sanitizeURL(input);
      case 'text':
        return this.sanitizeText(input);
      case 'json':
        return this.sanitizeJSON(input);
      default:
        return this.sanitizeText(input);
    }
  }

  sanitizeEmail(email) {
    email = email.toLowerCase().trim();
    
    if (!validator.isEmail(email)) {
      throw new Error('Format d\'email invalide');
    }
    
    return validator.normalizeEmail(email);
  }

  sanitizeURL(url) {
    if (!validator.isURL(url, {
      protocols: ['http', 'https'],
      require_protocol: true
    })) {
      throw new Error('URL invalide');
    }
    
    return url;
  }

  sanitizeText(text) {
    // Retirer les caractères de contrôle
    text = text.replace(/[\x00-\x08\x0B\x0C\x0E-\x1F\x7F]/g, '');
    
    // Limiter la longueur
    if (text.length > 1000) {
      text = text.slice(0, 1000);
    }
    
    return text.trim();
  }

  sanitizeJSON(jsonString) {
    try {
      const parsed = JSON.parse(jsonString);
      return JSON.stringify(parsed); // Re-stringify pour nettoyer
    } catch (error) {
      throw new Error('JSON invalide');
    }
  }

  // Validation des paramètres de requête
  validateQueryParams(params, schema) {
    const validated = {};
    
    for (const [key, rules] of Object.entries(schema)) {
      const value = params[key];
      
      // Vérifier si requis
      if (rules.required && !value) {
        throw new Error(`Paramètre requis manquant: ${key}`);
      }
      
      if (value) {
        // Validation de type
        switch (rules.type) {
          case 'string':
            validated[key] = this.validateString(value, rules);
            break;
          case 'number':
            validated[key] = this.validateNumber(value, rules);
            break;
          case 'boolean':
            validated[key] = this.validateBoolean(value);
            break;
          case 'email':
            validated[key] = this.sanitizeEmail(value);
            break;
          case 'url':
            validated[key] = this.sanitizeURL(value);
            break;
          default:
            validated[key] = this.sanitizeInput(value);
        }
      }
    }
    
    return validated;
  }

  validateString(value, rules) {
    value = this.sanitizeInput(value);
    
    if (rules.minLength && value.length < rules.minLength) {
      throw new Error(`Longueur minimale: ${rules.minLength}`);
    }
    
    if (rules.maxLength && value.length > rules.maxLength) {
      throw new Error(`Longueur maximale: ${rules.maxLength}`);
    }
    
    if (rules.pattern && !rules.pattern.test(value)) {
      throw new Error('Format invalide');
    }
    
    return value;
  }

  validateNumber(value, rules) {
    const num = Number(value);
    
    if (isNaN(num)) {
      throw new Error('Nombre invalide');
    }
    
    if (rules.min !== undefined && num < rules.min) {
      throw new Error(`Valeur minimale: ${rules.min}`);
    }
    
    if (rules.max !== undefined && num > rules.max) {
      throw new Error(`Valeur maximale: ${rules.max}`);
    }
    
    return num;
  }

  validateBoolean(value) {
    if (typeof value === 'boolean') return value;
    if (value === 'true') return true;
    if (value === 'false') return false;
    throw new Error('Booléen invalide');
  }

  // Protection SQL Injection (si utilisation de SQL)
  escapeSQLString(value) {
    return sqlstring.escape(value);
  }

  // Middleware de validation
  createValidationMiddleware(schema) {
    return (req, res, next) => {
      try {
        // Valider query params
        if (schema.query) {
          req.query = this.validateQueryParams(req.query, schema.query);
        }
        
        // Valider body
        if (schema.body && req.body) {
          req.body = this.validateQueryParams(req.body, schema.body);
        }
        
        // Valider params
        if (schema.params) {
          req.params = this.validateQueryParams(req.params, schema.params);
        }
        
        next();
      } catch (error) {
        res.status(400).json({
          error: 'Validation échouée',
          details: error.message
        });
      }
    };
  }
}

module.exports = new InputValidation();
```

## 🔐 Sécurité côté client

### Token Management sécurisé
```javascript
// client/src/utils/tokenManager.js
class TokenManager {
  constructor() {
    this.tokenKey = 'spotify_connect_token';
    this.refreshKey = 'spotify_connect_refresh';
    this.storageType = 'localStorage'; // ou 'sessionStorage' pour plus de sécurité
  }

  // Stockage sécurisé des tokens
  storeTokens(tokens) {
    try {
      // Chiffrer les tokens avant stockage (optionnel)
      const encryptedAccess = this.encryptToken(tokens.access_token);
      const encryptedRefresh = this.encryptToken(tokens.refresh_token);
      
      localStorage.setItem(this.tokenKey, JSON.stringify({
        token: encryptedAccess,
        expires_at: tokens.expires_at,
        stored_at: Date.now()
      }));
      
      localStorage.setItem(this.refreshKey, encryptedRefresh);
      
      // Programmer le nettoyage automatique
      this.scheduleTokenCleanup(tokens.expires_at);
      
    } catch (error) {
      console.error('Failed to store tokens:', error);
    }
  }

  // Récupération sécurisée des tokens
  getAccessToken() {
    try {
      const storedData = localStorage.getItem(this.tokenKey);
      if (!storedData) return null;
      
      const tokenData = JSON.parse(storedData);
      
      // Vérifier l'expiration
      if (Date.now() >= tokenData.expires_at) {
        this.clearTokens();
        return null;
      }
      
      // Déchiffrer le token
      return this.decryptToken(tokenData.token);
      
    } catch (error) {
      console.error('Failed to get access token:', error);
      this.clearTokens();
      return null;
    }
  }

  getRefreshToken() {
    try {
      const encryptedRefresh = localStorage.getItem(this.refreshKey);
      if (!encryptedRefresh) return null;
      
      return this.decryptToken(encryptedRefresh);
      
    } catch (error) {
      console.error('Failed to get refresh token:', error);
      return null;
    }
  }

  // Chiffrement simple côté client (plus de sécurité avec Web Crypto API)
  encryptToken(token) {
    // Implémentation basique - utiliser Web Crypto API en production
    const key = this.getOrCreateEncryptionKey();
    return btoa(token + '::' + key).replace(/[+/=]/g, (m) => {
      return { '+': '-', '/': '_', '=': '' }[m];
    });
  }

  decryptToken(encryptedToken) {
    try {
      const key = this.getOrCreateEncryptionKey();
      const decoded = atob(encryptedToken.replace(/[-_]/g, (m) => {
        return { '-': '+', '_': '/' }[m];
      }));
      
      const [token, storedKey] = decoded.split('::');
      if (storedKey !== key) {
        throw new Error('Invalid encryption key');
      }
      
      return token;
    } catch (error) {
      throw new Error('Token decryption failed');
    }
  }

  getOrCreateEncryptionKey() {
    const keyName = 'spotify_connect_key';
    let key = sessionStorage.getItem(keyName);
    
    if (!key) {
      // Générer une clé basée sur des données du navigateur
      const fingerprint = [
        navigator.userAgent,
        navigator.language,
        screen.width + 'x' + screen.height,
        new Date().getTimezoneOffset(),
        Date.now().toString().slice(-8) // Pour invalider après un certain temps
      ].join('|');
      
      key = btoa(fingerprint).slice(0, 16);
      sessionStorage.setItem(keyName, key);
    }
    
    return key;
  }

  // Nettoyage automatique des tokens expirés
  scheduleTokenCleanup(expiresAt) {
    const timeUntilExpiry = expiresAt - Date.now();
    
    if (timeUntilExpiry > 0) {
      setTimeout(() => {
        this.clearTokens();
      }, timeUntilExpiry);
    }
  }

  // Nettoyage sécurisé
  clearTokens() {
    localStorage.removeItem(this.tokenKey);
    localStorage.removeItem(this.refreshKey);
    sessionStorage.removeItem('spotify_connect_key');
    
    // Émettre un événement pour notifier les autres composants
    window.dispatchEvent(new CustomEvent('tokenCleared'));
  }

  // Validation de token avant utilisation
  isTokenValid() {
    const token = this.getAccessToken();
    return token !== null;
  }

  // Auto-refresh des tokens
  async refreshTokenIfNeeded() {
    try {
      const storedData = localStorage.getItem(this.tokenKey);
      if (!storedData) return false;
      
      const tokenData = JSON.parse(storedData);
      const timeUntilExpiry = tokenData.expires_at - Date.now();
      
      // Rafraîchir si expiration dans moins de 5 minutes
      if (timeUntilExpiry < 5 * 60 * 1000) {
        const refreshToken = this.getRefreshToken();
        if (!refreshToken) return false;
        
        const response = await fetch('/api/auth/refresh', {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
          },
          body: JSON.stringify({
            refresh_token: refreshToken
          })
        });
        
        if (response.ok) {
          const newTokens = await response.json();
          this.storeTokens(newTokens);
          return true;
        }
      }
      
      return true;
    } catch (error) {
      console.error('Token refresh failed:', error);
      return false;
    }
  }
}

export default new TokenManager();
```

### HTTPS et sécurité transport
```javascript
// server/security/httpsConfig.js
const https = require('https');
const fs = require('fs');
const helmet = require('helmet');

class HTTPSConfig {
  constructor() {
    this.httpsOptions = this.loadSSLCertificates();
  }

  loadSSLCertificates() {
    try {
      if (process.env.NODE_ENV === 'production') {
        return {
          key: fs.readFileSync(process.env.SSL_KEY_PATH),
          cert: fs.readFileSync(process.env.SSL_CERT_PATH),
          ca: process.env.SSL_CA_PATH ? fs.readFileSync(process.env.SSL_CA_PATH) : undefined
        };
      }
      return null;
    } catch (error) {
      logger.error('Failed to load SSL certificates:', error);
      return null;
    }
  }

  // Configuration Helmet pour la sécurité
  getHelmetConfig() {
    return helmet({
      // Content Security Policy
      contentSecurityPolicy: {
        directives: {
          defaultSrc: ["'self'"],
          styleSrc: ["'self'", "'unsafe-inline'", "https://fonts.googleapis.com"],
          fontSrc: ["'self'", "https://fonts.gstatic.com"],
          imgSrc: ["'self'", "data:", "https:", "*.spotify.com", "*.scdn.co"],
          scriptSrc: ["'self'"],
          connectSrc: [
            "'self'", 
            "wss:", 
            "https://api.spotify.com",
            "https://accounts.spotify.com"
          ],
          mediaSrc: ["'self'", "https:", "*.spotify.com"],
          objectSrc: ["'none'"],
          baseUri: ["'self'"],
          formAction: ["'self'"],
          frameAncestors: ["'none'"]
        }
      },

      // HTTPS Strict Transport Security
      hsts: {
        maxAge: 31536000, // 1 an
        includeSubDomains: true,
        preload: true
      },

      // Prévenir le sniffing MIME
      noSniff: true,

      // Protection XSS
      xssFilter: true,

      // Prévenir le clickjacking
      frameguard: { action: 'deny' },

      // Désactiver le header X-Powered-By
      hidePoweredBy: true,

      // HTTPS uniquement
      forceHTTPS: process.env.NODE_ENV === 'production'
    });
  }

  // Middleware de redirection HTTPS
  enforceHTTPS() {
    return (req, res, next) => {
      if (process.env.NODE_ENV === 'production' && !req.secure && req.get('x-forwarded-proto') !== 'https') {
        return res.redirect(301, `https://${req.get('host')}${req.url}`);
      }
      next();
    };
  }

  // Configuration CORS sécurisée
  getCORSConfig() {
    const allowedOrigins = process.env.ALLOWED_ORIGINS ? 
      process.env.ALLOWED_ORIGINS.split(',') : 
      ['http://localhost:3000', 'https://localhost:3000'];

    return {
      origin: (origin, callback) => {
        // Permettre les requêtes sans origin (mobile apps, etc.)
        if (!origin) return callback(null, true);
        
        if (allowedOrigins.includes(origin)) {
          callback(null, true);
        } else {
          logger.warn('CORS blocked origin:', origin);
          callback(new Error('Non autorisé par CORS'));
        }
      },
      credentials: true,
      optionsSuccessStatus: 200,
      methods: ['GET', 'POST', 'PUT', 'DELETE', 'PATCH'],
      allowedHeaders: [
        'Content-Type',
        'Authorization', 
        'X-Requested-With',
        'Accept',
        'Origin'
      ],
      exposedHeaders: ['X-RateLimit-Remaining', 'X-RateLimit-Reset']
    };
  }

  // Créer serveur HTTPS
  createHTTPSServer(app) {
    if (this.httpsOptions) {
      return https.createServer(this.httpsOptions, app);
    } else {
      logger.warn('HTTPS certificates not found, falling back to HTTP');
      return require('http').createServer(app);
    }
  }
}

module.exports = new HTTPSConfig();
```

## 🔍 Monitoring et détection

### Système de surveillance sécuritaire
```javascript
// server/security/securityMonitoring.js
const EventEmitter = require('events');

class SecurityMonitoring extends EventEmitter {
  constructor() {
    super();
    this.threats = new Map();
    this.alerts = new Map();
    this.patterns = this.loadThreatPatterns();
  }

  loadThreatPatterns() {
    return {
      bruteForce: {
        threshold: 5,
        timeWindow: 15 * 60 * 1000, // 15 minutes
        severity: 'high'
      },
      suspiciousUserAgent: {
        patterns: [
          /bot/i,
          /crawler/i,
          /scanner/i,
          /sql/i,
          /<script/i
        ],
        severity: 'medium'
      },
      abnormalTraffic: {
        rateThreshold: 100, // requêtes par minute
        severity: 'high'
      },
      dataExfiltration: {
        sizeThreshold: 10 * 1024 * 1024, // 10MB
        severity: 'critical'
      }
    };
  }

  // Surveiller les tentatives de connexion
  monitorAuthAttempt(req, success) {
    const key = `auth:${req.ip}`;
    const now = Date.now();
    
    let attempt = this.threats.get(key) || {
      count: 0,
      firstAttempt: now,
      lastAttempt: now,
      ips: new Set([req.ip]),
      userAgents: new Set([req.get('User-Agent')])
    };

    attempt.count++;
    attempt.lastAttempt = now;
    attempt.ips.add(req.ip);
    attempt.userAgents.add(req.get('User-Agent'));

    if (!success) {
      const pattern = this.patterns.bruteForce;
      const timeWindow = now - attempt.firstAttempt;
      
      if (attempt.count >= pattern.threshold && timeWindow <= pattern.timeWindow) {
        this.raiseAlert('brute_force_detected', {
          ip: req.ip,
          attempts: attempt.count,
          timeWindow,
          userAgent: req.get('User-Agent'),
          severity: pattern.severity
        });
      }
    } else {
      // Réinitialiser en cas de succès
      this.threats.delete(key);
    }

    this.threats.set(key, attempt);
  }

  // Surveiller les User-Agents suspects
  monitorUserAgent(req) {
    const userAgent = req.get('User-Agent') || '';
    const patterns = this.patterns.suspiciousUserAgent.patterns;
    
    for (const pattern of patterns) {
      if (pattern.test(userAgent)) {
        this.raiseAlert('suspicious_user_agent', {
          ip: req.ip,
          userAgent,
          pattern: pattern.toString(),
          severity: this.patterns.suspiciousUserAgent.severity
        });
        break;
      }
    }
  }

  // Surveiller le trafic anormal
  monitorTrafficRate(req) {
    const key = `traffic:${req.ip}`;
    const now = Date.now();
    const windowMs = 60 * 1000; // 1 minute
    
    let traffic = this.threats.get(key) || {
      requests: [],
      lastCleanup: now
    };

    // Nettoyer les anciennes requêtes
    if (now - traffic.lastCleanup > windowMs) {
      traffic.requests = traffic.requests.filter(time => now - time <= windowMs);
      traffic.lastCleanup = now;
    }

    traffic.requests.push(now);
    
    if (traffic.requests.length >= this.patterns.abnormalTraffic.rateThreshold) {
      this.raiseAlert('abnormal_traffic_rate', {
        ip: req.ip,
        requestCount: traffic.requests.length,
        timeWindow: windowMs,
        severity: this.patterns.abnormalTraffic.severity
      });
    }

    this.threats.set(key, traffic);
  }

  // Surveiller les tentatives d'exfiltration de données
  monitorDataExfiltration(req, res) {
    const originalSend = res.send;
    const self = this;
    
    res.send = function(data) {
      const size = Buffer.byteLength(data || '', 'utf8');
      
      if (size >= self.patterns.dataExfiltration.sizeThreshold) {
        self.raiseAlert('potential_data_exfiltration', {
          ip: req.ip,
          url: req.originalUrl,
          method: req.method,
          responseSize: size,
          userAgent: req.get('User-Agent'),
          severity: self.patterns.dataExfiltration.severity
        });
      }
      
      originalSend.call(this, data);
    };
  }

  // Lever une alerte
  raiseAlert(type, details) {
    const alert = {
      id: crypto.randomUUID(),
      type,
      details,
      timestamp: new Date().toISOString(),
      resolved: false
    };

    this.alerts.set(alert.id, alert);
    
    // Logger l'alerte
    logger.warn('Security alert raised', alert);
    
    // Émettre l'événement
    this.emit('securityAlert', alert);
    
    // Actions automatiques selon la sévérité
    this.handleAutomaticResponse(alert);
    
    return alert.id;
  }

  // Réponse automatique aux menaces
  handleAutomaticResponse(alert) {
    switch (alert.details.severity) {
      case 'critical':
        this.blockIP(alert.details.ip, 60 * 60 * 1000); // 1 heure
        this.notifyAdministrators(alert);
        break;
        
      case 'high':
        this.blockIP(alert.details.ip, 30 * 60 * 1000); // 30 minutes
        this.notifyAdministrators(alert);
        break;
        
      case 'medium':
        this.flagIP(alert.details.ip);
        break;
        
      case 'low':
        // Juste logger
        break;
    }
  }

  // Bloquer une IP
  blockIP(ip, duration) {
    const key = `blocked:${ip}`;
    const expiresAt = Date.now() + duration;
    
    // Implémenter avec Redis en production
    if (process.env.REDIS_URL) {
      const redis = require('redis').createClient(process.env.REDIS_URL);
      redis.setex(key, Math.floor(duration / 1000), 'blocked');
      redis.quit();
    } else {
      this._blockedIPs = this._blockedIPs || new Map();
      this._blockedIPs.set(ip, expiresAt);
      
      // Nettoyer automatiquement
      setTimeout(() => {
        this._blockedIPs.delete(ip);
      }, duration);
    }

    logger.warn('IP blocked', { ip, duration });
  }

  // Vérifier si une IP est bloquée
  async isIPBlocked(ip) {
    const key = `blocked:${ip}`;
    
    if (process.env.REDIS_URL) {
      const redis = require('redis').createClient(process.env.REDIS_URL);
      const blocked = await redis.get(key);
      await redis.quit();
      return blocked !== null;
    } else {
      const expiresAt = this._blockedIPs?.get(ip);
      return expiresAt && Date.now() < expiresAt;
    }
  }

  // Marquer une IP comme suspecte
  flagIP(ip) {
    logger.info('IP flagged as suspicious', { ip });
    // Implémenter un système de scoring des IPs
  }

  // Notifier les administrateurs
  notifyAdministrators(alert) {
    // Implémenter notifications (email, Slack, etc.)
    logger.error('Administrator notification required', alert);
  }

  // Middleware de sécurité
  createSecurityMiddleware() {
    return async (req, res, next) => {
      try {
        // Vérifier si l'IP est bloquée
        if (await this.isIPBlocked(req.ip)) {
          return res.status(403).json({
            error: 'Accès bloqué',
            reason: 'IP temporairement bloquée pour des raisons de sécurité'
          });
        }

        // Surveiller les patterns suspects
        this.monitorUserAgent(req);
        this.monitorTrafficRate(req);
        this.monitorDataExfiltration(req, res);

        next();
      } catch (error) {
        logger.error('Security middleware error:', error);
        next();
      }
    };
  }

  // Rapport de sécurité
  generateSecurityReport() {
    const now = Date.now();
    const lastHour = now - (60 * 60 * 1000);
    const last24h = now - (24 * 60 * 60 * 1000);

    const recentAlerts = Array.from(this.alerts.values()).filter(
      alert => new Date(alert.timestamp).getTime() > last24h
    );

    const alertsByType = recentAlerts.reduce((acc, alert) => {
      acc[alert.type] = (acc[alert.type] || 0) + 1;
      return acc;
    }, {});

    const alertsBySeverity = recentAlerts.reduce((acc, alert) => {
      const severity = alert.details.severity;
      acc[severity] = (acc[severity] || 0) + 1;
      return acc;
    }, {});

    return {
      summary: {
        totalAlerts: recentAlerts.length,
        alertsLastHour: recentAlerts.filter(
          alert => new Date(alert.timestamp).getTime() > lastHour
        ).length,
        activeThreats: this.threats.size,
        blockedIPs: this._blockedIPs?.size || 0
      },
      alertsByType,
      alertsBySeverity,
      recentAlerts: recentAlerts.slice(-10),
      topThreatenedIPs: this.getTopThreatenedIPs()
    };
  }

  getTopThreatenedIPs() {
    return Array.from(this.threats.entries())
      .filter(([key]) => key.startsWith('auth:'))
      .map(([key, data]) => ({
        ip: key.replace('auth:', ''),
        attempts: data.count,
        lastAttempt: new Date(data.lastAttempt).toISOString()
      }))
      .sort((a, b) => b.attempts - a.attempts)
      .slice(0, 10);
  }
}

module.exports = new SecurityMonitoring();
```

---

[← Retour à File d'attente collaborative](File-attente-collaborative) | [Retour au wiki](Home)