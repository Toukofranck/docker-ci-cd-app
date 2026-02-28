# Docker CI/CD Application

Une application Node.js simple avec un pipeline CI/CD complet utilisant Docker et GitHub Actions.

## 📋 Fonctionnalités

- ✅ Application Express.js containerisée
- ✅ Pipeline CI/CD automatisé avec GitHub Actions
- ✅ Construction et push automatiques d'images Docker
- ✅ Cache optimisé pour les builds
- ✅ Support multi-branch (main, develop)

## 🚀 Démarrage rapide

### Prérequis
- Docker
- Node.js 18+
- Docker Hub account (pour le push d'images)

### Installation locale

```bash
# Cloner le dépôt
git clone https://github.com/Toukofranck/docker-ci-cd-app.git
cd docker-ci-cd-app

# Installer les dépendances
npm install

# Démarrer l'application
npm start
```

### Avec Docker

```bash
# Construire l'image
docker build -t docker-ci-cd-app:latest .

# Lancer le conteneur
docker run -p 3000:3000 docker-ci-cd-app:latest

# Vérifier la santé de l'application
curl http://localhost:3000/health
```

## 🔄 Pipeline CI/CD

Le pipeline GitHub Actions effectue automatiquement les étapes suivantes :

1. **Checkout** : Récupère le code
2. **Setup Buildx** : Configure Docker Buildx pour les builds optimisés
3. **Authentification** : Se connecte à Docker Hub
4. **Metadata** : Génère les tags et labels appropriés
5. **Build & Push** : Construit l'image et la pousse vers Docker Hub
6. **Cache** : Optimise les builds futurs avec le cache GitHub Actions

### Déclencheurs du pipeline

- Push sur `main` ou `develop`
- Pull requests vers `main`

## 🔐 Configuration requise

Pour utiliser le pipeline CI/CD, vous devez configurer les secrets GitHub :

1. Allez dans **Settings > Secrets and variables > Actions**
2. Ajoutez les secrets suivants :
   - `DOCKER_USERNAME` : Votre nom d'utilisateur Docker Hub
   - `DOCKER_PASSWORD` : Votre token Docker Hub (ou mot de passe)

## 📝 Endpoints disponibles

- `GET /` : Retourne les informations de l'application
- `GET /health` : Vérification de la santé de l'application
- `GET /api/info` : Informations détaillées de l'application

## 🏗️ Structure du projet

```
.
├── .github/
│   └── workflows/
│       └── docker-ci-cd.yml      # Configuration CI/CD
├── Dockerfile                     # Configuration Docker
├── .dockerignore                 # Fichiers à ignorer pour Docker
├── .gitignore                    # Fichiers à ignorer pour Git
├── package.json                  # Dépendances Node.js
├── server.js                     # Serveur Express
└── README.md                     # Cette documentation
```

## 🛠️ Développement

Pour développer localement :

```bash
npm run dev
```

Pour exécuter les tests :

```bash
npm test
```

## 📦 Versions des images

Les images Docker sont tagguées automatiquement :

- `latest` : Dernière version sur main
- `main-sha...` : Tag basé sur le commit
- `v1.0.0` : Tags sémantiques (si présents)

## 📚 Ressources supplémentaires

- [Documentation Docker](https://docs.docker.com/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Docker Hub](https://hub.docker.com/)

## 📄 License

MIT

## 👤 Auteur

Toukofranck
