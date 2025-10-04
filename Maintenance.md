# 🔧 Maintenance

Guide des tâches de maintenance courantes pour Spotify Connect.

## 📅 Maintenance préventive

### Tâches quotidiennes

#### Vérification automatique de santé
```bash
#!/bin/bash
# scripts/daily-health-check.sh

echo "🔍 Vérification quotidienne - $(date)"
echo "====================================="

# 1. Statut des services
echo "📊 Statut des services:"
systemctl is-active nginx && echo "✅ Nginx: OK" || echo "❌ Nginx: KO"
systemctl is-active spotify-connect && echo "✅ App: OK" || echo "❌ App: KO"

if command -v pm2 &> /dev/null; then
    pm2 status | grep "online" && echo "✅ PM2: OK" || echo "❌ PM2: KO"
fi

# 2. Espace disque
echo ""
echo "💾 Espace disque:"
df -h | awk '$5 ~ /[8-9][0-9]%|100%/ {print "⚠️  " $0}' || echo "✅ Espace disque OK"

# 3. Mémoire
echo ""
echo "🧠 Utilisation mémoire:"
free -h | awk 'NR==2{printf "%.2f%%\n", $3*100/$2}'

# 4. Test de connectivité
echo ""
echo "🌐 Tests de connectivité:"
curl -s -o /dev/null -w "%{http_code}" http://localhost:5000/health | \
  awk '{if($1==200) print "✅ API locale: OK"; else print "❌ API locale: " $1}'

curl -s -o /dev/null -w "%{http_code}" https://api.spotify.com/v1/me 2>/dev/null | \
  awk '{if($1==401) print "✅ API Spotify: OK"; else print "⚠️  API Spotify: " $1}'

# 5. Logs d'erreur récents
echo ""
echo "📝 Erreurs récentes (dernière heure):"
ERROR_COUNT=$(journalctl -u spotify-connect --since="1 hour ago" | grep -i error | wc -l)
echo "Nombre d'erreurs: $ERROR_COUNT"

if [ $ERROR_COUNT -gt 10 ]; then
    echo "⚠️  Nombre d'erreurs élevé!"
    journalctl -u spotify-connect --since="1 hour ago" | grep -i error | tail -5
fi

echo ""
echo "✅ Vérification terminée"
```

#### Nettoyage automatique
```bash
#!/bin/bash
# scripts/daily-cleanup.sh

echo "🧹 Nettoyage quotidien - $(date)"

# Nettoyer les logs temporaires
find ./logs -name "*.tmp" -delete
find ./logs -name "*.old" -delete

# Nettoyer le cache npm
npm cache clean --force 2>/dev/null

# Nettoyer les fichiers temporaires système
sudo rm -rf /tmp/npm-*
sudo rm -rf /tmp/node-*

# Nettoyer les sessions expirées (si applicable)
if [ -d "./sessions" ]; then
    find ./sessions -name "sess_*" -mtime +1 -delete
fi

echo "✅ Nettoyage terminé"
```

### Tâches hebdomadaires

#### Mise à jour des dépendances
```bash
#!/bin/bash
# scripts/weekly-update.sh

echo "📦 Mise à jour hebdomadaire - $(date)"

# Sauvegarde avant mise à jour
cp package-lock.json package-lock.json.backup.$(date +%Y%m%d)
cp server/package-lock.json server/package-lock.json.backup.$(date +%Y%m%d)
cp client/package-lock.json client/package-lock.json.backup.$(date +%Y%m%d)

# Vérifier les vulnérabilités
echo "🔍 Audit de sécurité:"
npm audit
cd server && npm audit
cd ../client && npm audit && cd ..

# Mise à jour non-breaking
echo "📦 Mise à jour des dépendances patch/minor:"
npm update
cd server && npm update && cd ..
cd client && npm update && cd ..

# Rebuild si nécessaire
echo "🔨 Rebuild du client:"
cd client && npm run build && cd ..

# Test après mise à jour
echo "🧪 Tests après mise à jour:"
npm test 2>/dev/null || echo "⚠️  Tests non configurés"

echo "✅ Mise à jour terminée"
```

### Tâches mensuelles

