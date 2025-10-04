# 📊 Logs et monitoring

Guide complet pour la surveillance et l'analyse des logs de Spotify Connect.

## 📝 Configuration des logs

### Structure des logs
```
logs/
├── application.log      # Logs applicatifs généraux
├── error.log           # Erreurs uniquement
├── access.log          # Logs d'accès HTTP
├── spotify-api.log     # Appels API Spotify
├── socket.log          # Événements Socket.IO
└── performance.log     # Métriques de performance
```

### Configuration Winston (Serveur)
```javascript
// server/config/logger.js
const winston = require('winston');
const path = require('path');

// Formatage personnalisé
const customFormat = winston.format.combine(
  winston.format.timestamp({
    format: 'YYYY-MM-DD HH:mm:ss'
  }),
  winston.format.errors({ stack: true }),
  winston.format.printf(({ level, message, timestamp, stack, ...meta }) => {
    let log = `${timestamp} [${level.toUpperCase()}]: ${message}`;
    
    if (stack) {
      log += `\n${stack}`;
    }
    
    if (Object.keys(meta).length > 0) {
      log += `\n${JSON.stringify(meta, null, 2)}`;
    }
    
    return log;
  })
);

// Configuration par environnement
const logLevel = process.env.LOG_LEVEL || 'info';
const logDir = process.env.LOG_DIR || './logs';

// Créer le répertoire de logs
const fs = require('fs');
if (!fs.existsSync(logDir)) {
  fs.mkdirSync(logDir, { recursive: true });
}

const logger = winston.createLogger({
  level: logLevel,
  format: customFormat,
  defaultMeta: { 
    service: 'spotify-connect',
    version: process.env.npm_package_version || '1.0.0'
  },
  transports: [
    // Logs d'erreur
    new winston.transports.File({
      filename: path.join(logDir, 'error.log'),
      level: 'error',
      maxsize: 10485760, // 10MB
      maxFiles: 5,
      tailable: true
    }),
    
    // Logs généraux
    new winston.transports.File({
      filename: path.join(logDir, 'application.log'),
      maxsize: 20971520, // 20MB
      maxFiles: 10,
      tailable: true
    }),
    
    // Logs de performance
    new winston.transports.File({
      filename: path.join(logDir, 'performance.log'),
      level: 'info',
      format: winston.format.combine(
        winston.format.timestamp(),
        winston.format.json()
      )
    })
  ],
  
  // Gestion des exceptions non capturées
  exceptionHandlers: [
    new winston.transports.File({
      filename: path.join(logDir, 'exceptions.log')
    })
  ],
  
  // Gestion des rejections non capturées
  rejectionHandlers: [
    new winston.transports.File({
      filename: path.join(logDir, 'rejections.log')
    })
  ]
});

// Console en développement
if (process.env.NODE_ENV !== 'production') {
  logger.add(new winston.transports.Console({
    format: winston.format.combine(
      winston.format.colorize(),
      winston.format.simple()
    )
  }));
}

module.exports = logger;
```

### Middleware de logging HTTP
```javascript
// server/middleware/httpLogger.js
const morgan = require('morgan');
const winston = require('winston');
const path = require('path');

// Logger spécifique pour les accès HTTP
const accessLogger = winston.createLogger({
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.json()
  ),
  transports: [
    new winston.transports.File({
      filename: path.join(process.env.LOG_DIR || './logs', 'access.log'),
      maxsize: 20971520,
      maxFiles: 10
    })
  ]
});

// Format Morgan personnalisé
morgan.token('real-ip', (req) => {
  return req.headers['x-real-ip'] || 
         req.headers['x-forwarded-for'] || 
         req.connection.remoteAddress;
});

morgan.token('user-id', (req) => {
  return req.user ? req.user.id : 'anonymous';
});

const morganFormat = ':real-ip - :user-id [:date[clf]] ":method :url HTTP/:http-version" :status :res[content-length] ":referrer" ":user-agent" :response-time ms';

// Middleware
const httpLogger = morgan(morganFormat, {
  stream: {
    write: (message) => {
      accessLogger.info(message.trim());
    }
  }
});

module.exports = httpLogger;
```

