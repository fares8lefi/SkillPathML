# SkillPath ML - AI Serving API

Cette structure Flask est optimisée pour servir des modèles d'intelligence artificielle.

## Structure du Projet

- `app/`: Contient le code de l'application Flask.
  - `api/`: Routes de l'API (Blueprints).
  - `services/`: Logique métier et gestion des modèles AI.
  - `models/`: Définitions des structures de données (si nécessaire).
- `models_storage/`: Dossier destiné à stocker les fichiers de modèles (.pkl, .h5, .pt, etc.).
- `run.py`: Point d'entrée de l'application.
- `requirements.txt`: Dépendances Python.
- `.env`: Variables d'environnement.

## Installation

1. Créer un environnement virtuel :
   ```bash
   python -m venv venv
   source venv/bin/activate  # Sur Linux/Mac
   .\venv\Scripts\activate   # Sur Windows
   ```

2. Installer les dépendances :
   ```bash
   pip install -r requirements.txt
   ```

3. Lancer l'application :
   ```bash
   python run.py
   ```

## Endpoints

- `GET /`: Vérification de l'état du serveur.
- `GET /api/health`: État de santé détaillé et statut du modèle.
- `POST /api/predict`: Envoyer des données JSON pour obtenir une prédiction.

## Configuration

Modifiez le fichier `.env` pour changer le port ou le chemin vers les modèles.
