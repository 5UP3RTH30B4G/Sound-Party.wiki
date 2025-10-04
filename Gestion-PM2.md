# ⚙️ Gestion PM2

Guide complet pour gérer les processus Spotify Connect avec PM2 (Process Manager 2).

## 📦 Installation PM2

### Installation globale
```bash
# Installation PM2 via npm
npm install -g pm2

# Vérifier l'installation
pm2 --version

# Configuration du démarrage automatique
pm2 startup
sudo env PATH=$PATH:/usr/bin /usr/lib/node_modules/pm2/bin/pm2 startup systemd -u $USER --hp $HOME
```

### Installation avec yarn
```bash
# Alternative avec yarn
yarn global add pm2

# Ou avec pnpm
pnpm add -g pm2
```

## 🔧 Configuration ecosystem

### Fichier ecosystem.config.js
```javascript
// ecosystem.config.js (racine du projet)
module.exports = {
  apps: [
    {
      // Configuration application principale
      name: 'spotify-connect-server',
      script: './server/index.js',
      
      // Environnement
      env: {
        NODE_ENV: 'development',
        PORT: 5000
      },
      env_production: {
        NODE_ENV: 'production',
        PORT: 5000
      },
      
      // Processus
      instances: 1,
      exec_mode: 'fork', // ou 'cluster' pour plusieurs instances
      
      // Monitoring
      watch: false,
      ignore_watch: ['node_modules', 'logs', '.git'],
      watch_options: {
        followSymlinks: false
      },
      
      // Mémoire et CPU
      max_memory_restart: '1G',
      node_args: '--max-old-space-size=1024',
      
      // Redémarrage automatique
      autorestart: true,
      max_restarts: 5,
      min_uptime: '10s',
      restart_delay: 4000,
      
      // Logs
      log_file: './logs/combined.log',
      out_file: './logs/out.log',
      error_file: './logs/error.log',
      log_date_format: 'YYYY-MM-DD HH:mm:ss Z',
      merge_logs: true,
      
      // Avancé
      kill_timeout: 5000,
      listen_timeout: 8000,
      wait_ready: true,
      
      // Variables d'environnement depuis fichier
      env_file: './server/.env',
      
      // Script de pré/post démarrage
      pre_app_start: './scripts/pre-start.sh',
      post_app_start: './scripts/post-start.sh'
    }
  ],

  // Configuration du déploiement (optionnel)
  deploy: {
    production: {
      user: 'nodejs',
      host: 'votre-serveur.com',
      ref: 'origin/main',
      repo: 'git@github.com:username/spotify-connect.git',
      path: '/opt/spotify-connect',
      'pre-deploy-local': '',
      'post-deploy': 'npm install && pm2 reload ecosystem.config.js --env production',
      'pre-setup': ''
    }
  }
};
```

### Configuration multi-environnements
```javascript
// ecosystem.config.js - Configuration avancée
module.exports = {
  apps: [
    {
      name: 'spotify-connect-server',
      script: './server/index.js',
      
      // Environnements multiples
      env: {
        NODE_ENV: 'development',
        PORT: 5000,
        LOG_LEVEL: 'debug'
      },
      env_staging: {
        NODE_ENV: 'staging',
        PORT: 5001,
        LOG_LEVEL: 'info'
      },
      env_production: {
        NODE_ENV: 'production',
        PORT: 5000,
        LOG_LEVEL: 'warn'
      },
      
      // Mode cluster pour la production
      instances: process.env.NODE_ENV === 'production' ? 'max' : 1,
      exec_mode: process.env.NODE_ENV === 'production' ? 'cluster' : 'fork',
      
      // Métriques et monitoring
      pmx: true,
      monitoring: true,
      
      // Configuration spécifique à l'environnement
      ...(process.env.NODE_ENV === 'production' && {
        max_memory_restart: '2G',
        node_args: '--max-old-space-size=2048'
      })
    }
  ]
};
```

## 🚀 Commandes de base