### Logging des appels Spotify API
```javascript
// server/services/spotifyLogger.js
const logger = require('../config/logger');

class SpotifyLogger {
  static logApiCall(endpoint, method, statusCode, responseTime, userId) {
    const logData = {
      type: 'spotify_api_call',
      endpoint,
      method,
      statusCode,
      responseTime,
      userId,
      timestamp: new Date().toISOString()
    };

    if (statusCode >= 400) {
      logger.warn('Spotify API Error', logData);
    } else {
      logger.info('Spotify API Call', logData);
    }
  }

  static logRateLimit(resetTime, remaining) {
    logger.warn('Spotify API Rate Limit', {
      type: 'rate_limit',
      resetTime,
      remaining,
      timestamp: new Date().toISOString()
    });
  }

  static logTokenRefresh(userId, success) {
    logger.info('Token Refresh', {
      type: 'token_refresh',
      userId,
      success,
      timestamp: new Date().toISOString()
    });
  }
}

module.exports = SpotifyLogger;
```

## 📈 Monitoring en temps réel

### Dashboard de monitoring personnalisé
```javascript
// server/monitoring/dashboard.js
const express = require('express');
const fs = require('fs');
const path = require('path');
const router = express.Router();

// Métriques en temps réel
let metrics = {
  activeUsers: 0,
  apiCalls: 0,
  errors: 0,
  memoryUsage: 0,
  cpuUsage: 0,
  uptime: process.uptime()
};

// Middleware pour collecter les métriques
const collectMetrics = (req, res, next) => {
  const start = Date.now();
  
  // Intercepter la réponse
  const originalSend = res.send;
  res.send = function(data) {
    const duration = Date.now() - start;
    
    // Incrémenter les compteurs
    metrics.apiCalls++;
    
    if (res.statusCode >= 400) {
      metrics.errors++;
    }
    
    // Logger la performance
    logger.info('Request completed', {
      method: req.method,
      url: req.url,
      statusCode: res.statusCode,
      duration,
      userAgent: req.get('User-Agent'),
      ip: req.ip
    });
    
    return originalSend.call(this, data);
  };
  
  next();
};

// Endpoint de métriques
router.get('/metrics', (req, res) => {
  const memUsage = process.memoryUsage();
  
  metrics.memoryUsage = Math.round(memUsage.heapUsed / 1024 / 1024);
  metrics.uptime = Math.round(process.uptime());
  
  res.json({
    ...metrics,
    timestamp: new Date().toISOString(),
    memory: {
      heapUsed: Math.round(memUsage.heapUsed / 1024 / 1024),
      heapTotal: Math.round(memUsage.heapTotal / 1024 / 1024),
      external: Math.round(memUsage.external / 1024 / 1024)
    }
  });
});

// Endpoint de santé détaillé
router.get('/health', async (req, res) => {
  const healthStatus = {
    status: 'healthy',
    timestamp: new Date().toISOString(),
    uptime: process.uptime(),
    memory: process.memoryUsage(),
    version: process.env.npm_package_version || '1.0.0',
    environment: process.env.NODE_ENV || 'development'
  };

  // Vérifications additionnelles
  const checks = [];
  
  // Test de connexion Spotify
  try {
    // Simuler un appel API simple
    checks.push({ name: 'spotify_api', status: 'ok' });
  } catch (error) {
    checks.push({ name: 'spotify_api', status: 'error', error: error.message });
    healthStatus.status = 'degraded';
  }
  
  // Test des logs
  try {
    const logDir = process.env.LOG_DIR || './logs';
    if (fs.existsSync(logDir)) {
      checks.push({ name: 'logging', status: 'ok' });
    } else {
      checks.push({ name: 'logging', status: 'warning', message: 'Log directory missing' });
    }
  } catch (error) {
    checks.push({ name: 'logging', status: 'error', error: error.message });
  }
  
  healthStatus.checks = checks;
  
  // Code de réponse basé sur le statut
  const statusCode = healthStatus.status === 'healthy' ? 200 : 
                    healthStatus.status === 'degraded' ? 503 : 500;
  
  res.status(statusCode).json(healthStatus);
});

module.exports = { router, collectMetrics, metrics };
```

