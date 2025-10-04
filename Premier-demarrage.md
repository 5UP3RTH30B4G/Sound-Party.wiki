# 🚀 Premier démarrage

Guide pour lancer Spotify Connect pour la première fois après l'installation et la configuration.

## ✅ Prérequis

Avant le premier démarrage, assurez-vous que :

- [Installation](Installation) complète effectuée
- [Configuration](Configuration) Spotify terminée
- Variables d'environnement configurées
- Dépendances installées

## 🔍 Vérification rapide

### Script de vérification
```bash
# Depuis la racine du projet
node -e "
console.log('✅ Node.js version:', process.version);
console.log('✅ Répertoire courant:', process.cwd());
console.log('✅ Fichiers .env:', require('fs').existsSync('server/.env') ? 'Présent' : 'Manquant');
"
```

### Test des dépendances
```bash
# Test serveur
cd server && npm list --depth=0

# Test client
cd client && npm list --depth=0
```

## 🚀 Démarrage développement

### Méthode 1 : Démarrage automatique (recommandé)
```bash
# Depuis la racine du projet
npm run dev
```
Cette commande :
- Lance le serveur backend sur http://localhost:5000
- Lance le client React sur http://localhost:3000
- Active le hot reload
- Affiche les logs en temps réel

### Méthode 2 : Démarrage manuel
```bash
# Terminal 1 - Serveur
cd server
npm run dev

# Terminal 2 - Client (nouveau terminal)
cd client
npm start
```

### Méthode 3 : Avec les scripts personnalisés
```bash
# Utiliser le script de déploiement en mode dev
.\script\deploy.cmd dev
```

## 🌐 Première connexion

### 1. Accéder à l'application
1. **Ouvrez votre navigateur**
2. **Allez sur** http://localhost:3000
3. **Vérifiez que la page de connexion s'affiche**