### Démarrage et arrêt
```bash
# Démarrer avec la configuration ecosystem
pm2 start ecosystem.config.js

# Démarrer en mode production
pm2 start ecosystem.config.js --env production

# Démarrer une application spécifique
pm2 start ecosystem.config.js --only spotify-connect-server

# Arrêter toutes les applications
pm2 stop all

# Arrêter une application spécifique
pm2 stop spotify-connect-server

# Redémarrer
pm2 restart all
pm2 restart spotify-connect-server

# Supprimer du registry PM2
pm2 delete all
pm2 delete spotify-connect-server
```

### Rechargement à chaud
```bash
# Recharger sans interruption (cluster mode)
pm2 reload all

# Recharger une app spécifique
pm2 reload spotify-connect-server

# Redémarrer gracieusement
pm2 gracefulReload all
```

## 📊 Monitoring et logs

### Consultation des logs
```bash
# Logs en temps réel (toutes les apps)
pm2 logs

# Logs d'une app spécifique
pm2 logs spotify-connect-server

# Logs avec limite de lignes
pm2 logs --lines 100

# Logs avec timestamps
pm2 logs --timestamp

# Vider les logs
pm2 flush
```

### Monitoring en temps réel
```bash
# Dashboard temps réel
pm2 monit

# Status des applications
pm2 status
pm2 list

# Informations détaillées
pm2 show spotify-connect-server

# Métriques système
pm2 sysmonit
```

### Monitoring web (PM2 Plus)
```bash
# Lier à PM2 Plus pour monitoring web
pm2 link <secret_key> <public_key>

# Ou créer un compte
pm2 register
```

## 🔄 Scripts de gestion

### Script de démarrage complet
```bash
#!/bin/bash
# scripts/pm2-start.sh

echo "🚀 Démarrage Spotify Connect avec PM2"

# Vérifier que PM2 est installé
if ! command -v pm2 &> /dev/null; then
    echo "❌ PM2 n'est pas installé"
    echo "Installation: npm install -g pm2"
    exit 1
fi

# Créer le répertoire des logs
mkdir -p logs

# Variables d'environnement
ENVIRONMENT=${1:-development}

echo "🌍 Environnement: $ENVIRONMENT"

# Arrêter les processus existants
pm2 delete spotify-connect-server 2>/dev/null || true

# Démarrer avec la configuration
if [ "$ENVIRONMENT" = "production" ]; then
    pm2 start ecosystem.config.js --env production
else
    pm2 start ecosystem.config.js --env $ENVIRONMENT
fi

# Sauvegarder la configuration
pm2 save

# Afficher le status
pm2 status

echo "✅ Démarrage terminé"
echo "📊 Monitoring: pm2 monit"
echo "📝 Logs: pm2 logs spotify-connect-server"
```

### Script de déploiement
```bash
#!/bin/bash
# scripts/pm2-deploy.sh

echo "📦 Déploiement Spotify Connect"

# Variables
REPO_DIR="/opt/spotify-connect"
BACKUP_DIR="/opt/spotify-connect-backup"

# Fonction de rollback
rollback() {
    echo "🔄 Rollback en cours..."
    if [ -d "$BACKUP_DIR" ]; then
        sudo rm -rf "$REPO_DIR"
        sudo mv "$BACKUP_DIR" "$REPO_DIR"
        pm2 restart spotify-connect-server
        echo "✅ Rollback terminé"
    else
        echo "❌ Pas de backup disponible"
    fi
    exit 1
}

# Piège pour rollback en cas d'erreur
trap rollback ERR

# Sauvegarde de l'ancienne version
echo "💾 Sauvegarde de l'ancienne version..."
sudo cp -r "$REPO_DIR" "$BACKUP_DIR"

# Mise à jour du code
echo "⬇️ Récupération du nouveau code..."
cd "$REPO_DIR"
git pull origin main

# Installation des dépendances
echo "📦 Installation des dépendances..."
cd server && npm ci --production
cd ../client && npm ci && npm run build

# Test de l'application
echo "🧪 Test de l'application..."
cd "$REPO_DIR"
npm run test

# Rechargement PM2
echo "🔄 Rechargement PM2..."
pm2 reload ecosystem.config.js --env production

# Attendre que l'application soit prête
sleep 10

# Vérification de santé
echo "🔍 Vérification de santé..."
if curl -f http://localhost:5000/health; then
    echo "✅ Déploiement réussi"
    sudo rm -rf "$BACKUP_DIR"
else
    echo "❌ Échec du déploiement"
    rollback
fi
```