### Alertes automatiques
```javascript
// server/monitoring/alerts.js
const nodemailer = require('nodemailer');
const logger = require('../config/logger');

class AlertManager {
  constructor() {
    this.emailTransporter = nodemailer.createTransporter({
      host: process.env.SMTP_HOST,
      port: process.env.SMTP_PORT || 587,
      secure: false,
      auth: {
        user: process.env.SMTP_USER,
        pass: process.env.SMTP_PASS
      }
    });
    
    this.alertCooldown = new Map(); // Éviter le spam d'alertes
  }

  async sendAlert(type, message, details = {}) {
    const cooldownKey = `${type}_${message}`;
    const now = Date.now();
    
    // Vérifier le cooldown (30 minutes)
    if (this.alertCooldown.has(cooldownKey)) {
      const lastAlert = this.alertCooldown.get(cooldownKey);
      if (now - lastAlert < 30 * 60 * 1000) {
        return; // Skip cette alerte
      }
    }
    
    // Logger l'alerte
    logger.error('ALERT', { type, message, details });
    
    // Envoyer l'email si configuré
    if (process.env.ALERT_EMAIL) {
      try {
        await this.emailTransporter.sendMail({
          from: process.env.SMTP_FROM || 'alerts@spotify-connect.app',
          to: process.env.ALERT_EMAIL,
          subject: `🚨 Spotify Connect Alert - ${type}`,
          html: `
            <h2>Alerte Spotify Connect</h2>
            <p><strong>Type:</strong> ${type}</p>
            <p><strong>Message:</strong> ${message}</p>
            <p><strong>Timestamp:</strong> ${new Date().toISOString()}</p>
            ${details ? `<p><strong>Détails:</strong> <pre>${JSON.stringify(details, null, 2)}</pre></p>` : ''}
          `
        });
        
        logger.info('Alert email sent successfully');
      } catch (error) {
        logger.error('Failed to send alert email', error);
      }
    }
    
    // Enregistrer le cooldown
    this.alertCooldown.set(cooldownKey, now);
  }

  // Alertes spécifiques
  async highMemoryUsage(memoryMB) {
    await this.sendAlert(
      'HIGH_MEMORY', 
      `Utilisation mémoire élevée: ${memoryMB}MB`,
      { memoryMB, threshold: 1024 }
    );
  }

  async highErrorRate(errorRate) {
    await this.sendAlert(
      'HIGH_ERROR_RATE',
      `Taux d'erreur élevé: ${errorRate}%`,
      { errorRate, threshold: 5 }
    );
  }

  async spotifyApiDown() {
    await this.sendAlert(
      'SPOTIFY_API_DOWN',
      'API Spotify inaccessible',
      { service: 'spotify_api' }
    );
  }

  async applicationCrash(error) {
    await this.sendAlert(
      'APPLICATION_CRASH',
      'Application crash détecté',
      { error: error.message, stack: error.stack }
    );
  }
}

module.exports = new AlertManager();
```

## 📊 Analyse des logs

### Scripts d'analyse
```bash
#!/bin/bash
# scripts/analyze-logs.sh

LOG_DIR="./logs"
DATE=$(date +%Y-%m-%d)

echo "📊 Analyse des logs - $DATE"
echo "=================================="

# 1. Statistiques générales
echo "📈 Statistiques générales:"
echo "- Erreurs aujourd'hui: $(grep "$DATE" $LOG_DIR/error.log | wc -l)"
echo "- Requêtes API: $(grep "$DATE" $LOG_DIR/access.log | wc -l)"
echo "- Utilisateurs uniques: $(grep "$DATE" $LOG_DIR/access.log | awk '{print $1}' | sort -u | wc -l)"

# 2. Top erreurs
echo ""
echo "🚨 Top 10 erreurs:"
grep "$DATE" $LOG_DIR/error.log | awk -F']: ' '{print $2}' | sort | uniq -c | sort -nr | head -10

