# RÉGRESSION LINÉAIRE - Prédiction de SiteEnergyUseWN(kBtu)
RÉGRESSION LINÉAIRE - Prédiction de SiteEnergyUseWN(kBtu)
Features numériques: ['PropertyGFATotal', 'NumberofFloors', 'GFAPerFloor', 'NumberOfUses']
Categorical_features: ['PrimaryPropertyType', 'ConstructionPeriod', 'Neighborhood']

Nombre de lignes après suppression des NaN: 1314

Shape de X: (1314, 7)
Shape de y: (1314,)
SÉPARATION TRAIN/TEST
Taille du jeu d'entraînement: 1051 lignes
Taille du jeu de test: 263 lignes
MÉTRIQUES DE PERFORMANCE

📊 JEU D'ENTRAÎNEMENT:
  R² Score:  0.6221
  MAPE:      0.85 %
  MAE:       1,474,976.85 kBtu
  RMSE:      2,136,656.98 kBtu

📊 JEU DE TEST:
  R² Score:  0.5616
  MAPE:      0.97 %
  MAE:       1,463,324.82 kBtu
  RMSE:      1,911,380.28 kBtu

Features numériques: ['PropertyGFATotal', 'GFAPerFloor']
Categorical_features: ['ConstructionPeriod', 'PrimaryPropertyType', 'Neighborhood']

Nombre de lignes après suppression des NaN: 1315

Shape de X: (1315, 5)
Shape de y: (1315,)
SÉPARATION TRAIN/TEST
Taille du jeu d'entraînement: 1052 lignes
Taille du jeu de test: 263 lignes
MÉTRIQUES DE PERFORMANCE

📊 JEU D'ENTRAÎNEMENT:
  R² Score:  0.6039
  MAPE:      0.91 %
  MAE:       2,101,971.12 kBtu
  RMSE:      3,582,746.29 kBtu

📊 JEU DE TEST:
  R² Score:  0.4232
  MAPE:      1.10 %
  MAE:       3,032,520.63 kBtu
  RMSE:      5,840,447.80 kBtu

# Regline + 3 features = 
📊 JEU D'ENTRAÎNEMENT:
  R² Score:  0.3857
  MAE:       2,610,857.15 kBtu
  RMSE:      4,538,429.70 kBtu

📊 JEU DE TEST:
  R² Score:  0.3707
  MAE:       2,846,927.57 kBtu
  RMSE:      5,043,196.95 kBtu

# Regline + 5 features = 

  📊 JEU D'ENTRAÎNEMENT:
  R² Score:  0.3928
  MAE:       2,644,878.84 kBtu
  RMSE:      4,664,910.51 kBtu

📊 JEU DE TEST:
  R² Score:  0.3119
  MAE:       2,715,635.88 kBtu
  RMSE:      4,466,987.48 kBtu

# Regline + 3 features = 'PropertyGFATotal','YearBuilt','GFAPerFloor'

📊 JEU D'ENTRAÎNEMENT:
  R² Score:  0.4227
  MAE:       2,627,366.39 kBtu
  RMSE:      4,566,090.49 kBtu

📊 JEU DE TEST:
  R² Score:  0.4188
  MAE:       2,948,060.43 kBtu
  RMSE:      5,152,523.52 kBtu

# numerical_features = ['PropertyGFATotal' ,'GFAPerFloor']
# categorical_features = ['PrimaryPropertyType', 'Neighborhood', 'MultiUsage']

📊 JEU D'ENTRAÎNEMENT:
  R² Score:  0.5637
  MAE:       2,218,553.60 kBtu
  RMSE:      3,969,636.29 kBtu

📊 JEU DE TEST:
  R² Score:  0.5118
  MAE:       2,667,244.63 kBtu
  RMSE:      4,722,318.05 kBtu

# PropertyGFATotal, GFAPerFloor, PrimaryPropertyType

📊 JEU D'ENTRAÎNEMENT:
  R² Score:  0.5573
  MAE:       2,199,061.68 kBtu
  RMSE:      3,998,299.61 kBtu

📊 JEU DE TEST:
  R² Score:  0.5180
  MAE:       2,629,286.35 kBtu
  RMSE:      4,692,258.00 kBtu







  📊 JEU D'ENTRAÎNEMENT:
  R² Score:  0.5563
  MAPE:      0.88 %
  MAE:       1,471,178.94 kBtu
  RMSE:      2,098,758.81 kBtu

📊 JEU DE TEST:
  R² Score:  0.5086
  MAPE:      0.87 %
  MAE:       1,311,132.27 kBtu
  RMSE:      1,912,347.99 kBtu



  📊 JEU D'ENTRAÎNEMENT:
  R² Score:  0.5799
  MAPE:      0.86 %
  MAE:       1,429,862.19 kBtu
  RMSE:      2,042,056.44 kBtu

📊 JEU DE TEST:
  R² Score:  0.5130
  MAPE:      0.84 %
  MAE:       1,285,410.68 kBtu
  RMSE:      1,903,782.84 kBtu