#### Optimisation et maintenance complète
```bash
#!/bin/bash
# scripts/monthly-maintenance.sh

echo "🔧 Maintenance mensuelle - $(date)"

# 1. Analyse des logs
echo "📊 Analyse des logs du mois:"
./scripts/analyze-logs.sh

# 2. Optimisation de la base de données (si applicable)
echo "🗄️ Optimisation base de données:"
# Exemple pour PostgreSQL
# psql -d spotify_connect -c "VACUUM ANALYZE;"

# 3. Rotation forcée des logs
echo "🔄 Rotation des logs:"
./scripts/rotate-logs.sh

# 4. Nettoyage approfondi
echo "🧹 Nettoyage approfondi:"
# Nettoyer les builds anciens
find ./client/build -type f -mtime +30 -delete 2>/dev/null || true

# Nettoyer les backups anciens
find ./backups -name "*.tar.gz" -mtime +90 -delete 2>/dev/null || true

# 5. Mise à jour du système
echo "🔄 Mise à jour système:"
sudo apt update && sudo apt upgrade -y

# 6. Vérification des certificats SSL
echo "🔒 Vérification SSL:"
openssl x509 -in /etc/letsencrypt/live/*/cert.pem -text -noout | \
  grep "Not After" | awk '{print "Expiration: " $4 " " $5 " " $6}'

# 7. Test de performance
echo "⚡ Test de performance:"
curl -w "@curl-format.txt" -s -o /dev/null http://localhost:5000/health

echo "✅ Maintenance mensuelle terminée"
```

## 🚨 Maintenance d'urgence

### Procédure d'incident
```bash
#!/bin/bash
# scripts/emergency-response.sh

INCIDENT_TYPE=$1
SEVERITY=$2

echo "🚨 INCIDENT RESPONSE - $(date)"
echo "Type: $INCIDENT_TYPE"
echo "Sévérité: $SEVERITY"
echo "================================="

case $INCIDENT_TYPE in
    "service-down")
        echo "🔄 Redémarrage des services..."
        sudo systemctl restart nginx
        sudo systemctl restart spotify-connect
        pm2 restart all 2>/dev/null || true
        
        # Attendre et vérifier
        sleep 10
        curl -f http://localhost:5000/health || echo "❌ Service toujours down"
        ;;
        
    "high-memory")
        echo "🧠 Gestion mémoire élevée..."
        # Logs des processus consommant le plus
        ps aux --sort=-%mem | head -10
        
        # Redémarrage gracieux
        pm2 gracefulReload all 2>/dev/null || sudo systemctl reload spotify-connect
        ;;
        
    "disk-full")
        echo "💾 Gestion disque plein..."
        # Nettoyage d'urgence
        find ./logs -name "*.log" -size +100M -delete
        find /tmp -type f -atime +1 -delete 2>/dev/null || true
        
        # Rotation forcée
        ./scripts/rotate-logs.sh
        ;;
        
    "ssl-expiry")
        echo "🔒 Renouvellement SSL d'urgence..."
        sudo certbot renew --force-renewal
        sudo systemctl reload nginx
        ;;
        
    *)
        echo "❓ Type d'incident non reconnu: $INCIDENT_TYPE"
        echo "Types supportés: service-down, high-memory, disk-full, ssl-expiry"
        ;;
esac

# Collecter les informations pour le rapport
./scripts/collect-info.sh

echo "✅ Procédure d'urgence terminée"
```

### Sauvegarde d'urgence
```bash
#!/bin/bash
# scripts/emergency-backup.sh

BACKUP_DIR="/tmp/emergency-backup-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$BACKUP_DIR"

echo "💾 Sauvegarde d'urgence vers $BACKUP_DIR"

# Configuration
cp -r server/.env* "$BACKUP_DIR/" 2>/dev/null || true
cp -r client/.env* "$BACKUP_DIR/" 2>/dev/null || true
cp ecosystem.config.js "$BACKUP_DIR/" 2>/dev/null || true

# Logs critiques
cp logs/error.log "$BACKUP_DIR/" 2>/dev/null || true
cp logs/application.log "$BACKUP_DIR/" 2>/dev/null || true

# Configuration système
cp /etc/nginx/sites-available/spotify-connect "$BACKUP_DIR/nginx.conf" 2>/dev/null || true
cp /etc/systemd/system/spotify-connect.service "$BACKUP_DIR/" 2>/dev/null || true

# Base de données (si applicable)
# pg_dump spotify_connect > "$BACKUP_DIR/database.sql" 2>/dev/null || true

# Créer l'archive
tar -czf "$BACKUP_DIR.tar.gz" -C "/tmp" "$(basename $BACKUP_DIR)"
rm -rf "$BACKUP_DIR"

echo "✅ Sauvegarde créée: $BACKUP_DIR.tar.gz"
```

