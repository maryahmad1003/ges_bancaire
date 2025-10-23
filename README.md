# API de Gestion Bancaire

Une API REST complète pour la gestion des comptes bancaires et transactions, développée avec Laravel 11.

## 🚀 Déploiement

### Prérequis

- Docker & Docker Compose
- Git
- PHP 8.2+
- Composer
- Node.js & npm

### Installation avec Docker

1. **Cloner le projet**
   ```bash
   git clone <repository-url>
   cd laravel1wane
   ```

2. **Configuration de l'environnement**
   ```bash
   cp .env.example .env
   # Modifier les variables d'environnement selon vos besoins
   ```

3. **Lancer les conteneurs**
   ```bash
   docker-compose up -d --build
   ```

4. **Exécuter les migrations**
   ```bash
   docker-compose exec app php artisan migrate
   ```

5. **Générer la documentation Swagger**
   ```bash
   docker-compose exec app php artisan l5-swagger:generate
   ```

### Installation traditionnelle

1. **Installer les dépendances**
   ```bash
   composer install --optimize-autoloader --no-dev
   npm install && npm run build
   ```

2. **Configuration**
   ```bash
   cp .env.example .env
   php artisan key:generate
   php artisan config:cache
   php artisan route:cache
   php artisan view:cache
   ```

3. **Base de données**
   ```bash
   php artisan migrate
   php artisan db:seed
   ```

4. **Documentation**
   ```bash
   php artisan l5-swagger:generate
   ```

## 📚 Documentation API

Une fois déployée, la documentation Swagger est accessible à :
**http://localhost/api/documentation**

### Endpoints principaux

#### Comptes
- `GET /api/comptes` - Lister tous les comptes
- `POST /api/comptes` - Créer un compte
- `GET /api/comptes/{id}` - Afficher un compte
- `PUT /api/comptes/{id}` - Modifier un compte
- `DELETE /api/comptes/{id}` - Supprimer un compte
- `POST /api/comptes/transfer` - Virement entre comptes

#### Transactions
- `POST /api/transactions` - Créer une transaction
- `GET /api/transactions/{id}` - Afficher une transaction
- `GET /api/clients/{clientId}/transactions` - Transactions d'un client

#### Utilisateur
- `GET /user` - Informations utilisateur connecté

## 🔧 Technologies utilisées

- **Laravel 11** - Framework PHP
- **PostgreSQL** - Base de données
- **Redis** - Cache & sessions
- **Swagger/OpenAPI** - Documentation API
- **Docker** - Conteneurisation
- **Nginx** - Serveur web

## 🗄️ Base de données

Le projet utilise PostgreSQL avec les tables principales :
- `users` - Utilisateurs
- `clients` - Clients
- `comptes` - Comptes bancaires
- `transactions` - Transactions

## 🔐 Authentification

L'API utilise Laravel Passport pour l'authentification OAuth2.

## 📦 Scripts disponibles

- `deploy.sh` - Script de déploiement automatisé
- `docker-compose.yml` - Configuration Docker
- `Dockerfile` - Image Docker personnalisée

## 🚀 Déploiement en production

1. **Configurer le domaine** dans `.env`
2. **Activer SSL/HTTPS**
3. **Configurer les variables d'environnement**
4. **Exécuter le script de déploiement** : `./deploy.sh production`

## 📞 Support

Pour toute question ou problème, veuillez consulter la documentation ou ouvrir une issue.
# ges_bancaire
