<html>
<body>
<h1>🚀 Guide de Déploiement (Production)</h1>
<h2>📦 Vue d’ensemble</h2>
<p>Ce guide explique comment <strong>déployer Spotify Connect en production</strong>, de l’installation serveur à la configuration SSL, en passant par les scripts de déploiement automatisés et l’optimisation de l’application.</p>
<h3>🖥️ Prérequis Serveur</h3>
<ul>
<li>
<p><strong>OS</strong> : Ubuntu 20.04+ ou Debian 11+</p>
</li>
<li>
<p><strong>RAM</strong> : 2 Go minimum (4 Go recommandé)</p>
</li>
<li>
<p><strong>CPU</strong> : 2 cœurs minimum</p>
</li>
<li>
<p><strong>Stockage</strong> : 10 Go libre</p>
</li>
<li>
<p><strong>Réseau</strong> : IP publique + nom de domaine</p>
</li>
</ul>
<h3>🛠️ Services requis</h3>
<ul>
<li>
<p><strong>Node.js</strong> ≥ 18 (LTS recommandé)</p>
</li>
<li>
<p><strong>PM2</strong> – Gestionnaire de processus Node.js</p>
</li>
<li>
<p><strong>Nginx</strong> – Proxy inverse et serveur statique</p>
</li>
<li>
<p><strong>Certbot</strong> – SSL automatique (Let's Encrypt)</p>
</li>
</ul>
<hr>
<h2>⚙️ Installation Serveur</h2>
<h3>1. Mise à jour du système</h3>
<pre><code class="language-bash">sudo apt update &amp;&amp; sudo apt upgrade -y
sudo apt install curl git build-essential
</code></pre>
<h3>2. Installation Node.js et PM2</h3>
<pre><code class="language-bash">curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs
sudo npm install -g pm2
pm2 startup
</code></pre>
<h3>3. Installation Nginx et Certbot</h3>
<pre><code class="language-bash">sudo apt install nginx
sudo systemctl enable nginx &amp;&amp; sudo systemctl start nginx
sudo apt install certbot python3-certbot-nginx
</code></pre>
<hr>
<h2>📁 Déploiement de l’application</h2>
<h3>1. Cloner et préparer le projet</h3>
<pre><code class="language-bash">git clone https://github.com/votre-repo/spotify-connect.git
cd spotify-connect
npm install

cd client
npm install
npm run build
cd ..
</code></pre>
<h3>2. Créer le fichier <code inline="">.env</code></h3>
<pre><code class="language-env">SPOTIFY_CLIENT_ID=xxx
SPOTIFY_CLIENT_SECRET=xxx
SPOTIFY_REDIRECT_URI=https://votre-domaine.com/auth/callback

PORT=3001
NODE_ENV=production
SESSION_SECRET=chaine_unique

CLIENT_URL=https://votre-domaine.com
SERVER_URL=https://votre-domaine.com
SECURE_COOKIES=true
</code></pre>
<h3>3. Lancer l’application avec PM2</h3>
<pre><code class="language-bash">pm2 start ecosystem.config.js --env production
pm2 save
</code></pre>
<hr>
<h2>🧰 Scripts de déploiement automatisés</h2>
<p>Le dossier <code inline="">script/</code> propose une suite de scripts pour simplifier et sécuriser le déploiement.</p>
<h3>📋 Principaux scripts</h3>

Script | Fonction | Points forts
-- | -- | --
deploy-menu.cmd | Menu interactif | Interface tout-en-un
setup-ssh-keys.cmd | Config auto des clés SSH | Authentification sans mot de passe
deploy-auto.cmd | Déploiement intelligent | Détection automatique de l’auth
ssh-password-manager.cmd | Gestion des mots de passe | Sauvegarde chiffrée
fix-mobile-ui.cmd | Correctifs mobiles | Interface responsive
test-ssh.cmd | Diagnostic SSH | Pré-requis & connectivité
logs-ssh.cmd | Logs et monitoring | Contrôle distant


<h3>🪜 Workflow recommandé</h3>
<ol>
<li>
<p>Configurer le serveur (<code inline="">configure-ssh.cmd</code>)</p>
</li>
<li>
<p>Configurer l’authentification (<code inline="">setup-ssh-keys.cmd</code> ou <code inline="">ssh-password-manager.cmd</code>)</p>
</li>
<li>
<p>Tester la connexion (<code inline="">test-ssh.cmd</code>)</p>
</li>
<li>
<p>Déployer automatiquement (<code inline="">deploy-auto.cmd</code>)</p>
</li>
</ol>
<hr>
<h2>🌐 Configuration Nginx (production)</h2>
<p>Créer <code inline="">/etc/nginx/sites-available/spotify-connect</code> :</p>
<pre><code class="language-nginx">server {
    listen 80;
    server_name votre-domaine.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name votre-domaine.com;

    ssl_certificate /etc/letsencrypt/live/votre-domaine.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/votre-domaine.com/privkey.pem;

    location / {
        root /var/www/spotify-connect/client/build;
        index index.html;
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://127.0.0.1:3001;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    location /socket.io/ {
        proxy_pass http://127.0.0.1:3001/socket.io/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
</code></pre>
<p>Activer la config :</p>
<pre><code class="language-bash">sudo ln -s /etc/nginx/sites-available/spotify-connect /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
</code></pre>
<hr>
<h2>🔒 SSL et HTTPS</h2>
<p>Générer et installer les certificats SSL :</p>
<pre><code class="language-bash">sudo certbot --nginx -d votre-domaine.com
</code></pre>
<p>Renouvellement automatique :</p>
<pre><code class="language-bash">sudo crontab -e
# Ajouter :
0 12 * * * /usr/bin/certbot renew --quiet
</code></pre>
<hr>
<h2>🛠️ Commandes de gestion</h2>
<h3>PM2</h3>
<pre><code class="language-bash">pm2 status              # État des processus
pm2 logs spotify-connect # Logs en temps réel
pm2 restart spotify-connect # Redémarrage
</code></pre>
<h3>Nginx</h3>
<pre><code class="language-bash">sudo nginx -t
sudo systemctl reload nginx
sudo tail -f /var/log/nginx/error.log
</code></pre>
<hr>
<h2>🔍 Dépannage rapide</h2>
<h3>Application ne démarre pas</h3>
<pre><code class="language-bash">pm2 logs spotify-connect --lines 50
sudo netstat -tlnp | grep :3001
</code></pre>
<h3>Problèmes SSL</h3>
<pre><code class="language-bash">sudo certbot certificates
sudo certbot renew
sudo nginx -t
</code></pre>
<h3>Erreurs OAuth Spotify</h3>
<ul>
<li>
<p>Vérifier <code inline="">SPOTIFY_REDIRECT_URI</code></p>
</li>
<li>
<p>S’assurer que les URLs autorisées sont correctes</p>
</li>
<li>
<p>Recréer les clés si nécessaire</p>
</li>
</ul>
<hr>
<h2>📊 Sécurité &amp; Optimisation</h2>
<h3>🔐 Sécurité</h3>
<ul>
<li>
<p>Utiliser des clés SSH RSA 4096 bits</p>
</li>
<li>
<p>Encodage Base64 des mots de passe sauvegardés</p>
</li>
<li>
<p>Fichiers sensibles ignorés par Git</p>
</li>
<li>
<p>Activation de pare-feu et headers HTTP sécurisés</p>
</li>
</ul>
<h3>⚡ Performance</h3>
<ul>
<li>
<p>Gzip activé dans Nginx</p>
</li>
<li>
<p>Cache statique (<code inline="">expires 1y</code>)</p>
</li>
<li>
<p>CDN pour les assets statiques</p>
</li>
</ul>
<h3>📈 Scalabilité</h3>
<ul>
<li>
<p>Load balancer avec Nginx upstream</p>
</li>
<li>
<p>Sessions Redis pour plusieurs serveurs</p>
</li>
<li>
<p>Monitoring avec Prometheus + Grafana</p>
</li>
</ul>

</body>
</html>