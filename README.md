# Docker Python PostgreSQL Project

Projet d’apprentissage autour de Docker, Flask et PostgreSQL afin de comprendre les bases de la conteneurisation et l’orchestration de services avec Docker Compose.

## 📌 Objectif du projet

Ce projet permet de découvrir :

* Docker et les conteneurs
* Docker Compose
* Flask avec Python
* PostgreSQL
* les volumes persistants
* la communication entre conteneurs
* les bases d’une architecture backend conteneurisée

L’application Flask communique avec une base PostgreSQL via un réseau Docker interne.

---

# 🏗️ Architecture

```text id="duzic6"
.
├── app.py
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
└── README.md
```

---

# 🐳 Dockerfile

Le `Dockerfile` sert à construire l’image Docker de l’application Flask.

```dockerfile id="0nmy7r"
FROM python:3.9-slim

WORKDIR /app

COPY requirements.txt requirements.txt
RUN pip install -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["flask", "run", "--host=0.0.0.0"]
```

## Explications

### `FROM python:3.9-slim`

Utilise une image Python légère.

👉 Réduire la taille des images est important :

* builds plus rapides
* déploiements plus rapides
* moins de stockage utilisé
* réduction des coûts infrastructure/cloud

---

### `WORKDIR /app`

Définit le dossier de travail dans le conteneur.

---

### `COPY requirements.txt requirements.txt`

Copie le fichier des dépendances.

---

### `RUN pip install -r requirements.txt`

Installe les dépendances Python.

---

### `COPY . .`

Copie l’ensemble du projet dans le conteneur.

---

### `EXPOSE 5000`

Expose le port Flask.

---

### `CMD ["flask", "run", "--host=0.0.0.0"]`

Commande exécutée au démarrage du conteneur.

---

# ⚙️ Docker Compose

Le fichier `docker-compose.yml` permet de lancer plusieurs services ensemble.

```yaml id="utl64s"
services:
  db:
    image: postgres:13
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: library_management
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  web:
    build: .
    command: flask run --host=0.0.0.0
    volumes:
      - .:/app
    ports:
      - "5000:5000"
    depends_on:
      - db
    environment:
      FLASK_APP: app.py
      FLASK_ENV: development
      SQLALCHEMY_DATABASE_URI: postgresql://postgres:postgres@db/library_management

volumes:
  postgres_data:
```

---

# 🔗 Communication entre conteneurs

Docker Compose crée automatiquement un réseau interne.

Dans :

```text id="nz3h6x"
postgresql://postgres:postgres@db/library_management
```

👉 `db` correspond directement au nom du service PostgreSQL.

Cela permet à Flask de communiquer avec PostgreSQL sans configuration réseau complexe.

---

# 💾 Persistance des données

Le volume :

```yaml id="j2ppx4"
postgres_data:/var/lib/postgresql/data
```

permet de conserver les données PostgreSQL même après l’arrêt du conteneur.

Sans volume, les données seraient supprimées avec le conteneur.

---

# 🔐 Sécurité

Dans ce projet d’apprentissage, les identifiants PostgreSQL sont présents directement dans le fichier Compose :

```yaml id="e4o2vc"
POSTGRES_PASSWORD: postgres
```

⚠️ Ce n’est pas une bonne pratique en production.

En environnement réel, il est recommandé d’utiliser :

* un fichier `.env`
* des variables d’environnement
* ou un gestionnaire de secrets

afin de protéger les informations sensibles.

---

# 🚀 Lancer le projet

## Construire et démarrer les conteneurs

```bash id="rj0qzm"
docker compose up --build
```

---

## Vérifier les conteneurs

```bash id="m6z1xm"
docker ps
```

---

## Arrêter les conteneurs

```bash id="uy2w7u"
docker compose down
```

---

# 📚 Technologies utilisées

* Python
* Flask
* PostgreSQL
* Docker
* Docker Compose

---

# 🎯 Objectifs pédagogiques

Ce projet m’a permis de mieux comprendre :

* la conteneurisation
* les images Docker
* les volumes
* les réseaux Docker
* l’orchestration avec Docker Compose
* les bases des environnements DevOps

---

# 📌 Améliorations possibles

* ajout d’un fichier `.env`
* mise en place d’un reverse proxy Nginx
* CI/CD avec GitHub Actions
* monitoring
* déploiement cloud
* Kubernetes

---

# 👨‍💻 Auteur

Projet réalisé dans le cadre d’un apprentissage autour du DevOps et de la conteneurisation.