### 2. Authentification Spotify
1. **Cliquez sur "Se connecter avec Spotify"**
2. **Vous êtes redirigé vers Spotify** (si première fois, autorisez l'application)
3. **Acceptez les permissions** demandées
4. **Vous êtes redirigé vers l'application**

### 3. Vérifications post-connexion
- ✅ Votre nom d'utilisateur s'affiche
- ✅ Les contrôles de lecture sont visibles
- ✅ La recherche fonctionne
- ✅ Le chat est disponible
- ✅ La file d'attente s'affiche

## 🔧 Résolution problèmes courants

### Problème : Page ne se charge pas
```bash
# Vérifier que le serveur est lancé
curl http://localhost:5000/health

# Vérifier les logs serveur
cd server && npm run dev
```

**Solutions :**
- Vérifier que le port 5000 n'est pas utilisé
- Contrôler les variables d'environnement
- Redémarrer le serveur

### Problème : Erreur d'authentification Spotify
```
Error: Invalid client credentials
```

**Solutions :**
1. Vérifier `SPOTIFY_CLIENT_ID` et `SPOTIFY_CLIENT_SECRET`
2. Contrôler l'URL de redirection dans le dashboard Spotify
3. Vérifier que l'application Spotify est en mode "Development"

### Problème : CORS Error
```
Access to fetch at 'http://localhost:5000' from origin 'http://localhost:3000' has been blocked by CORS policy
```

**Solutions :**
1. Vérifier `CLIENT_URL` dans server/.env
2. Redémarrer le serveur après modification
3. Contrôler la configuration CORS dans server/index.js

### Problème : Socket.IO ne se connecte pas
```bash
# Tester la connexion WebSocket
curl -X GET \
  'http://localhost:5000/socket.io/?EIO=4&transport=polling'
```

**Solutions :**
- Vérifier que le serveur Socket.IO est démarré
- Contrôler les URLs dans les variables d'environnement client
- Vérifier les logs serveur pour les erreurs Socket.IO

## 📱 Test fonctionnalités

### 1. Test lecture Spotify
1. **Assurez-vous d'avoir Spotify ouvert** (desktop, mobile, ou web)
2. **Dans l'application, recherchez une chanson**
3. **Cliquez sur "Lire"**
4. **Vérifiez que la lecture commence**

### 2. Test multi-utilisateurs
1. **Ouvrez un onglet incognito**
2. **Connectez-vous avec un autre compte Spotify**
3. **Vérifiez que les deux utilisateurs apparaissent**
4. **Testez le chat entre les utilisateurs**

### 3. Test file d'attente collaborative
1. **Utilisateur 1 : Ajoutez une chanson à la file d'attente**
2. **Utilisateur 2 : Vérifiez que la chanson apparaît**
3. **Testez la réorganisation de la file d'attente**

### 4. Test responsive
1. **Ouvrez les outils développeur (F12)**
2. **Activez le mode responsive**
3. **Testez différentes tailles d'écran**
4. **Vérifiez que l'interface s'adapte**

## 🎯 Données de test

### Comptes Spotify de test
Pour les tests, créez des comptes Spotify gratuits :
- Compte principal (Premium recommandé pour tous les contrôles)
- Compte secondaire (gratuit acceptable pour les tests de chat)

### Playlists de test
Créez quelques playlists avec :
- Chansons courtes (pour tests rapides)
- Différents genres musicaux
- Chansons populaires (meilleure compatibilité API)

## 📊 Monitoring initial

### Logs à surveiller

#### Logs serveur (terminal 1)
```
✅ À rechercher :
[INFO] Server running on port 5000
[INFO] Socket.IO initialized
[INFO] User connected: [username]
[INFO] Spotify API call successful

❌ Erreurs à éviter :
[ERROR] Spotify API error
[ERROR] Socket connection failed
[ERROR] Database connection error
```

#### Logs client (terminal 2)
```
✅ À rechercher :
webpack compiled successfully
[WDS] Live Reloading enabled
Connected to Socket.IO server

❌ Erreurs à éviter :
Module not found
CORS error
Failed to fetch
```

### Console navigateur
**Ouvrez F12 → Console** et vérifiez :
```javascript
// Messages attendus
✅ Socket.IO connected
✅ User authenticated
✅ Spotify API ready

// Erreurs à résoudre
❌ Failed to load resource
❌ Uncaught TypeError
❌ WebSocket connection failed
```

## 🎵 Premier test complet

### Scénario de test recommandé
1. **Connexion** → Se connecter avec Spotify
2. **Recherche** → Chercher "Daft Punk"
3. **Lecture** → Lancer "One More Time"
4. **Chat** → Écrire "Hello World!"
5. **File d'attente** → Ajouter 2-3 chansons
6. **Contrôles** → Tester pause/play/suivant
7. **Multi-utilisateur** → Ouvrir second onglet
8. **Responsive** → Tester sur mobile

### Checklist de validation ✅
- [ ] Application accessible sur http://localhost:3000
- [ ] Serveur répond sur http://localhost:5000
- [ ] Authentification Spotify fonctionne
- [ ] Recherche de musique opérationnelle
- [ ] Contrôles de lecture actifs
- [ ] Chat temps réel fonctionnel
- [ ] File d'attente collaborative
- [ ] Interface responsive
- [ ] Socket.IO connecté
- [ ] Logs sans erreurs critiques

## 🔄 Arrêt de l'application

### Développement
```bash
# Dans chaque terminal, appuyez sur
Ctrl + C

# Ou utilisez le script d'arrêt
.\script\stop.cmd
```

### Vérification de l'arrêt
```bash
# Vérifier que les ports sont libérés
netstat -an | findstr ":3000"
netstat -an | findstr ":5000"
```

## 📚 Prochaines étapes

Après le premier démarrage réussi :

1. **[Développement](Architecture)** - Comprendre l'architecture
2. **[API Endpoints](API-Endpoints)** - Documentation API
3. **[Déploiement](Scripts-de-deploiement)** - Mise en production
4. **[Troubleshooting](Troubleshooting)** - Résolution de problèmes

---

[← Retour à Configuration](Configuration) | [Retour au wiki](Home) | [Suivant : Architecture →](Architecture)