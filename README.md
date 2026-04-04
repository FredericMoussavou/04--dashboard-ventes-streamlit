# Dashboard Ventes Interactif — Streamlit & Plotly

**Application multi-pages de suivi commercial avec filtres dynamiques et export CSV**

---

## Contexte métier

Les équipes commerciales ont besoin de consulter leurs performances en temps réel,
de filtrer par région et par période, et d'exporter les données pour leurs reportings.
Ce dashboard Streamlit multi-pages offre une interface interactive sans nécessiter
de compétences techniques de la part des utilisateurs finaux.

---

## Démonstration

L'application se compose de deux pages :

**Page principale — KPIs Ventes**
- Filtres région et type de canal combinés
- 5 métriques : CA total, CA min, CA max, nombre de ventes, panier moyen
- Graphique bar chart CA par région
- Camembert répartition du CA
- Export CSV depuis la sidebar

**Page Analyses Temporelles**
- Filtres région, année et mois (affichés uniquement si présents dans les données)
- Métrique dynamique : meilleure région sur la période sélectionnée
- Graphique d'évolution du CA par région dans le temps

---

## Technologies

| Bibliothèque | Rôle |
|---|---|
| streamlit | Interface web interactive |
| plotly express | Graphiques interactifs (bar, pie, line) |
| pandas | Chargement consolidé et agrégations |
| pathlib | Découverte dynamique des fichiers sources |

---

## Installation

```bash
git clone https://github.com/FredericMoussavou/04--dashboard-ventes-streamlit.git
cd 04--dashboard-ventes-streamlit
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

---

## Utilisation

Placez vos fichiers Excel de ventes dans le dossier `data/` puis :

```bash
streamlit run app.py
```

L'application s'ouvre automatiquement dans le navigateur.

---

## Structure du projet

```
dashboard-ventes/
├── data/               # Fichiers Excel sources (non versionnés)
├── pages/
│   └── Analyses_Temporelles.py
├── app.py              # Page principale
├── requirements.txt
└── README.md
```

---

## Fonctionnalités techniques

- **st.cache_data** — les fichiers sont chargés une seule fois, l'interface reste fluide
- **DossierVideError** — exception personnalisée avec message d'erreur propre via st.error()
- **Filtres enchaînés** — région, année et mois combinés avec opérateurs booléens pandas
- **Architecture multi-pages** — app.py + dossier pages/ — navigation native Streamlit

![Streamlit](https://img.shields.io/badge/Streamlit-dashboard-red) ([https://monportfolio-adh2demjx7r3ef35a9q5sc.streamlit.app/](https://dashboard-ventes-assuravia.streamlit.app/))
---

## Limites connues

- Les sélecteurs CSS data-testid de Streamlit peuvent changer selon la version
- Le dossier data/ doit contenir au moins un fichier .xlsx au lancement

---

## Compétences démontrées

- Développement d'application web avec Streamlit
- Visualisations interactives avec Plotly Express
- Architecture modulaire multi-pages
- Gestion d'erreurs avec exceptions personnalisées et st.stop()
- Mise en cache des données avec st.cache_data
