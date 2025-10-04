# 🖥️ Configuration serveur

Guide complet pour configurer le serveur de production de Spotify Connect.

## 🌐 Serveur web (Nginx)

### Installation Nginx
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install nginx

# CentOS/RHEL
sudo yum install nginx

# Vérifier l'installation
nginx -v
sudo systemctl status nginx
```

### Configuration Nginx
```nginx
# /etc/nginx/sites-available/spotify-connect
server {
    listen 80;
    server_name votre-domaine.com www.votre-domaine.com;
    
    # Redirection HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name votre-domaine.com www.votre-domaine.com;
    
    # Certificats SSL
    ssl_certificate /etc/letsencrypt/live/votre-domaine.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/votre-domaine.com/privkey.pem;
    
    # Configuration SSL sécurisée
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers off;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;
    
    # Headers de sécurité
    add_header X-Frame-Options DENY always;
    add_header X-Content-Type-Options nosniff always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload" always;
    
    # Gzip compression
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
    
    # Client React (fichiers statiques)
    location / {
        root /var/www/spotify-connect;
        try_files $uri $uri/ /index.html;
        
        # Cache pour les assets
        location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
            expires 1y;
            add_header Cache-Control "public, immutable";
        }
    }
    
    # API Backend
    location /api/ {
        proxy_pass http://localhost:5000/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
        
        # Timeouts
        proxy_connect_timeout       60s;
        proxy_send_timeout          60s;
        proxy_read_timeout          60s;
    }
    
    # Socket.IO
    location /socket.io/ {
        proxy_pass http://localhost:5000/socket.io/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
    
    # Logs
    access_log /var/log/nginx/spotify-connect.access.log;
    error_log /var/log/nginx/spotify-connect.error.log;
}
```

### Activation de la configuration
```bash
# Créer le lien symbolique
sudo ln -s /etc/nginx/sites-available/spotify-connect /etc/nginx/sites-enabled/

# Tester la configuration
sudo nginx -t

# Recharger Nginx
sudo systemctl reload nginx
```

## 🔒 SSL/HTTPS avec Let's Encrypt

### Installation Certbot
```bash
# Ubuntu/Debian
sudo apt install snapd
sudo snap install core; sudo snap refresh core
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot

# CentOS/RHEL
sudo yum install epel-release
sudo yum install certbot python3-certbot-nginx
```

### Génération du certificat
```bash
# Générer le certificat automatiquement
sudo certbot --nginx -d votre-domaine.com -d www.votre-domaine.com

# Vérifier le certificat
sudo certbot certificates

# Test de renouvellement
sudo certbot renew --dry-run
```

### Auto-renouvellement
```bash
# Ajouter une tâche cron
echo "0 12 * * * /usr/bin/certbot renew --quiet" | sudo crontab -

# Ou utiliser un timer systemd
sudo systemctl enable certbot.timer
sudo systemctl start certbot.timer
```

## 🐳 Docker (optionnel)

### Dockerfile serveur
```dockerfile
# server/Dockerfile
FROM node:18-alpine

WORKDIR /app

# Copier package.json et installer les dépendances
COPY package*.json ./
RUN npm ci --only=production

# Copier le code source
COPY . .

# Utilisateur non-root pour la sécurité
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nextjs -u 1001
USER nextjs

EXPOSE 5000

CMD ["npm", "start"]
```

### Docker Compose
```yaml
# docker-compose.prod.yml
version: '3.8'

services:
  spotify-connect-server:
    build:
      context: ./server
      dockerfile: Dockerfile
    ports:
      - "5000:5000"
    environment:
      - NODE_ENV=production
      - PORT=5000
    env_file:
      - ./server/.env.production
    restart: unless-stopped
    volumes:
      - ./logs:/app/logs
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:5000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./client/build:/var/www/spotify-connect
      - /etc/letsencrypt:/etc/letsencrypt
    depends_on:
      - spotify-connect-server
    restart: unless-stopped

  redis:
    image: redis:alpine
    ports:
      - "6379:6379"
    restart: unless-stopped
    volumes:
      - redis_data:/data

volumes:
  redis_data:
```

## 🔥 Firewall (UFW)

### Configuration UFW
```bash
# Réinitialiser UFW
sudo ufw --force reset

# Politique par défaut
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Autoriser SSH
sudo ufw allow ssh
sudo ufw allow 22

