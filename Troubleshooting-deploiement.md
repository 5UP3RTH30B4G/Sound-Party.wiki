# 🛠️ Troubleshooting déploiement

Guide de résolution des problèmes courants lors du déploiement de Spotify Connect.

## 🚨 Problèmes fréquents

### 1. Erreur 502 Bad Gateway

**Symptômes :**
- Nginx retourne une erreur 502
- "Bad Gateway" affiché dans le navigateur
- Application inaccessible

**Causes possibles :**
```bash
# Vérifier si le serveur Node.js est en marche
sudo netstat -tlnp | grep :5000
sudo systemctl status spotify-connect

# Vérifier les logs Nginx
sudo tail -f /var/log/nginx/error.log
```

**Solutions :**
```bash
# 1. Redémarrer le serveur Node.js
sudo systemctl restart spotify-connect

# 2. Vérifier la configuration Nginx
sudo nginx -t
sudo systemctl reload nginx

# 3. Vérifier les permissions
sudo chown -R www-data:www-data /var/www/spotify-connect
```

---

### 2. Erreur CORS

**Symptômes :**
```
Access to fetch at 'https://yourdomain.com/api' from origin 'https://yourdomain.com' 
has been blocked by CORS policy
```

**Solutions :**
```javascript
// server/index.js - Vérifier la configuration CORS
const corsOptions = {
  origin: process.env.CLIENT_URL, // Vérifier cette variable
  credentials: true,
  optionsSuccessStatus: 200
};

app.use(cors(corsOptions));
```

```env
# server/.env.production - Vérifier les URLs
CLIENT_URL=https://votre-domaine.com
CORS_ORIGIN=https://votre-domaine.com
```

---

### 3. Certificat SSL invalide

**Symptômes :**
- "Votre connexion n'est pas privée"
- ERR_CERT_AUTHORITY_INVALID
- Mixed content warnings

**Vérifications :**
```bash
# Vérifier le certificat
sudo certbot certificates

# Tester le certificat
openssl s_client -connect votre-domaine.com:443 -servername votre-domaine.com

# Vérifier la configuration SSL Nginx
sudo nginx -t
```

**Solutions :**
```bash
# Renouveler le certificat
sudo certbot renew --force-renewal

# Redémarrer Nginx
sudo systemctl reload nginx

# Vérifier la configuration
curl -I https://votre-domaine.com
```

---

### 4. Variables d'environnement

**Symptômes :**
- "CLIENT_ID is required"
- "Cannot connect to Spotify API"
- Erreurs d'authentification

**Vérifications :**
```bash
# Vérifier les variables serveur
cd /opt/spotify-connect
cat server/.env.production | grep SPOTIFY

# Vérifier les variables client
cat client/.env.production | grep REACT_APP
```

**Solutions :**
```bash
# Script de validation
node scripts/check-env.js

# Recharger les variables
sudo systemctl restart spotify-connect
```

---

### 5. Socket.IO ne se connecte pas

**Symptômes :**
- Chat non fonctionnel
- Utilisateurs ne s'affichent pas
- Mises à jour temps réel absentes

**Débogage :**
```javascript
// Côté client - Activer les logs Socket.IO
localStorage.debug = 'socket.io-client:socket';
```

**Solutions :**
```nginx
# Nginx - Vérifier la configuration Socket.IO
location /socket.io/ {
    proxy_pass http://localhost:5000/socket.io/;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
}
```

---

### 6. API Spotify rate limited

**Symptômes :**
- "Rate limit exceeded"
- Erreurs 429 dans les logs
- Fonctionnalités Spotify intermittentes

**Solutions :**
```javascript
// Implémenter un cache Redis
const redis = require('redis');
const client = redis.createClient();

const cacheKey = `spotify:${endpoint}:${params}`;
const cached = await client.get(cacheKey);

if (cached) {
  return JSON.parse(cached);
}

// Faire l'appel API et mettre en cache
const result = await spotifyApi.call();
await client.setex(cacheKey, 300, JSON.stringify(result));
```

## 🔍 Outils de diagnostic

### Script de diagnostic complet