# 3. Endpoints les plus utilisés
echo ""
echo "🔗 Top 10 endpoints:"
grep "$DATE" $LOG_DIR/access.log | awk '{print $7}' | sort | uniq -c | sort -nr | head -10

# 4. Codes de réponse
echo ""
echo "📋 Codes de réponse:"
grep "$DATE" $LOG_DIR/access.log | awk '{print $9}' | sort | uniq -c | sort -nr

# 5. Performance
echo ""
echo "⚡ Performance (temps de réponse moyen):"
grep "$DATE" $LOG_DIR/access.log | awk '{sum+=$NF; count++} END {print sum/count " ms"}'

# 6. Appels API Spotify
echo ""
echo "🎵 Appels API Spotify:"
grep "$DATE" $LOG_DIR/spotify-api.log | grep -c "API Call"

# 7. Utilisateurs les plus actifs
echo ""
echo "👥 Top 5 utilisateurs actifs:"
grep "$DATE" $LOG_DIR/access.log | awk '{print $3}' | grep -v "anonymous" | sort | uniq -c | sort -nr | head -5
```

### Monitoring des performances
```javascript
// server/monitoring/performance.js
const performanceLogger = require('../config/logger');

class PerformanceMonitor {
  constructor() {
    this.metrics = {
      responseTime: [],
      memoryUsage: [],
      cpuUsage: []
    };
    
    // Collecter les métriques toutes les 30 secondes
    setInterval(() => this.collectMetrics(), 30000);
  }

  collectMetrics() {
    const memUsage = process.memoryUsage();
    const cpuUsage = process.cpuUsage();
    
    const metrics = {
      timestamp: new Date().toISOString(),
      memory: {
        heapUsed: memUsage.heapUsed,
        heapTotal: memUsage.heapTotal,
        external: memUsage.external,
        rss: memUsage.rss
      },
      cpu: {
        user: cpuUsage.user,
        system: cpuUsage.system
      },
      uptime: process.uptime()
    };
    
    performanceLogger.info('Performance metrics', metrics);
    
    // Alertes si nécessaire
    const memoryMB = memUsage.heapUsed / 1024 / 1024;
    if (memoryMB > 1024) { // Plus de 1GB
      const alertManager = require('./alerts');
      alertManager.highMemoryUsage(Math.round(memoryMB));
    }
  }

  trackResponseTime(req, res, next) {
    const start = Date.now();
    
    res.on('finish', () => {
      const duration = Date.now() - start;
      
      performanceLogger.info('Request performance', {
        method: req.method,
        url: req.url,
        statusCode: res.statusCode,
        responseTime: duration,
        userAgent: req.get('User-Agent'),
        timestamp: new Date().toISOString()
      });
      
      // Alerter si le temps de réponse est trop long
      if (duration > 5000) { // Plus de 5 secondes
        const alertManager = require('./alerts');
        alertManager.sendAlert(
          'SLOW_RESPONSE',
          `Temps de réponse lent: ${duration}ms pour ${req.method} ${req.url}`,
          { duration, method: req.method, url: req.url }
        );
      }
    });
    
    next();
  }
}

module.exports = new PerformanceMonitor();
```

## 🔍 Outils de monitoring externe

### Configuration Grafana + Prometheus
```yaml
# docker-compose.monitoring.yml
version: '3.8'

services:
  prometheus:
    image: prom/prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus-data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--web.console.libraries=/etc/prometheus/console_libraries'
      - '--web.console.templates=/etc/prometheus/consoles'

  grafana:
    image: grafana/grafana
    ports:
      - "3001:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin123
    volumes:
      - grafana-data:/var/lib/grafana
      - ./monitoring/grafana/dashboards:/etc/grafana/provisioning/dashboards
      - ./monitoring/grafana/datasources:/etc/grafana/provisioning/datasources

  node-exporter:
    image: prom/node-exporter
    ports:
      - "9100:9100"
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - '--path.procfs=/host/proc'
      - '--path.rootfs=/rootfs'
      - '--path.sysfs=/host/sys'

volumes:
  prometheus-data:
  grafana-data:
```

### Configuration ELK Stack pour les logs
```yaml
# docker-compose.elk.yml
version: '3.8'