# Autoriser HTTP/HTTPS
sudo ufw allow 'Nginx Full'
sudo ufw allow 80
sudo ufw allow 443

# Autoriser le port de l'application (si direct)
# sudo ufw allow 5000

# Activer UFW
sudo ufw enable

# Vérifier le statut
sudo ufw status verbose
```

### Règles avancées
```bash
# Limiter les connexions SSH
sudo ufw limit ssh

# Autoriser depuis des IPs spécifiques
sudo ufw allow from 192.168.1.0/24 to any port 22

# Bloquer des IPs
sudo ufw deny from 192.168.1.100
```

## 📊 Monitoring système

### Htop pour le monitoring
```bash
# Installation
sudo apt install htop

# Surveillance
htop
```

### Netstat pour les ports
```bash
# Vérifier les ports en écoute
sudo netstat -tlnp | grep :80
sudo netstat -tlnp | grep :443
sudo netstat -tlnp | grep :5000
```

### Logs système
```bash
# Logs Nginx
sudo tail -f /var/log/nginx/error.log
sudo tail -f /var/log/nginx/access.log

# Logs système
sudo journalctl -u nginx -f
sudo journalctl -u spotify-connect -f
```

## 🗄️ Base de données (optionnel)

### Redis pour les sessions
```bash
# Installation Redis
sudo apt install redis-server

# Configuration Redis
sudo nano /etc/redis/redis.conf

# Modifications recommandées :
# supervised systemd
# maxmemory 256mb
# maxmemory-policy allkeys-lru
# save 900 1
# save 300 10
# save 60 10000

# Redémarrer Redis
sudo systemctl restart redis-server
sudo systemctl enable redis-server
```

### PostgreSQL (pour analytics)
```bash
# Installation PostgreSQL
sudo apt install postgresql postgresql-contrib

# Configuration utilisateur
sudo -u postgres psql
CREATE DATABASE spotify_connect;
CREATE USER spotify_user WITH ENCRYPTED PASSWORD 'mot_de_passe_fort';
GRANT ALL PRIVILEGES ON DATABASE spotify_connect TO spotify_user;
\q
```

## 🚀 Optimisations performance

### Optimisations Node.js
```bash
# Variables d'environnement pour la production
export NODE_ENV=production
export UV_THREADPOOL_SIZE=16
export NODE_OPTIONS="--max-old-space-size=2048"
```

### Optimisations système
```bash
# Augmenter les limites de fichiers
echo "* soft nofile 65536" | sudo tee -a /etc/security/limits.conf
echo "* hard nofile 65536" | sudo tee -a /etc/security/limits.conf

# Optimisations réseau
echo "net.core.somaxconn = 65535" | sudo tee -a /etc/sysctl.conf
echo "net.ipv4.tcp_max_syn_backlog = 65535" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

## 🔐 Sécurité avancée

### Fail2Ban pour la protection
```bash
# Installation
sudo apt install fail2ban

# Configuration Nginx
sudo nano /etc/fail2ban/jail.local

# Contenu :
[DEFAULT]
bantime = 3600
findtime = 600
maxretry = 5

[nginx-http-auth]
enabled = true
port = http,https
logpath = /var/log/nginx/error.log

[nginx-limit-req]
enabled = true
port = http,https
logpath = /var/log/nginx/error.log
maxretry = 10

# Redémarrer Fail2Ban
sudo systemctl restart fail2ban
```

### Mise à jour automatique
```bash
# Configuration unattended-upgrades
sudo apt install unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades

# Configuration
sudo nano /etc/apt/apt.conf.d/50unattended-upgrades
```

## 📋 Checklist de déploiement

### Avant le déploiement
- [ ] Serveur configuré avec utilisateur non-root
- [ ] Firewall UFW activé et configuré
- [ ] Node.js et npm installés
- [ ] Nginx installé et configuré
- [ ] Certificat SSL Let's Encrypt généré
- [ ] DNS pointant vers le serveur
- [ ] Variables d'environnement configurées

### Après le déploiement
- [ ] Application accessible en HTTPS
- [ ] Redirections HTTP → HTTPS fonctionnelles
- [ ] API accessible via Nginx
- [ ] Socket.IO fonctionnel
- [ ] Logs configurés et accessibles
- [ ] Monitoring en place
- [ ] Sauvegardes configurées

---

[← Retour à Composants React](Composants-React) | [Retour au wiki](Home) | [Suivant : Variables d'environnement →](Variables-environnement)