## 📊 Monitoring de maintenance

### Dashboard de maintenance
```javascript
// server/routes/maintenance.js
const express = require('express');
const router = express.Router();
const fs = require('fs');
const { execSync } = require('child_process');

// Endpoint pour les métriques de maintenance
router.get('/status', (req, res) => {
  try {
    const status = {
      timestamp: new Date().toISOString(),
      services: {},
      system: {},
      application: {},
      maintenance: {}
    };

    // Status des services
    try {
      status.services.nginx = execSync('systemctl is-active nginx').toString().trim();
    } catch (e) {
      status.services.nginx = 'inactive';
    }

    try {
      status.services.application = execSync('systemctl is-active spotify-connect').toString().trim();
    } catch (e) {
      status.services.application = 'inactive';
    }

    // Métriques système
    const memInfo = fs.readFileSync('/proc/meminfo', 'utf8');
    const memTotal = parseInt(memInfo.match(/MemTotal:\s+(\d+)/)[1]) * 1024;
    const memAvailable = parseInt(memInfo.match(/MemAvailable:\s+(\d+)/)[1]) * 1024;
    
    status.system = {
      memory: {
        total: memTotal,
        available: memAvailable,
        used: memTotal - memAvailable,
        percentage: Math.round(((memTotal - memAvailable) / memTotal) * 100)
      },
      disk: getDiskUsage(),
      uptime: process.uptime(),
      loadAverage: os.loadavg()
    };

    // Métriques application
    const memUsage = process.memoryUsage();
    status.application = {
      memory: memUsage,
      pid: process.pid,
      version: process.env.npm_package_version || '1.0.0',
      environment: process.env.NODE_ENV || 'development'
    };

    // Informations de maintenance
    status.maintenance = {
      lastBackup: getLastBackupDate(),
      lastUpdate: getLastUpdateDate(),
      nextMaintenance: getNextMaintenanceDate(),
      logsSize: getLogsSize()
    };

    res.json(status);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// Actions de maintenance
router.post('/actions/:action', (req, res) => {
  const { action } = req.params;
  
  try {
    switch (action) {
      case 'restart-services':
        execSync('sudo systemctl restart nginx spotify-connect');
        res.json({ success: true, message: 'Services redémarrés' });
        break;
        
      case 'clear-logs':
        execSync('./scripts/rotate-logs.sh');
        res.json({ success: true, message: 'Logs nettoyés' });
        break;
        
      case 'backup':
        const result = execSync('./scripts/emergency-backup.sh');
        res.json({ success: true, message: 'Sauvegarde créée', output: result.toString() });
        break;
        
      default:
        res.status(400).json({ error: 'Action non reconnue' });
    }
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

function getDiskUsage() {
  try {
    const output = execSync('df -h /').toString();
    const line = output.split('\n')[1];
    const parts = line.split(/\s+/);
    return {
      total: parts[1],
      used: parts[2],
      available: parts[3],
      percentage: parseInt(parts[4])
    };
  } catch (e) {
    return null;
  }
}

function getLastBackupDate() {
  try {
    const files = fs.readdirSync('./backups');
    const backupFiles = files.filter(f => f.endsWith('.tar.gz'));
    if (backupFiles.length === 0) return null;
    
    const latest = backupFiles.sort().pop();
    const stat = fs.statSync(`./backups/${latest}`);
    return stat.mtime;
  } catch (e) {
    return null;
  }
}

function getLastUpdateDate() {
  try {
    const stat = fs.statSync('./package.json');
    return stat.mtime;
  } catch (e) {
    return null;
  }
}

function getNextMaintenanceDate() {
  // Calculer la prochaine fenêtre de maintenance (exemple: dimanche 2h)
  const now = new Date();
  const nextSunday = new Date(now);
  nextSunday.setDate(now.getDate() + (7 - now.getDay()));
  nextSunday.setHours(2, 0, 0, 0);
  return nextSunday;
}

function getLogsSize() {
  try {
    const output = execSync('du -sh ./logs').toString();
    return output.split('\t')[0];
  } catch (e) {
    return 'N/A';
  }
}

module.exports = router;
```