```bash
#!/bin/bash
# diagnostic.sh

echo "🔍 Diagnostic Spotify Connect"
echo "=============================="

# 1. Services système
echo "📊 Services système:"
sudo systemctl status nginx --no-pager -l
sudo systemctl status spotify-connect --no-pager -l

# 2. Ports en écoute
echo "🌐 Ports en écoute:"
sudo netstat -tlnp | grep -E ":(80|443|5000|3000)"

# 3. Processus Node.js
echo "⚙️ Processus Node.js:"
ps aux | grep -E "(node|npm)" | grep -v grep

# 4. Espace disque
echo "💾 Espace disque:"
df -h

# 5. Mémoire
echo "🧠 Mémoire:"
free -h

# 6. Logs récents
echo "📝 Logs récents (5 dernières lignes):"
echo "--- Nginx Error ---"
sudo tail -5 /var/log/nginx/error.log
echo "--- Nginx Access ---"
sudo tail -5 /var/log/nginx/access.log
echo "--- Application ---"
sudo journalctl -u spotify-connect -n 5 --no-pager

# 7. Configuration Nginx
echo "⚙️ Test configuration Nginx:"
sudo nginx -t

# 8. Certificat SSL
echo "🔒 Certificat SSL:"
sudo certbot certificates

# 9. Variables d'environnement critiques
echo "🔧 Variables d'environnement:"
cd /opt/spotify-connect
if [ -f "server/.env.production" ]; then
    echo "✅ server/.env.production existe"
    grep -c "SPOTIFY_CLIENT_ID" server/.env.production > /dev/null && echo "✅ SPOTIFY_CLIENT_ID configuré"
    grep -c "SESSION_SECRET" server/.env.production > /dev/null && echo "✅ SESSION_SECRET configuré"
else
    echo "❌ server/.env.production manquant"
fi

if [ -f "client/.env.production" ]; then
    echo "✅ client/.env.production existe"
else
    echo "❌ client/.env.production manquant"
fi

# 10. Test connectivité
echo "🌍 Test connectivité:"
curl -s -o /dev/null -w "HTTP: %{http_code} - Temps: %{time_total}s\n" http://localhost:5000/health
curl -s -o /dev/null -w "HTTPS: %{http_code} - Temps: %{time_total}s\n" https://votre-domaine.com/health

echo "=============================="
echo "✅ Diagnostic terminé"
```

### Test de santé automatisé

```javascript
// scripts/health-check.js
const axios = require('axios');
const colors = require('colors');

const tests = [
  {
    name: 'API Health',
    url: 'http://localhost:5000/health',
    expected: 200
  },
  {
    name: 'Client Build',
    url: 'http://localhost:3000',
    expected: 200
  },
  {
    name: 'Spotify Auth',
    url: 'http://localhost:5000/auth/login',
    expected: 200
  }
];

async function runHealthCheck() {
  console.log('🔍 Health Check Spotify Connect\n'.blue.bold);

  for (const test of tests) {
    try {
      const start = Date.now();
      const response = await axios.get(test.url, { timeout: 5000 });
      const duration = Date.now() - start;

      if (response.status === test.expected) {
        console.log(`✅ ${test.name}`.green + ` (${duration}ms)`);
      } else {
        console.log(`❌ ${test.name}`.red + ` - Status: ${response.status}`);
      }
    } catch (error) {
      console.log(`❌ ${test.name}`.red + ` - Error: ${error.message}`);
    }
  }

  console.log('\n🏁 Health check terminé'.blue.bold);
}

runHealthCheck();
```

## 📊 Monitoring et logs

### Configuration des logs

```javascript
// server/config/logger.js
const winston = require('winston');

const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),
  defaultMeta: { service: 'spotify-connect' },
  transports: [
    new winston.transports.File({ 
      filename: '/var/log/spotify-connect/error.log', 
      level: 'error' 
    }),
    new winston.transports.File({ 
      filename: '/var/log/spotify-connect/combined.log' 
    })
  ]
});

// En développement, logger aussi dans la console
if (process.env.NODE_ENV !== 'production') {
  logger.add(new winston.transports.Console({
    format: winston.format.simple()
  }));
}

module.exports = logger;
```

### Rotation des logs

```bash
# /etc/logrotate.d/spotify-connect
/var/log/spotify-connect/*.log {
    daily
    missingok
    rotate 14
    compress
    notifempty
    create 0644 nodejs nodejs
    postrotate
        sudo systemctl reload spotify-connect
    endscript
}
```

### Script de monitoring

```bash
#!/bin/bash
# monitor.sh

LOG_FILE="/var/log/spotify-connect/monitor.log"
THRESHOLD_CPU=80
THRESHOLD_MEMORY=80

while true; do
    # CPU usage
    CPU=$(top -bn1 | grep "spotify-connect" | awk '{print $9}')
    
    # Memory usage
    MEMORY=$(ps -p $(pgrep -f "spotify-connect") -o %mem --no-headers)
    
    # Disk space
    DISK=$(df / | awk 'NR==2 {print $5}' | sed 's/%//')
    
    TIMESTAMP=$(date '+%Y-%m-%d %H:%M:%S')
    
    # Log metrics
    echo "$TIMESTAMP - CPU: ${CPU}% - Memory: ${MEMORY}% - Disk: ${DISK}%" >> $LOG_FILE
    
    # Alerts
    if (( $(echo "$CPU > $THRESHOLD_CPU" | bc -l) )); then
        echo "$TIMESTAMP - ALERT: High CPU usage: ${CPU}%" >> $LOG_FILE
    fi
    
    if (( $(echo "$MEMORY > $THRESHOLD_MEMORY" | bc -l) )); then
        echo "$TIMESTAMP - ALERT: High memory usage: ${MEMORY}%" >> $LOG_FILE
    fi
    
    sleep 60
done
```