### Script de monitoring avancé
```bash
#!/bin/bash
# scripts/pm2-monitor.sh

# Configuration
APP_NAME="spotify-connect-server"
ALERT_EMAIL="admin@votre-domaine.com"
LOG_FILE="/var/log/pm2-monitor.log"

# Fonction d'alerte
send_alert() {
    local message="$1"
    echo "$(date): ALERT - $message" >> "$LOG_FILE"
    echo "$message" | mail -s "PM2 Alert - Spotify Connect" "$ALERT_EMAIL"
}

# Vérification du statut PM2
check_pm2_status() {
    local status=$(pm2 jlist | jq -r ".[] | select(.name==\"$APP_NAME\") | .pm2_env.status")
    
    if [ "$status" != "online" ]; then
        send_alert "Application $APP_NAME n'est pas en ligne (status: $status)"
        
        # Tentative de redémarrage automatique
        pm2 restart "$APP_NAME"
        sleep 10
        
        # Vérifier à nouveau
        status=$(pm2 jlist | jq -r ".[] | select(.name==\"$APP_NAME\") | .pm2_env.status")
        if [ "$status" = "online" ]; then
            send_alert "Application $APP_NAME redémarrée avec succès"
        else
            send_alert "ÉCHEC du redémarrage de $APP_NAME"
        fi
    fi
}

# Vérification de la mémoire
check_memory_usage() {
    local memory=$(pm2 jlist | jq -r ".[] | select(.name==\"$APP_NAME\") | .monit.memory")
    local memory_mb=$((memory / 1024 / 1024))
    
    if [ "$memory_mb" -gt 1024 ]; then # Plus de 1GB
        send_alert "Utilisation mémoire élevée: ${memory_mb}MB"
        
        # Redémarrage gracieux
        pm2 gracefulReload "$APP_NAME"
    fi
}

# Vérification des redémarrages
check_restart_count() {
    local restarts=$(pm2 jlist | jq -r ".[] | select(.name==\"$APP_NAME\") | .pm2_env.restart_time")
    
    if [ "$restarts" -gt 5 ]; then
        send_alert "Trop de redémarrages détectés: $restarts fois"
    fi
}

# Exécution des vérifications
echo "$(date): Début de la surveillance PM2" >> "$LOG_FILE"

check_pm2_status
check_memory_usage
check_restart_count

echo "$(date): Fin de la surveillance PM2" >> "$LOG_FILE"
```

## 🔧 Optimisations PM2

### Configuration cluster
```javascript
// ecosystem.config.js - Mode cluster optimisé
module.exports = {
  apps: [{
    name: 'spotify-connect-server',
    script: './server/index.js',
    
    // Cluster configuration
    instances: 'max', // Utilise tous les CPU
    exec_mode: 'cluster',
    
    // Load balancing
    instance_var: 'INSTANCE_ID',
    
    // Gestion des sessions pour cluster
    env_production: {
      NODE_ENV: 'production',
      SESSION_STORE: 'redis', // Obligatoire en cluster
      REDIS_URL: 'redis://localhost:6379'
    },
    
    // Optimisations cluster
    listen_timeout: 8000,
    kill_timeout: 5000,
    wait_ready: true,
    
    // Restart en cas de problème
    max_memory_restart: '2G',
    max_restarts: 3,
    min_uptime: '30s'
  }]
};
```

### Optimisations Node.js pour PM2
```javascript
// server/index.js - Optimisations pour PM2
const cluster = require('cluster');

// Graceful shutdown
process.on('SIGINT', gracefulShutdown);
process.on('SIGTERM', gracefulShutdown);

function gracefulShutdown(signal) {
  console.log(`Received ${signal}, shutting down gracefully`);
  
  server.close(() => {
    console.log('HTTP server closed');
    
    // Fermer les connexions DB, Redis, etc.
    if (redisClient) {
      redisClient.quit();
    }
    
    process.exit(0);
  });
  
  // Force exit après 10 secondes
  setTimeout(() => {
    console.error('Could not close connections in time, forcefully shutting down');
    process.exit(1);
  }, 10000);
}

// Signal ready pour PM2
if (process.send) {
  process.send('ready');
}
```