### Notifications de maintenance
```javascript
// server/maintenance/scheduler.js
const cron = require('node-cron');
const logger = require('../config/logger');
const webhooks = require('../monitoring/webhooks');

class MaintenanceScheduler {
  constructor() {
    this.scheduleMaintenanceTasks();
  }

  scheduleMaintenanceTasks() {
    // Vérification quotidienne à 6h
    cron.schedule('0 6 * * *', () => {
      logger.info('Starting daily health check');
      this.runDailyHealthCheck();
    });

    // Nettoyage quotidien à 2h
    cron.schedule('0 2 * * *', () => {
      logger.info('Starting daily cleanup');
      this.runDailyCleanup();
    });

    // Mise à jour hebdomadaire le dimanche à 3h
    cron.schedule('0 3 * * 0', () => {
      logger.info('Starting weekly update');
      this.runWeeklyUpdate();
    });

    // Maintenance mensuelle le 1er de chaque mois à 4h
    cron.schedule('0 4 1 * *', () => {
      logger.info('Starting monthly maintenance');
      this.runMonthlyMaintenance();
    });

    // Vérification SSL tous les vendredis
    cron.schedule('0 10 * * 5', () => {
      logger.info('Checking SSL certificates');
      this.checkSSLExpiry();
    });
  }

  async runDailyHealthCheck() {
    try {
      const { execSync } = require('child_process');
      const result = execSync('./scripts/daily-health-check.sh').toString();
      
      if (result.includes('❌') || result.includes('⚠️')) {
        await webhooks.sendDiscordAlert(
          'Alerte Santé Quotidienne',
          `Des problèmes ont été détectés lors de la vérification quotidienne.\n\`\`\`${result}\`\`\``,
          'orange'
        );
      }
      
      logger.info('Daily health check completed successfully');
    } catch (error) {
      logger.error('Daily health check failed', error);
      await webhooks.sendDiscordAlert(
        'Échec Vérification Quotidienne',
        `La vérification quotidienne a échoué: ${error.message}`,
        'red'
      );
    }
  }

  async runDailyCleanup() {
    try {
      const { execSync } = require('child_process');
      execSync('./scripts/daily-cleanup.sh');
      logger.info('Daily cleanup completed successfully');
    } catch (error) {
      logger.error('Daily cleanup failed', error);
    }
  }

  async runWeeklyUpdate() {
    try {
      await webhooks.sendDiscordAlert(
        'Maintenance Hebdomadaire',
        'Début de la maintenance hebdomadaire (mise à jour des dépendances)',
        'blue'
      );

      const { execSync } = require('child_process');
      const result = execSync('./scripts/weekly-update.sh').toString();
      
      await webhooks.sendDiscordAlert(
        'Maintenance Hebdomadaire Terminée',
        `Mise à jour hebdomadaire terminée avec succès.`,
        'green'
      );
      
      logger.info('Weekly update completed successfully');
    } catch (error) {
      logger.error('Weekly update failed', error);
      await webhooks.sendDiscordAlert(
        'Échec Maintenance Hebdomadaire',
        `La maintenance hebdomadaire a échoué: ${error.message}`,
        'red'
      );
    }
  }

  async runMonthlyMaintenance() {
    try {
      await webhooks.sendDiscordAlert(
        'Maintenance Mensuelle',
        'Début de la maintenance mensuelle complète',
        'blue'
      );

      const { execSync } = require('child_process');
      execSync('./scripts/monthly-maintenance.sh');
      
      await webhooks.sendDiscordAlert(
        'Maintenance Mensuelle Terminée',
        'Maintenance mensuelle terminée avec succès',
        'green'
      );
      
      logger.info('Monthly maintenance completed successfully');
    } catch (error) {
      logger.error('Monthly maintenance failed', error);
      await webhooks.sendDiscordAlert(
        'Échec Maintenance Mensuelle',
        `La maintenance mensuelle a échoué: ${error.message}`,
        'red'
      );
    }
  }

  async checkSSLExpiry() {
    try {
      const { execSync } = require('child_process');
      const result = execSync('openssl x509 -in /etc/letsencrypt/live/*/cert.pem -noout -dates').toString();
      
      const expiryMatch = result.match(/notAfter=(.+)/);
      if (expiryMatch) {
        const expiryDate = new Date(expiryMatch[1]);
        const now = new Date();
        const daysUntilExpiry = Math.ceil((expiryDate - now) / (1000 * 60 * 60 * 24));
        
        if (daysUntilExpiry <= 30) {
          await webhooks.sendDiscordAlert(
            'Expiration SSL Proche',
            `Le certificat SSL expire dans ${daysUntilExpiry} jours (${expiryDate.toLocaleDateString()})`,
            'orange'
          );
        }
      }
    } catch (error) {
      logger.error('SSL check failed', error);
    }
  }
}

