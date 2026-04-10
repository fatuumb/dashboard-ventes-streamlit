# 📊 Sales Analytics App

Application web interactive pour transformer des données de ventes brutes en dashboard analytique avec insights automatiques.

## 🚀 Fonctionnalités

- **Chargement de données** : CSV, Excel ou saisie manuelle
- **Données de démo** : génération automatique d'un dataset réaliste (avec saisonnalité et anomalies)
- **Nettoyage automatique** : gestion des valeurs manquantes, conversion des types, validation
- **KPIs temps réel** : CA total, unités vendues, panier moyen, top produit, top région
- **Visualisations interactives** :
  - Évolution du CA (jour / semaine / mois / trimestre)
  - Top produits (bar chart horizontal)
  - Répartition par catégorie (donut chart)
  - Analyse par région (double axe : CA + quantités)
  - Heatmap volume des ventes
  - Détection d'anomalies (IQR)
  - Prévision des ventes (régression linéaire)
- **Filtres dynamiques** : période, produit, région, catégorie
- **Insights automatiques** : phrases d'analyse générées à partir des données
- **Export** : CSV et Excel (données + KPIs)

## 🛠️ Stack

- **Python 3.11+**
- **Streamlit** — interface web
- **Pandas** — traitement des données
- **Plotly** — visualisations interactives
- **NumPy** — calculs statistiques
- **openpyxl / xlrd** — lecture/écriture Excel

## ⚙️ Installation

```bash
# 1. Cloner le projet
git clone <repo>
cd sales_analytics

# 2. Créer l'environnement virtuel
python -m venv .venv
source .venv/bin/activate  # Windows : .venv\Scripts\activate

# 3. Installer les dépendances
pip install -r requirements.txt

# 4. Lancer l'application
streamlit run app.py
```

L'application s'ouvre automatiquement sur `http://localhost:8501`.

## 📁 Structure

```
sales_analytics/
├── app.py                    # Application principale Streamlit
├── requirements.txt
├── sales_data_test.csv       # Dataset de test (500 lignes)
├── generate_dataset.py       # Script de génération du CSV de test
└── modules/
    ├── data_generator.py     # Génération de données simulées
    ├── data_processor.py     # Nettoyage, transformation, anomalies
    ├── insights.py           # KPIs, insights textuels, recommandations
    └── charts.py             # Tous les graphiques Plotly
```

## 📋 Format de données attendu

| Colonne    | Type     | Requis | Description              |
|------------|----------|--------|--------------------------|
| date       | date     | ✅     | Format YYYY-MM-DD ou DD/MM/YYYY |
| produit    | texte    | ✅     | Nom du produit           |
| categorie  | texte    | ✅     | Catégorie du produit     |
| prix       | nombre   | ✅     | Prix unitaire (€)        |
| quantite   | entier   | ✅     | Quantité vendue          |
| region     | texte    | ➖     | Région géographique      |

## 🎲 Dataset de test

```bash
python generate_dataset.py
# → sales_data_test.csv (500 lignes, 15 produits, 6 régions, 12 mois)
```
# dashboard-ventes-streamlit
