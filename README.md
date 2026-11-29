---
title: Monitoring API
emoji: 🚀
colorFrom: blue
colorTo: purple
sdk: docker
app_file: app.py
pinned: false
---

# MLOps — Churn Prediction, Monitoring & Optimization

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-Runtime-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![CI/CD](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57)

## Présentation du projet

Ce projet met en œuvre une architecture MLOps pour le déploiement, le monitoring et l'optimisation d'un modèle de Machine Learning spécialisé dans la prédiction du churn.

Il couvre plusieurs étapes du cycle de vie d'un modèle : exposition via une API REST, suivi des performances opérationnelles, optimisation de l'inférence et suivi du data drift.

## Objectifs

- Déployer un modèle Random Forest via FastAPI.
- Automatiser les tests et le déploiement avec GitHub Actions.
- Surveiller les performances de l'API.
- Optimiser les temps d'inférence avec ONNX Runtime.
- Centraliser les indicateurs dans un dashboard Streamlit.
- Assurer la traçabilité des prédictions.
- Intégrer le suivi du data drift.

## Résultats d'optimisation

Les résultats expérimentaux renseignés dans le dashboard montrent une amélioration importante des performances après conversion du modèle vers ONNX Runtime.

| Indicateur | Scikit-learn | ONNX Runtime |
|---|---:|---:|
| Latence API | 1 227,96 ms | 200 ms |
| Temps d'inférence pour 1 000 prédictions | 3,3327 s | 0,0674 s |
| Régression signalée | Non | Non |

### Gains observés

- Accélération de l'inférence : **49,45x**
- Réduction de la latence API : **83,7 %**

Ces résultats correspondent aux benchmarks renseignés dans le dashboard et dépendent des conditions expérimentales.

## Architecture du système

```mermaid
flowchart TD
    A[Client] --> B[FastAPI]
    B --> C[Validation Pydantic]
    C --> D[Modèle ML]
    D --> E[Prédiction du churn]
    E --> F[Stockage SQLAlchemy]
    F -.-> G[Fallback CSV]
    B --> H[Middleware Monitoring]
    H --> I[SQLite]
    I --> J[Dashboard Streamlit]
    K[Benchmarks ONNX] --> J
    L[Rapport Data Drift] --> J
```

## Fonctionnalités

### API de prédiction

- Validation des données avec Pydantic.
- Prédiction du churn.
- Documentation interactive Swagger.
- Vérification de la disponibilité de l'API.
- Versionnement du modèle.

### Monitoring opérationnel

Le middleware collecte les informations suivantes :

- Identifiant unique de la requête.
- Endpoint et méthode HTTP.
- Code de statut HTTP.
- Temps de réponse en millisecondes.
- Version du modèle.
- Données d'entrée.
- Informations relatives aux erreurs.

### Dashboard Streamlit

Le tableau de bord centralise :

- Nombre total de requêtes.
- Latence moyenne et médiane.
- Latence au 95e percentile (p95).
- Taux d'erreur HTTP.
- Distribution des statuts HTTP.
- Évolution des temps de réponse.
- Historique des logs.
- Résultats des benchmarks ONNX.
- Disponibilité du rapport de data drift.

### Alertes opérationnelles

- Taux d'erreur supérieur à 5 %.
- Latence moyenne supérieure à 2 000 ms.

### Optimisation du modèle

Comparaison des performances entre scikit-learn et ONNX Runtime afin de réduire les temps d'inférence et d'améliorer la réactivité du service.

## Structure du projet

```text
mlops-deployment-project/
├── .github/
│   └── workflows/
├── scripts/
├── src/
│   └── app/
│       ├── models/
│       ├── prod_data/
│       ├── dashboard.py
│       ├── db.py
│       ├── main.py
│       ├── ml_model.py
│       ├── models.py
│       ├── monitoring_db.py
│       ├── schemas.py
│       └── storage.py
├── tests/
├── .dockerignore
├── .gitignore
├── Dockerfile
├── app.py
├── requirements.txt
├── README_api.md
└── README.md
```

## Technologies utilisées

| Domaine | Technologies |
|---|---|
| Langage | Python |
| Machine Learning | Random Forest, scikit-learn |
| Optimisation | ONNX Runtime |
| API REST | FastAPI, Uvicorn |
| Validation | Pydantic |
| Base de données | SQLite, SQLAlchemy |
| Visualisation | Streamlit, Pandas |
| Logging | Loguru |
| Conteneurisation | Docker |
| CI/CD | GitHub Actions |
| Tests | Pytest |

## Installation

### Cloner le dépôt

```bash
git clone https://github.com/userANNA123/mlops-deployment-project.git
cd mlops-deployment-project
```

### Créer un environnement virtuel

```bash
python -m venv .venv
```

Windows :

```bash
.venv\Scripts\activate
```

Linux / macOS :

```bash
source .venv/bin/activate
```

### Installer les dépendances

```bash
pip install -r requirements.txt
```

## Lancer l'API

```bash
uvicorn src.app.main:app --reload
```

Documentation Swagger :

http://127.0.0.1:8000/docs

## Endpoints API

| Méthode | Endpoint | Description |
|---|---|---|
| GET | /health | Vérification de la disponibilité |
| POST | /predict | Prédiction du churn |

Exemple de réponse :

```json
{
  "prediction": 1
}
```

## Lancer le dashboard

```bash
streamlit run src/app/dashboard.py
```

Interface accessible sur :

http://localhost:8501

## Stockage et traçabilité

Les données d'entrée et les prédictions sont enregistrées via SQLAlchemy.

En cas d'indisponibilité de la base de données, un mécanisme de stockage de secours au format CSV est prévu.

Les logs opérationnels sont enregistrés dans une base SQLite dédiée au monitoring.

## Data Drift

Le projet intègre le suivi d'un rapport HTML de data drift.

Le dashboard vérifie la disponibilité du rapport afin de faciliter le suivi de l'évolution des données après le déploiement.

## Tests automatisés

```bash
python -m pytest -v
```

## Docker

```bash
docker build -t mlops-monitoring .
```

## CI/CD

Le projet intègre des workflows GitHub Actions pour l'automatisation des étapes de validation et de déploiement.

La configuration Docker est également adaptée à Hugging Face Spaces.

## Compétences mobilisées

- Machine Learning Engineering
- MLOps
- Model Serving
- API Development
- Performance Optimization
- Model Monitoring
- Data Drift Monitoring
- Data Visualization
- Automated Testing
- CI/CD
- Docker

## Perspectives d'amélioration

- Fiabiliser l'association des prédictions aux identifiants des requêtes.
- Automatiser le calcul des benchmarks.
- Automatiser la génération des rapports de data drift.
- Ajouter des alertes externes.
- Renforcer la protection des données enregistrées dans les logs.
- Mettre en place une stratégie de réentraînement du modèle.

## Auteure

**Anna Harba**

Projet réalisé dans le cadre de la formation Data Scientist — OpenClassrooms.

[GitHub](https://github.com/userANNA123)