module.exports = new MaintenanceScheduler();
```

## 📋 Procédures de restauration

### Restauration depuis sauvegarde
```bash
#!/bin/bash
# scripts/restore-backup.sh

BACKUP_FILE=$1

if [ -z "$BACKUP_FILE" ]; then
    echo "Usage: $0 <backup-file.tar.gz>"
    exit 1
fi

if [ ! -f "$BACKUP_FILE" ]; then
    echo "❌ Fichier de sauvegarde non trouvé: $BACKUP_FILE"
    exit 1
fi

echo "🔄 Restauration depuis $BACKUP_FILE"

# Arrêter les services
echo "⏹️  Arrêt des services..."
sudo systemctl stop nginx
sudo systemctl stop spotify-connect
pm2 stop all 2>/dev/null || true

# Sauvegarde de sécurité de l'état actuel
echo "💾 Sauvegarde de sécurité..."
./scripts/emergency-backup.sh

# Extraction de la sauvegarde
TEMP_DIR="/tmp/restore-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$TEMP_DIR"
tar -xzf "$BACKUP_FILE" -C "$TEMP_DIR"

# Restaurer les fichiers
echo "📂 Restauration des fichiers..."
if [ -f "$TEMP_DIR/.env.production" ]; then
    cp "$TEMP_DIR/.env.production" server/
fi

if [ -f "$TEMP_DIR/ecosystem.config.js" ]; then
    cp "$TEMP_DIR/ecosystem.config.js" ./
fi

if [ -f "$TEMP_DIR/nginx.conf" ]; then
    sudo cp "$TEMP_DIR/nginx.conf" /etc/nginx/sites-available/spotify-connect
fi

# Redémarrer les services
echo "▶️  Redémarrage des services..."
sudo systemctl start nginx
sudo systemctl start spotify-connect
pm2 start ecosystem.config.js --env production 2>/dev/null || true

# Vérifier que tout fonctionne
sleep 10
if curl -f http://localhost:5000/health; then
    echo "✅ Restauration réussie"
    rm -rf "$TEMP_DIR"
else
    echo "❌ Échec de la restauration"
    exit 1
fi
```

## 📋 Checklist de maintenance

### Maintenance préventive
- [ ] Scripts de vérification quotidienne configurés
- [ ] Rotation automatique des logs
- [ ] Surveillance de l'espace disque
- [ ] Monitoring de la mémoire
- [ ] Alertes configurées

### Maintenance d'urgence
- [ ] Procédures d'incident documentées
- [ ] Scripts de sauvegarde d'urgence testés
- [ ] Contacts d'escalade définis
- [ ] Procédures de rollback validées

### Maintenance programmée
- [ ] Calendrier de maintenance défini
- [ ] Notifications automatiques configurées
- [ ] Fenêtres de maintenance planifiées
- [ ] Procédures de mise à jour testées

---

[← Retour à Logs et monitoring](Logs-et-monitoring) | [Retour au wiki](Home) | [Suivant : Troubleshooting →](Troubleshooting)