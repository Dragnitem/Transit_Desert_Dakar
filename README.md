# Analyse Spatiale des Déserts de Transport dans la Région de Dakar

Ce projet propose une adaptation méthodologique du concept de **"Transit Desert"** (développé par Jiao et Dillivan) appliquée à la région de Dakar, Sénégal. Il permet d'évaluer l'adéquation spatiale entre l'offre de transport collectif (TER, BRT, Bus) et la demande potentielle des populations captives en utilisant le *GIS Programming*.

## 🚀 Fonctionnalités
- **Calcul de l'Indice d'Offre (Z-Supply)** : Basé sur la densité des arrêts, la longueur des lignes et la diversité modale.
- **Calcul de l'Indice de Demande (Z-Demand)** : Basé sur la population dépendante (caractéristiques socio-démographiques issues du RGPH-5 de l'ANSD).
- **Calcul du Transit Gap** : Soustraction de la demande à l'offre pour identifier spatialement les "déserts de transport".
- **Cartographie automatisée** : Génération de cartes par département à l'aide de bibliothèques Python open source (GeoPandas, Matplotlib).

## 📂 Structure du dépôt
- `notebooks/` : Contient le notebook Jupyter d'analyse spatiale (`GIS_Programming_Analyse_offre_demande.ipynb`).
- `data/` : Regroupe les données démographiques de l'ANSD, les limites administratives, et les couches géographiques des réseaux (CETUD/OSM/SETER).
- `docs/` : Contient l'article scientifique final détaillant la méthodologie et les cartes haute définition.
- `requirements.txt` : Liste des bibliothèques nécessaires à l'exécution du code.

## ⚙️ Prérequis et Installation

Ce projet utilise des bibliothèques Python spécifiques pour l'analyse spatiale. **Si ces bibliothèques ne sont pas installées, le code ne fonctionnera pas.**

Installez toutes les bibliothèques requises en exécutant cette commande dans votre terminal :
pip install -r requirements.txt