# n8n - Plateforme d'Automatisation des Workflows

Ce docker-compose ajoute n8n à votre environnement de développement existant.

## 🚀 Qu'est-ce que n8n ?

n8n est une plateforme d'automatisation open-source qui vous permet de :
- Créer des workflows automatisés
- Connecter différents services et APIs
- Automatiser des tâches répétitives
- Traiter des données entre applications

## 📋 Prérequis

1. **Environnement principal démarré** :
   ```bash
   docker-compose up -d
   ```
   _(MySQL et Redis doivent être en cours d'exécution)_

2. **Fichier .env configuré** avec les variables n8n

## 🎯 Démarrage de n8n

```bash
# Démarrer n8n (en plus de l'environnement principal)
docker-compose -f docker-compose.n8n.yml up -d

# Ou tout démarrer ensemble
docker-compose up -d && docker-compose -f docker-compose.n8n.yml up -d
```

## 🌐 Accès à n8n

| Service | URL | Port | Identifiants |
|---------|-----|------|--------------|
| n8n Interface | http://localhost:5678 | 5678 | Voir fichier .env |

**Identifiants par défaut** :
- Utilisateur : `admin` (configurable dans .env)
- Mot de passe : `n8n_password_123` (configurable dans .env)

## 🔧 Configuration

### Base de données
- **Type** : MySQL (utilise votre instance existante)
- **Base** : `n8n_db` (créée automatiquement)
- **Utilisateur** : Utilise le même que NPM (`npm_user`)

### Authentification
- **Méthode** : Authentification basique activée
- **Sécurité** : Modifiez les identifiants dans le fichier `.env`

### Webhooks
- **URL** : http://localhost:5678
- **Configuration** : Modifiable via `N8N_WEBHOOK_URL`

## 📁 Persistance des données

- **Volume** : `n8n_data` - Contient tous les workflows et configurations
- **Localisation** : `/home/node/.n8n` dans le container

## 🔗 Intégration avec l'environnement

### Connexions disponibles
- **MySQL** : `mysql:3306` (interne) ou `localhost:3307` (externe)
- **Redis** : `redis:6379` (interne) ou `localhost:6380` (externe)
- **Nginx Proxy Manager** : Pour exposer n8n via un domaine

### Réseau
- Utilise le réseau `dev-network` existant
- Communication directe avec tous les autres services

## 🛠️ Commandes utiles

```bash
# Démarrer seulement n8n
docker-compose -f docker-compose.n8n.yml up -d

# Voir les logs de n8n
docker-compose -f docker-compose.n8n.yml logs -f n8n

# Arrêter n8n
docker-compose -f docker-compose.n8n.yml down

# Redémarrer n8n
docker-compose -f docker-compose.n8n.yml restart n8n

# Accéder au shell de n8n
docker-compose -f docker-compose.n8n.yml exec n8n sh

# Tout arrêter (environnement principal + n8n)
docker-compose down && docker-compose -f docker-compose.n8n.yml down
```

## 🌍 Configuration pour production

Pour exposer n8n via Nginx Proxy Manager :

1. **Accédez à NPM** : http://localhost:81
2. **Créez un Proxy Host** :
   - Domain : `n8n.votre-domaine.com`
   - Forward Host : `n8n`
   - Forward Port : `5678`
3. **Activez SSL** avec Let's Encrypt

## 🔐 Variables d'environnement

```bash
# Variables n8n dans .env
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=votre_mot_de_passe
N8N_DATABASE_NAME=n8n_db
N8N_HOST=localhost
N8N_WEBHOOK_URL=http://localhost:5678
```

## 🚨 Sécurité

⚠️ **Important pour la production** :
1. Changez les mots de passe par défaut
2. Utilisez HTTPS via NPM
3. Configurez des restrictions d'accès
4. Activez l'authentification OAuth si nécessaire
5. Limitez l'accès au port 5678 depuis l'extérieur

## 📚 Ressources

- [Documentation officielle n8n](https://docs.n8n.io/)
- [Galerie de workflows](https://n8n.io/workflows/)
- [Communauté n8n](https://community.n8n.io/)