## 📈 Métriques et analytics

### Configuration des métriques
```javascript
// server/metrics.js
const pmx = require('@pm2/io');

// Métriques personnalisées
const httpRequestsTotal = pmx.counter({
  name: 'HTTP Requests Total'
});

const spotifyApiCalls = pmx.counter({
  name: 'Spotify API Calls'
});

const connectedUsers = pmx.metric({
  name: 'Connected Users',
  value: () => {
    return Object.keys(connectedClients).length;
  }
});

// Actions personnalisées
pmx.action('Force GC', (reply) => {
  global.gc();
  reply({ success: true });
});

pmx.action('Get Memory Usage', (reply) => {
  const usage = process.memoryUsage();
  reply(usage);
});

module.exports = {
  httpRequestsTotal,
  spotifyApiCalls,
  connectedUsers
};
```

### Dashboard personnalisé
```javascript
// server/dashboard.js
const pmx = require('@pm2/io');

// Module de métriques métier
const metrics = pmx.init({
  network: true,
  ports: true,
  http: true,
  errors: true,
  
  // Métriques personnalisées
  custom_probes: true,
  
  // Transaction tracing
  transactions: true,
  
  // Profiling
  profiling: true
});

// Histogramme des temps de réponse
const responseTime = pmx.histogram({
  name: 'HTTP Response Time',
  measurement: 'mean'
});

// Jauge pour la file d'attente
const queueLength = pmx.metric({
  name: 'Queue Length',
  value: () => queue.length
});

module.exports = metrics;
```

## 🔄 Automatisation et CI/CD

### Hook de déploiement automatique
```javascript
// ecosystem.config.js - Hooks de déploiement
module.exports = {
  apps: [{
    name: 'spotify-connect-server',
    script: './server/index.js',
    
    // Hooks
    pre_app_start: './scripts/pre-deploy.sh',
    post_app_start: './scripts/health-check.sh',
    
    // Déploiement automatique
    watch: false,
    autorestart: true
  }],
  
  deploy: {
    production: {
      user: 'nodejs',
      host: ['server1.com', 'server2.com'],
      ref: 'origin/main',
      repo: 'git@github.com:username/spotify-connect.git',
      path: '/opt/spotify-connect',
      
      'pre-deploy': 'git fetch --all',
      'post-deploy': `
        npm install --production &&
        npm run build &&
        pm2 reload ecosystem.config.js --env production &&
        pm2 save
      `,
      
      'pre-setup': 'sudo apt update && sudo apt install -y nodejs npm'
    }
  }
};
```

### GitHub Actions avec PM2
```yaml
# .github/workflows/deploy.yml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v2
    
    - name: Deploy to server
      uses: appleboy/ssh-action@v0.1.5
      with:
        host: ${{ secrets.HOST }}
        username: ${{ secrets.USERNAME }}
        key: ${{ secrets.KEY }}
        script: |
          cd /opt/spotify-connect
          git pull origin main
          npm install --production
          npm run build
          pm2 reload ecosystem.config.js --env production
          pm2 save
```

## 📋 Checklist PM2

### Configuration initiale
- [ ] PM2 installé globalement
- [ ] `ecosystem.config.js` configuré
- [ ] Variables d'environnement définies
- [ ] Répertoires de logs créés
- [ ] Startup script configuré (`pm2 startup`)

### Déploiement
- [ ] Application testée localement
- [ ] Configuration PM2 validée
- [ ] Sauvegarde des processus (`pm2 save`)
- [ ] Monitoring configuré
- [ ] Scripts de déploiement testés

### Monitoring
- [ ] Logs accessibles et rotatifs
- [ ] Métriques configurées
- [ ] Alertes en place
- [ ] Dashboard accessible
- [ ] Scripts de maintenance prêts

---

[← Retour à Troubleshooting déploiement](Troubleshooting-deploiement) | [Retour au wiki](Home) | [Suivant : Logs et monitoring →](Logs-et-monitoring)