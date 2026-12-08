# Prédiction de la consommation énergétique des bâtiments de Seattle

Projet de formation OpenClassrooms (parcours IA / Data Science) : prédire la consommation d'énergie des bâtiments **non résidentiels** de Seattle à partir de leurs caractéristiques structurelles, sans relevés de consommation.

## Données
[2016 Building Energy Benchmarking](https://data.seattle.gov/) (Ville de Seattle), dans `Data/`.
Cible : `SiteEnergyUseWN(kBtu)`.

## Démarche
1. **Analyse exploratoire** : filtrage des bâtiments non résidentiels, valeurs manquantes, outliers, données non conformes.
2. **Feature engineering** : surface par étage, nombre d'usages, période de construction, ratio de parking, regroupement des types de bâtiment.
3. **Modélisation** : régression linéaire, Random Forest, Gradient Boosting (pipelines scikit-learn, validation croisée 5-fold).
4. **Optimisation** : recherche d'hyperparamètres avec Optuna, détection de fuite de données.

## Résultats
Meilleur modèle : **Gradient Boosting optimisé**, R² ≈ 0,63 sur le jeu de test (≈ 0,65 en validation croisée).

## Lancer le projet
Python 3.14, dépendances gérées avec [uv](https://docs.astral.sh/uv/) :
```bash
uv sync
uv run jupyter lab
```
Notebook principal : `P3_template_modelistation_supervisee_data_scientist.ipynb` (version HTML disponible pour une lecture sans Jupyter).

## Stack
pandas · scikit-learn · XGBoost · LightGBM · Optuna · matplotlib · seaborn · plotly