services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:7.17.0
    environment:
      - discovery.type=single-node
      - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
    ports:
      - "9200:9200"
    volumes:
      - es-data:/usr/share/elasticsearch/data

  logstash:
    image: docker.elastic.co/logstash/logstash:7.17.0
    ports:
      - "5044:5044"
    volumes:
      - ./monitoring/logstash.conf:/usr/share/logstash/pipeline/logstash.conf
    depends_on:
      - elasticsearch

  kibana:
    image: docker.elastic.co/kibana/kibana:7.17.0
    ports:
      - "5601:5601"
    environment:
      - ELASTICSEARCH_HOSTS=http://elasticsearch:9200
    depends_on:
      - elasticsearch

volumes:
  es-data:
```

## 📱 Notifications et alertes

### Webhook Discord/Slack
```javascript
// server/monitoring/webhooks.js
const axios = require('axios');
const logger = require('../config/logger');

class WebhookNotifier {
  constructor() {
    this.discordWebhook = process.env.DISCORD_WEBHOOK_URL;
    this.slackWebhook = process.env.SLACK_WEBHOOK_URL;
  }

  async sendDiscordAlert(title, description, color = 'red') {
    if (!this.discordWebhook) return;

    const colors = {
      red: 15158332,
      orange: 15105570,
      green: 3066993,
      blue: 3447003
    };

    try {
      await axios.post(this.discordWebhook, {
        embeds: [{
          title: `🚨 ${title}`,
          description,
          color: colors[color] || colors.red,
          timestamp: new Date().toISOString(),
          footer: {
            text: 'Spotify Connect Monitoring'
          }
        }]
      });
    } catch (error) {
      logger.error('Failed to send Discord webhook', error);
    }
  }

  async sendSlackAlert(title, message) {
    if (!this.slackWebhook) return;

    try {
      await axios.post(this.slackWebhook, {
        text: `🚨 *${title}*\n${message}`,
        username: 'Spotify Connect Monitor',
        icon_emoji: ':warning:'
      });
    } catch (error) {
      logger.error('Failed to send Slack webhook', error);
    }
  }
}

module.exports = new WebhookNotifier();
```

### Script de rotation des logs
```bash
#!/bin/bash
# scripts/rotate-logs.sh

LOG_DIR="./logs"
ARCHIVE_DIR="./logs/archive"
DAYS_TO_KEEP=30

# Créer le répertoire d'archive
mkdir -p "$ARCHIVE_DIR"

echo "🔄 Rotation des logs..."

# Archiver les logs anciens
find "$LOG_DIR" -name "*.log" -mtime +7 -exec gzip {} \;
find "$LOG_DIR" -name "*.log.gz" -exec mv {} "$ARCHIVE_DIR/" \;

# Supprimer les archives très anciennes
find "$ARCHIVE_DIR" -name "*.log.gz" -mtime +$DAYS_TO_KEEP -delete

# Redémarrer l'application pour rouvrir les fichiers de logs
if command -v pm2 &> /dev/null; then
    pm2 reloadLogs
elif systemctl is-active --quiet spotify-connect; then
    sudo systemctl reload spotify-connect
fi

echo "✅ Rotation terminée"
```

## 📋 Checklist monitoring

### Configuration de base
- [ ] Winston configuré avec niveaux appropriés
- [ ] Logs rotatifs activés
- [ ] Middleware de logging HTTP en place
- [ ] Logs d'erreurs séparés
- [ ] Logging des appels API Spotify

### Monitoring
- [ ] Endpoint `/health` implémenté
- [ ] Endpoint `/metrics` disponible
- [ ] Alertes email configurées
- [ ] Monitoring des performances en place
- [ ] Rotation automatique des logs

### Outils externes (optionnel)
- [ ] Grafana + Prometheus configurés
- [ ] ELK Stack déployé
- [ ] Webhooks Discord/Slack actifs
- [ ] Dashboard de monitoring accessible

---

[← Retour à Gestion PM2](Gestion-PM2) | [Retour au wiki](Home) | [Suivant : Maintenance →](Maintenance)