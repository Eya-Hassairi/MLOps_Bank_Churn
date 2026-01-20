# MLOps Bank Churn - Documentation Complète

## 📋 Table des Matières

1. [Vue d'ensemble du Projet](#vue-densemble-du-projet)
2. [Architecture du Système](#architecture-du-système)
3. [Pipeline CI/CD Jenkins](#pipeline-cicd-jenkins)
4. [Monitoring et Détection de Drift](#monitoring-et-détection-de-drift)
5. [Entraînement et Évaluation des Modèles](#entraînement-et-évaluation-des-modèles)
6. [Déploiement](#déploiement)
7. [Versioning avec DVC](#versioning-avec-dvc)
8. [Interfaces Utilisateur](#interfaces-utilisateur)
9. [Tests Automatisés](#tests-automatisés)

---

## 🎯 Vue d'ensemble du Projet

### Objectif

Le projet **MLOps Bank Churn** est une solution complète de prédiction du churn bancaire (départ des clients) utilisant les meilleures pratiques MLOps. Le système permet de:

- 🔮 **Prédire** le risque de départ d'un client bancaire
- 📊 **Monitorer** la qualité des données et détecter le drift
- 🔄 **Réentraîner** automatiquement les modèles en cas de drift
- 🚀 **Déployer** les meilleurs modèles en production
- 📦 **Versionner** les données et modèles avec DVC

### Technologies Utilisées

| Composant | Technologie | Rôle |
|-----------|-------------|------|
| **Backend API** | FastAPI | API REST pour les prédictions |
| **Frontend** | Streamlit | Interface utilisateur interactive |
| **ML Tracking** | MLflow | Suivi des expériences et registry de modèles |
| **CI/CD** | Jenkins | Pipeline d'intégration et déploiement continu |
| **Monitoring** | Tests Statistiques (Kolmogorov-Smirnov) | Détection de drift et monitoring de qualité |
| **Versioning** | DVC (Data Version Control) | Versioning des données et modèles |
| **Testing** | Pytest | Tests automatisés |
| **ML Models** | XGBoost, LightGBM, CatBoost, RandomForest, Stacking | Modèles de prédiction |

---

## 🏗️ Architecture du Système

```mermaid
graph TB
    subgraph "Data Layer"
        A[Raw Data] --> B[DVC Storage]
        B --> C[Preprocessed Data]
    end
    
    subgraph "ML Pipeline"
        C --> D[Feature Engineering]
        D --> E[Model Training]
        E --> F[MLflow Tracking]
        F --> G[Model Registry]
    end
    
    subgraph "Monitoring"
        C --> H[Statistical Tests]
        H --> I{Drift Detected?}
        I -->|Yes| E
        I -->|No| J[Continue Monitoring]
    end
    
    subgraph "Deployment"
        G --> K[Best Model Selection]
        K --> L[Local Deployment]
        L --> M[FastAPI Backend]
    end
    
    subgraph "User Interface"
        M --> N[Streamlit Frontend]
        N --> O[End User]
    end
    
    subgraph "CI/CD"
        P[Jenkins Pipeline] --> C
        P --> E
        P --> H
        P --> L
    end
```

### Composants Principaux

#### 1. **Backend (FastAPI)**
- **Fichier**: [`backend/api.py`](file:///c:/Users/Tech%20House/Desktop/3eme/mlops/mlops/MLOps_Bank_Churn/backend/api.py)
- **Port**: 8000
- **Fonctionnalités**:
  - Chargement automatique du meilleur modèle
  - Endpoint `/predict` pour les prédictions
  - Endpoint `/health` pour vérification de santé
  - Endpoint `/model-info` pour informations sur le modèle
  - Preprocessing automatique des données d'entrée
  - Feature engineering complet

#### 2. **Frontend (Streamlit)**
- **Fichier**: [`frontend/app.py`](file:///c:/Users/Tech%20House/Desktop/3eme/mlops/mlops/MLOps_Bank_Churn/frontend/app.py)
- **Port**: 8501
- **Fonctionnalités**:
  - Interface utilisateur moderne et intuitive
  - Formulaire de saisie des données client
  - Affichage des prédictions avec probabilités
  - Recommandations personnalisées
  - Visualisation des résultats

#### 3. **MLflow**
- **Port**: 5000
- **Fonctionnalités**:
  - Tracking des expériences d'entraînement
  - Comparaison des modèles
  - Registry de modèles avec versioning
  - Métriques et paramètres
  - Artifacts (modèles, graphiques, etc.)

---

## 🔄 Pipeline CI/CD Jenkins

Le pipeline Jenkins automatise l'ensemble du processus MLOps, de la préparation des données au déploiement.

### Structure du Pipeline

```mermaid
graph LR
    A[Preparation] --> B[Simulate New Data]
    B --> C[Test: Data Integrity]
    C --> D[Preprocessing]
    D --> E[Test: Preprocessing]
    E --> F[Monitoring & Drift Detection]
    F --> G[Test: Data Distribution]
    G --> H[Training]
    H --> I[Evaluation]
    I --> J[Deployment]
    J --> K[DVC Versioning]
```

### Détail des Stages

#### 1️⃣ **Preparation**
**Objectif**: Installation des dépendances et configuration initiale

**Actions**:
- Création des dossiers nécessaires (`data/`, `reports/`, `notebooks/processors/`)
- Copie du dataset source
- Copie des preprocessors (label encoders, scaler, feature names)
- Génération des batches de données
- Installation des packages Python:
  - `numpy`, `pandas`, `scipy`, `scikit-learn`
  - `pytest`, `pytest-html`, `deepchecks`
  - `xgboost`, `lightgbm`, `catboost`
  - `dvc`

**Fichiers impliqués**:
- [`scripts/split_dataset.py`](file:///c:/Users/Tech%20House/Desktop/3eme/mlops/mlops/MLOps_Bank_Churn/scripts/split_dataset.py)
- [`scripts/create_preprocessor.py`](file:///c:/Users/Tech%20House/Desktop/3eme/mlops/mlops/MLOps_Bank_Churn/scripts/create_preprocessor.py)

---

#### 2️⃣ **Simulate New Data**
**Objectif**: Génération de données de production simulées avec drift

**Actions**:
- Génération de nouvelles données clients
- Simulation de drift (changements de distribution)
- Sauvegarde dans `data/production/bank_churn_prod.csv`

**Script**: [`scripts/generate_prod_data.py`](file:///c:/Users/Tech%20House/Desktop/3eme/mlops/mlops/MLOps_Bank_Churn/scripts/generate_prod_data.py)

**Paramètres de drift simulés**:
- Changement de distribution d'âge
- Variation des scores de crédit
- Modification des comportements clients

---

#### 3️⃣ **Test: Data Integrity**
**Objectif**: Validation de l'intégrité des données

**Tests effectués**:
- ✅ Vérification des valeurs manquantes
- ✅ Validation des types de données
- ✅ Vérification des plages de valeurs
- ✅ Détection des outliers
- ✅ Validation du schéma de données

**Script**: [`testing/test_data_integrity.py`](file:///c:/Users/Tech%20House/Desktop/3eme/mlops/mlops/MLOps_Bank_Churn/testing/test_data_integrity.py)

**Rapport**: `reports/data_integrity_report.html`

---

#### 4️⃣ **Preprocessing**
**Objectif**: Prétraitement des données de production

**Actions**:
- Chargement des preprocessors entraînés
- Application du feature engineering
- Encodage des variables catégorielles
- Scaling des features numériques
- Sauvegarde des données preprocessées

**Script**: [`scripts/preprocess_production.py`](file:///c:/Users/Tech%20House/Desktop/3eme/mlops/mlops/MLOps_Bank_Churn/scripts/preprocess_production.py)

**Features créées**:
- `Income_Per_Dependent`: Revenu par personne à charge
- `Balance_Per_Product`: Solde par produit
- `Credit_Utilization`: Taux d'utilisation du crédit
- `Loan_To_Balance_Ratio`: Ratio prêt/solde
- `Tenure_Group`: Groupes d'ancienneté
- `Credit_Category`: Catégories de score de crédit
- `Products_Per_Year`: Produits par an
- `Complaints_Per_Year`: Plaintes par an
- `Age_Group`: Groupes d'âge
- `High_Value_Customer`: Flag client haute valeur
- `At_Risk`: Flag client à risque

---

#### 5️⃣ **Test: Preprocessing**
**Objectif**: Validation du preprocessing

**Tests effectués**:
- ✅ Vérification de l'existence du preprocessor
- ✅ Validation des transformations
- ✅ Vérification des features créées
- ✅ Test de cohérence des encodages

**Script**: [`testing/test_preprocessing.py`](file:///c:/Users/Tech%20House/Desktop/3eme/mlops/mlops/MLOps_Bank_Churn/testing/test_preprocessing.py)

**Rapport**: `reports/preprocessing_report.html`

---

#### 6️⃣ **Monitoring & Drift Detection**
**Objectif**: Détection de drift et monitoring de qualité avec tests statistiques

**Analyses effectuées**:
- 📊 **Test de Kolmogorov-Smirnov**: Comparaison des distributions de features entre données de référence et production
- 📈 **Effect Size**: Calcul de la taille de l'effet (différence relative des moyennes)
- 🎯 **Drift Detection**: Drift détecté si p-value < 0.05 ET effet > 5%
- 📉 **Drift Score**: Score global basé sur la moyenne des effect sizes

**Script**: [`monitoring/run_monitoring.py`](file:///c:/Users/Tech%20House/Desktop/3eme/mlops/mlops/MLOps_Bank_Churn/monitoring/run_monitoring.py)

**Rapports générés**:
- `monitoring/monitoring_report.html`: Rapport HTML avec tableau détaillé des résultats
- `monitoring/monitoring_metrics.json`: Métriques JSON pour automatisation

**Seuils de détection**:
- Drift détecté si > 30% des features ont changé significativement
- Déclenchement automatique du réentraînement

---

#### 7️⃣ **Test: Data Distribution**
**Objectif**: Validation des distributions de données

**Tests effectués**:
- ✅ Vérification des distributions statistiques
- ✅ Comparaison avec les données de référence
- ✅ Détection d'anomalies de distribution

**Script**: [`testing/test_data_distribution.py`](file:///c:/Users/Tech%20House/Desktop/3eme/mlops/mlops/MLOps_Bank_Churn/testing/test_data_distribution.py)

**Rapport**: `reports/distribution_report.html`

---

#### 8️⃣ **Training**
**Objectif**: Entraînement de multiples modèles de machine learning

**Modèles entraînés**:

1. **Baseline Models**:
   - RandomForest
   - XGBoost
   - LightGBM
   - CatBoost
   - Logistic Regression

2. **Finetuned Models** (avec RandomizedSearchCV):
   - RandomForest Tuned
   - XGBoost Tuned
   - LightGBM Tuned
   - CatBoost Tuned
   - Logistic Regression Tuned

3. **Ensemble Model**:
   - Stacking Classifier (méta-learner: Logistic Regression)

**Script**: [`scripts/retrain_model.py`](file:///c:/Users/Tech%20House/Desktop/3eme/mlops/mlops/MLOps_Bank_Churn/scripts/retrain_model.py)

**Métriques trackées**:
- ROC-AUC Score
- F1-Score
- Precision
- Recall
- Accuracy
- Temps d'entraînement

**MLflow Tracking**:
- Tous les runs sont enregistrés dans l'expérience `Bank_Churn_Retraining`
- Paramètres et métriques sauvegardés
- Modèles artifacts enregistrés

---

#### 9️⃣ **Evaluation**
**Objectif**: Comparaison des modèles et sélection du meilleur

**Processus**:
1. Comparaison des ROC-AUC de tous les modèles
2. Sélection du modèle avec le meilleur ROC-AUC
3. Comparaison avec le modèle de production actuel
4. Promotion si amélioration > 2% (seuil configurable)

**Tests effectués**:
- ✅ Tests de performance des modèles
- ✅ Validation croisée
- ✅ Tests de régression

**Script de tests**: [`testing/`](file:///c:/Users/Tech%20House/Desktop/3eme/mlops/mlops/MLOps_Bank_Churn/testing/)

**Rapport**: `reports/full_test_report.html`

---

#### 🔟 **Deployment**
**Objectif**: Déploiement du meilleur modèle en production

**Actions**:
1. Récupération du modèle en "Production" depuis MLflow
2. Copie du modèle vers le backend
3. Mise à jour des métadonnées de déploiement

**Script**: [`scripts/deploy_local.py`](file:///c:/Users/Tech%20House/Desktop/3eme/mlops/mlops/MLOps_Bank_Churn/scripts/deploy_local.py)

**Destination**: Le modèle est copié dans `backend/models/` pour être utilisé par l'API

> [!NOTE]
> Le backend charge automatiquement le meilleur modèle disponible au démarrage. Le script `deploy_local.py` copie le modèle depuis MLflow vers le dossier local du backend.

---

#### 1️⃣1️⃣ **DVC Versioning**
**Objectif**: Versioning des données et modèles

**Actions**:
- Ajout des données au tracking DVC
- Ajout des modèles au tracking DVC
- Push vers le remote storage
- Commit Git avec les fichiers `.dvc`

**Script**: [`dvc_setup.bat`](file:///c:/Users/Tech%20House/Desktop/3eme/mlops/mlops/MLOps_Bank_Churn/dvc_setup.bat)

**Fichiers versionnés**:
- `data/` (datasets)
- `notebooks/` (modèles et preprocessors)

---

## 📊 Monitoring et Détection de Drift

### Détection de Drift par Tests Statistiques

Le système utilise des **tests statistiques personnalisés** pour détecter automatiquement les changements dans les données (drift).

#### Méthode de Détection

1. **Test de Kolmogorov-Smirnov (KS)**: Test non-paramétrique comparant les distributions
   - Hypothèse nulle: Les deux distributions sont identiques
   - Statistique KS: Distance maximale entre les fonctions de répartition cumulatives

2. **Effect Size**: Mesure de la taille de l'effet
   - Calculé comme: `|prod_mean - ref_mean| / ref_mean`
   - Indique l'ampleur du changement

3. **Critères de Drift**:
   - **p-value < 0.05**: Différence statistiquement significative
   - **Effect size > 5%**: Changement pratiquement significatif
   - Les deux conditions doivent être remplies

#### Rapports Générés

- **Rapport HTML**: Tableau détaillé avec statistiques KS, p-values, effect sizes, et changements en pourcentage
- **Métriques JSON**: Résultats complets pour automatisation et traçabilité
- **Fichier Trigger**: Créé automatiquement si drift détecté pour déclencher le réentraînement

#### Déclenchement du Réentraînement

Le pipeline détecte automatiquement le drift et déclenche le réentraînement si:
- Au moins une feature présente un drift significatif (p-value < 0.05 ET effect > 5%)
- Un fichier `trigger.txt` est créé avec les détails du drift
- Le pipeline Jenkins peut lire ce fichier pour décider du réentraînement

---

## 🤖 Entraînement et Évaluation des Modèles

### Modèles Utilisés

#### 1. **RandomForest**
- **Type**: Ensemble de decision trees
- **Avantages**: Robuste, peu de tuning nécessaire
- **Hyperparamètres**: n_estimators, max_depth, min_samples_split

#### 2. **XGBoost**
- **Type**: Gradient Boosting optimisé
- **Avantages**: Haute performance, gestion des valeurs manquantes
- **Hyperparamètres**: n_estimators, max_depth, learning_rate

#### 3. **LightGBM**
- **Type**: Gradient Boosting rapide
- **Avantages**: Très rapide, efficace en mémoire
- **Hyperparamètres**: n_estimators, max_depth, learning_rate

#### 4. **CatBoost**
- **Type**: Gradient Boosting pour données catégorielles
- **Avantages**: Gestion native des catégories, peu d'overfitting
- **Hyperparamètres**: iterations, depth, learning_rate

#### 5. **Logistic Regression**
- **Type**: Modèle linéaire
- **Avantages**: Interprétable, rapide
- **Hyperparamètres**: C, l1_ratio (ElasticNet)

#### 6. **Stacking Ensemble**
- **Type**: Méta-modèle combinant plusieurs modèles
- **Base learners**: LightGBM, RandomForest, CatBoost, Logistic Regression
- **Meta-learner**: Logistic Regression
- **Avantages**: Combine les forces de plusieurs modèles

### Processus d'Entraînement

```mermaid
graph TD
    A[Données Combinées] --> B[Split Train/Test 80/20]
    B --> C[Entraînement Baseline Models]
    C --> D[Entraînement Finetuned Models]
    D --> E[Création Stacking Ensemble]
    E --> F[Évaluation sur Test Set]
    F --> G{ROC-AUC > Production + 2%?}
    G -->|Oui| H[Promotion vers Production]
    G -->|Non| I[Conservation Modèle Actuel]
    H --> J[Enregistrement MLflow]
    H --> K[Enregistrement Local]
```

### Métriques d'Évaluation

| Métrique | Description | Seuil |
|----------|-------------|-------|
| **ROC-AUC** | Aire sous la courbe ROC | > 0.85 |
| **F1-Score** | Moyenne harmonique Precision/Recall | > 0.70 |
| **Precision** | Taux de vrais positifs | > 0.75 |
| **Recall** | Taux de détection | > 0.70 |
| **Accuracy** | Taux de prédictions correctes | > 0.80 |

### MLflow Model Registry

Les modèles sont enregistrés dans MLflow avec:
- **Nom**: `churn_prediction_Stacking_LR`
- **Stage**: Production / Staging / Archived
- **Version**: Incrémentée automatiquement
- **Metadata**: Métriques, paramètres, description
- **Tags**: Type de modèle, ROC-AUC, date

---

## 🚀 Déploiement

### Architecture de Déploiement

```mermaid
graph LR
    A[MLflow Registry] --> B[deploy_local.py]
    B --> C[Backend Models Folder]
    C --> D[FastAPI Backend]
    D --> E[Streamlit Frontend]
    E --> F[End User]
```

### Processus de Déploiement

1. **Sélection du Modèle**:
   - Récupération du modèle en stage "Production" depuis MLflow
   - Vérification de la version

2. **Copie Locale**:
   - Copie du modèle vers `backend/models/`
   - Sauvegarde des métadonnées

3. **Chargement par l'API**:
   - Au démarrage, l'API charge automatiquement le meilleur modèle
   - Ordre de priorité: Stacking > Voting > XGBoost > CatBoost > LightGBM > RandomForest

### Backend API

#### Endpoints Disponibles

**GET /**
- Description: Informations sur l'API
- Réponse: Version, status, endpoints disponibles

**GET /health**
- Description: Vérification de santé
- Réponse: Status, modèle chargé, MLflow URI

**GET /model-info**
- Description: Informations sur le modèle actuel
- Réponse: Nom, fichier, priorité, preprocessors chargés

**POST /predict**
- Description: Prédiction de churn
- Input: Données client (JSON)
- Output: Prédiction (0/1), probabilité, version du modèle

#### Exemple de Requête

```json
{
  "CreditScore": 650,
  "Geography": "France",
  "Gender": "Female",
  "Age": 42,
  "Balance": 125000.0,
  "NumOfProducts": 2,
  "HasCrCard": 1,
  "IsActiveMember": 1,
  "CustomerTenure": 24,
  "Income": 85000.0,
  "OutstandingLoans": 15000.0,
  "EstimatedSalary": 85000.0,
  "NumberOfDependents": 2,
  "Occupation": "Engineer",
  "MaritalStatus": "Married",
  "EducationLevel": "Bachelor",
  "CustomerSegment": "Premium",
  "PreferredCommunicationChannel": "Email",
  "NumComplaints": 0
}
```

#### Exemple de Réponse

```json
{
  "prediction": 1,
  "probability": 0.7234,
  "model_version": "Stacking_LR_ensemble.pkl"
}
```

---

## 📦 Versioning avec DVC

### Configuration DVC

**Remote Storage**: Local (`C:\Users\Tech House\Desktop\3eme\mlops\dvc-storage`)

### Fichiers Trackés

- `data/bank_customer_churn.csv`
- `data/production/`
- `notebooks/*.pkl` (modèles)
- `notebooks/processors/` (preprocessors)

### Workflow DVC

```bash
# Ajouter des fichiers au tracking
dvc add data/bank_customer_churn.csv

# Pousser vers le remote
dvc push

# Récupérer depuis le remote
dvc pull

# Vérifier le status
dvc status
```

### Intégration Git

Les fichiers `.dvc` sont versionnés dans Git, permettant de:
- Tracker les changements de données sans stocker les données dans Git
- Revenir à des versions antérieures
- Collaborer efficacement

---

## 🖥️ Interfaces Utilisateur

### 1. Frontend Streamlit

**URL**: http://localhost:8501

**Fonctionnalités**:
- ✅ Formulaire de saisie intuitif
- ✅ Validation des données en temps réel
- ✅ Prédictions instantanées
- ✅ Affichage de la probabilité de churn
- ✅ Recommandations personnalisées
- ✅ Design moderne et responsive

**Sections**:
1. **Informations Personnelles**: Genre, âge, statut marital, éducation, profession
2. **Informations Financières**: Score de crédit, revenus, solde, prêts
3. **Informations Bancaires**: Pays, ancienneté, produits, carte de crédit, segment

**Résultats**:
- 🟢 **Client Fidèle**: Probabilité faible, recommandations de fidélisation
- 🔴 **Risque de Churn**: Probabilité élevée, actions immédiates recommandées

### 2. MLflow UI

**URL**: http://localhost:5000

**Fonctionnalités**:
- 📊 Visualisation des expériences
- 📈 Comparaison des modèles
- 🏷️ Model Registry
- 📁 Artifacts (modèles, graphiques)
- 🔍 Recherche et filtrage

**Vues principales**:
1. **Experiments**: Liste des runs d'entraînement
2. **Models**: Registry des modèles avec versions
3. **Runs**: Détails de chaque run (métriques, paramètres, artifacts)

---

## ✅ Tests Automatisés

### Suite de Tests

#### 1. **test_data_integrity.py**
- Validation des données brutes
- Vérification des types et valeurs
- Détection d'anomalies

#### 2. **test_preprocessing.py**
- Validation du preprocessing
- Vérification des transformations
- Test des encodages

#### 3. **test_data_distribution.py**
- Validation des distributions
- Comparaison avec référence
- Détection d'anomalies statistiques

#### 4. **test_model_evaluation.py**
- Tests de performance des modèles
- Validation des métriques
- Tests de régression

### Exécution des Tests

```bash
# Tous les tests
pytest testing/ -v

# Tests spécifiques
pytest testing/test_data_integrity.py -v

# Avec rapport HTML
pytest testing/ -v --html=reports/test_report.html --self-contained-html
```

### Rapports de Tests

Les rapports HTML sont générés dans `reports/` et archivés par Jenkins:
- `data_integrity_report.html`
- `preprocessing_report.html`
- `distribution_report.html`
- `full_test_report.html`

---

## 🎯 Fonctionnalités Principales

### 1. **Prédiction de Churn en Temps Réel**
- Interface Streamlit pour saisie des données
- API FastAPI pour prédictions rapides
- Preprocessing automatique
- Résultats instantanés avec probabilités

### 2. **Pipeline CI/CD Automatisé**
- Déclenchement automatique via Jenkins
- Tests à chaque étape
- Déploiement automatique si amélioration
- Rapports générés automatiquement

### 3. **Monitoring Continu**
- Détection automatique de drift
- Rapports HTML de monitoring
- Alertes en cas de dégradation
- Réentraînement déclenché automatiquement

### 4. **Versioning Complet**
- Données versionnées avec DVC
- Modèles versionnés avec MLflow
- Code versionné avec Git
- Traçabilité complète

### 5. **Comparaison de Modèles**
- Entraînement de multiples algorithmes
- Comparaison automatique des performances
- Sélection du meilleur modèle
- Promotion automatique si amélioration

### 6. **Tests Automatisés**
- Tests de données
- Tests de preprocessing
- Tests de modèles
- Rapports HTML détaillés

---

## 📝 Résumé des Fichiers Principaux

| Fichier | Description |
|---------|-------------|
| [`jenkins/Jenkinsfile`](file:///c:/Users/Tech%20House/Desktop/3eme/mlops/mlops/MLOps_Bank_Churn/jenkins/Jenkinsfile) | Pipeline CI/CD complet |
| [`backend/api.py`](file:///c:/Users/Tech%20House/Desktop/3eme/mlops/mlops/MLOps_Bank_Churn/backend/api.py) | API FastAPI pour prédictions |
| [`frontend/app.py`](file:///c:/Users/Tech%20House/Desktop/3eme/mlops/mlops/MLOps_Bank_Churn/frontend/app.py) | Interface Streamlit |
| [`scripts/retrain_model.py`](file:///c:/Users/Tech%20House/Desktop/3eme/mlops/mlops/MLOps_Bank_Churn/scripts/retrain_model.py) | Entraînement des modèles |
| [`scripts/deploy_local.py`](file:///c:/Users/Tech%20House/Desktop/3eme/mlops/mlops/MLOps_Bank_Churn/scripts/deploy_local.py) | Déploiement local |
| [`scripts/generate_prod_data.py`](file:///c:/Users/Tech%20House/Desktop/3eme/mlops/mlops/MLOps_Bank_Churn/scripts/generate_prod_data.py) | Génération de données avec drift |
| [`scripts/preprocess_production.py`](file:///c:/Users/Tech%20House/Desktop/3eme/mlops/mlops/MLOps_Bank_Churn/scripts/preprocess_production.py) | Preprocessing des données |
| [`monitoring/run_monitoring.py`](file:///c:/Users/Tech%20House/Desktop/3eme/mlops/mlops/MLOps_Bank_Churn/monitoring/run_monitoring.py) | Détection de drift |
| [`dvc_setup.bat`](file:///c:/Users/Tech%20House/Desktop/3eme/mlops/mlops/MLOps_Bank_Churn/dvc_setup.bat) | Configuration DVC |

---

## 🚀 Démarrage Rapide

### 1. Lancer les Services

```bash
# Backend API
cd backend
python api.py

# Frontend Streamlit
cd frontend
streamlit run app.py

# MLflow UI
mlflow ui
```

### 2. Accéder aux Interfaces

- **Frontend**: http://localhost:8501
- **Backend API**: http://localhost:8000
- **MLflow UI**: http://localhost:5000
- **Jenkins**: http://localhost:8080 (si configuré)

### 3. Exécuter le Pipeline

Via Jenkins ou manuellement:

```bash
# Préparation
python scripts/split_dataset.py

# Génération de données
python scripts/generate_prod_data.py batch1

# Preprocessing
python scripts/preprocess_production.py data/production/bank_churn_prod.csv data/production/bank_churn_prod_processed.csv

# Monitoring
python monitoring/run_monitoring.py

# Entraînement
python scripts/retrain_model.py

# Tests
pytest testing/ -v

# Déploiement
python scripts/deploy_local.py
```

---

## 📊 Métriques de Performance

### Modèles Typiques

| Modèle | ROC-AUC | F1-Score | Temps d'Entraînement |
|--------|---------|----------|---------------------|
| RandomForest | 0.86 | 0.72 | ~30s |
| XGBoost | 0.87 | 0.74 | ~25s |
| LightGBM | 0.88 | 0.75 | ~15s |
| CatBoost | 0.87 | 0.73 | ~40s |
| Stacking | **0.89** | **0.76** | ~90s |

> [!NOTE]
> Les performances peuvent varier selon les données et les hyperparamètres.

---

## 🎓 Conclusion

Ce projet MLOps Bank Churn démontre une implémentation complète des meilleures pratiques MLOps:

✅ **Automatisation**: Pipeline CI/CD complet avec Jenkins  
✅ **Monitoring**: Détection automatique de drift avec tests statistiques (Kolmogorov-Smirnov)  
✅ **Versioning**: Données et modèles versionnés avec DVC et MLflow  
✅ **Testing**: Suite de tests automatisés avec Pytest  
✅ **Déploiement**: Déploiement automatique du meilleur modèle  
✅ **Interfaces**: Frontend moderne et API REST performante  
✅ **Comparaison**: Entraînement et comparaison de multiples modèles  
✅ **Traçabilité**: Tracking complet avec MLflow  