## 🚀 Optimisations performance

### Optimisations Node.js

```javascript
// server/index.js - Optimisations de production
const cluster = require('cluster');
const numCPUs = require('os').cpus().length;

if (cluster.isMaster && process.env.NODE_ENV === 'production') {
  console.log(`Master ${process.pid} is running`);

  // Fork workers
  for (let i = 0; i < numCPUs; i++) {
    cluster.fork();
  }

  cluster.on('exit', (worker, code, signal) => {
    console.log(`Worker ${worker.process.pid} died`);
    cluster.fork();
  });
} else {
  // Worker process
  require('./app');
}
```

### Optimisations Nginx

```nginx
# Ajouts à la configuration Nginx
http {
    # Compression
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types
        text/plain
        text/css
        text/xml
        text/javascript
        application/javascript
        application/xml+rss
        application/json;

    # Cache des fichiers statiques
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
        add_header Vary Accept-Encoding;
    }

    # Buffers
    client_body_buffer_size 128k;
    client_header_buffer_size 1k;
    large_client_header_buffers 4 4k;
    output_buffers 1 32k;
    postpone_output 1460;

    # Keepalive
    keepalive_timeout 65;
    keepalive_requests 100;
}
```

## 🔧 Maintenance préventive

### Script de maintenance

```bash
#!/bin/bash
# maintenance.sh

echo "🔧 Maintenance Spotify Connect"

# 1. Mise à jour du système
sudo apt update && sudo apt upgrade -y

# 2. Nettoyage des logs
sudo find /var/log -name "*.log" -type f -mtime +30 -delete

# 3. Nettoyage des caches
cd /opt/spotify-connect
npm cache clean --force

# 4. Vérification de l'espace disque
df -h

# 5. Redémarrage des services si nécessaire
if [ $(df / | awk 'NR==2 {print $5}' | sed 's/%//') -gt 85 ]; then
    echo "⚠️ Espace disque faible, nettoyage nécessaire"
fi

# 6. Test de santé
node scripts/health-check.js

# 7. Sauvegarde des configurations
tar -czf /backups/spotify-connect-config-$(date +%Y%m%d).tar.gz \
    server/.env.production \
    client/.env.production \
    /etc/nginx/sites-available/spotify-connect

echo "✅ Maintenance terminée"
```

### Sauvegarde automatisée

```bash
#!/bin/bash
# backup.sh

BACKUP_DIR="/backups/spotify-connect"
DATE=$(date +%Y%m%d_%H%M%S)

mkdir -p $BACKUP_DIR

# Sauvegarde des fichiers de configuration
tar -czf "$BACKUP_DIR/config_$DATE.tar.gz" \
    /opt/spotify-connect/server/.env.production \
    /opt/spotify-connect/client/.env.production \
    /etc/nginx/sites-available/spotify-connect

# Sauvegarde de la base de données (si applicable)
# pg_dump spotify_connect > "$BACKUP_DIR/db_$DATE.sql"

# Suppression des sauvegardes anciennes (plus de 30 jours)
find $BACKUP_DIR -name "*.tar.gz" -mtime +30 -delete

echo "✅ Sauvegarde terminée: $BACKUP_DIR"
```

## 📞 Support et escalade

### Collecte d'informations pour le support

```bash
#!/bin/bash
# collect-info.sh

SUPPORT_FILE="spotify-connect-support-$(date +%Y%m%d_%H%M%S).txt"

{
    echo "SPOTIFY CONNECT - INFORMATIONS DE SUPPORT"
    echo "=========================================="
    echo "Date: $(date)"
    echo "Hostname: $(hostname)"
    echo ""
    
    echo "SYSTÈME:"
    echo "--------"
    uname -a
    cat /etc/os-release
    echo ""
    
    echo "SERVICES:"
    echo "---------"
    sudo systemctl status nginx --no-pager
    sudo systemctl status spotify-connect --no-pager
    echo ""
    
    echo "RÉSEAU:"
    echo "-------"
    sudo netstat -tlnp | grep -E ":(80|443|5000)"
    echo ""
    
    echo "LOGS (50 dernières lignes):"
    echo "---------------------------"
    sudo tail -50 /var/log/nginx/error.log
    echo ""
    sudo journalctl -u spotify-connect -n 50 --no-pager
    
} > $SUPPORT_FILE

echo "📋 Informations collectées dans: $SUPPORT_FILE"
echo "📧 Envoyez ce fichier au support technique"
```

### Contacts et ressources

- **Documentation** : [Wiki GitHub](Home)
- **Issues** : GitHub Issues du projet
- **Logs** : `/var/log/spotify-connect/`
- **Configuration** : `/opt/spotify-connect/`

---

[← Retour à Variables d'environnement](Variables-environnement) | [Retour au wiki](Home) | [Suivant : Gestion PM2 →](Gestion-PM2)