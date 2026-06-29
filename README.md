# Projet Intelligence Artificielle : Analyse et Modélisation du Réseau IRVE

## Présentation
Ce dépôt regroupe les travaux d'ingénierie et de Machine Learning réalisés dans le cadre du module "Intelligence Artificielle". Ce module s'inscrit au sein d'un projet académique transverse (Big Data / IA / Web) mené en cycle ingénieur FISE3 à l'ISEN. 

Ce projet a été réalisé en trinôme (Mathis Letellier, Victor Roussel et Joas Erwen Mvouma Ekemi) et a été validé par l'équipe pédagogique avec la note de 14,7/20.

## Objectif du Projet
La finalité de ce composant analytique est d'exploiter la base de données nationale des Infrastructures de Recharge pour Véhicules Électriques (IRVE). Les algorithmes présentés ici sont entraînés exclusivement sur le jeu de données `export_IA.csv`, généré en amont par notre propre pipeline de traitement de données (Partie Big Data).

L'architecture des scripts et l'exportation des modèles ont été rigoureusement pensées pour permettre un déploiement fluide en production et une intégration directe au sein de la future application Web (Partie Web).

## Stack Technique
Le pipeline de modélisation repose sur des standards industriels de la Data Science :
* **Langage :** Python 3
* **Manipulation de données :** Pandas, NumPy
* **Machine Learning :** Scikit-Learn
* **Visualisation Spatiale et Analytique :** Folium, Plotly, Matplotlib
* **Sérialisation :** Joblib / Pickle (export des modèles pour le web)

## Fonctionnalités et Modèles Implémentés
Conformément au cahier des charges, plusieurs approches d'apprentissage automatique ont été développées pour répondre aux différents besoins métiers :

### 1. Apprentissage Non-Supervisé : Clustering Spatial
* Regroupement des bornes de recharge en fonction de leurs coordonnées géographiques.
* Recherche du nombre optimal de clusters et évaluation de la pertinence (Silhouette Coefficient, Davies-Bouldin Index).

### 2. Apprentissage Supervisé : Classification
* **Régression Logistique :** Implémentation d'un modèle de classification pour anticiper et catégoriser la tarification, ainsi que pour prédire le type d'implantation de la station.
* Recherche des meilleurs hyperparamètres via `GridSearchCV`.

### 3. Apprentissage Supervisé : Régression
* Développement de modèles prédictifs visant à estimer la puissance nominale délivrée par une infrastructure en fonction de ses caractéristiques techniques (type de prise, courant, localisation).

## Structure du Dépôt
L'architecture de ce répertoire est conçue pour séparer l'expérimentation de la production :
* `/notebooks` : Fichiers Jupyter (`.ipynb`) contenant l'exploration des données (EDA), l'entraînement des modèles, la justification des variables et l'analyse des métriques de performance.
* `/scripts` : Fichiers Python (`.py`) exécutables en ligne de commande, capables de prendre en entrée les caractéristiques d'une nouvelle borne et de retourner une prédiction via le chargement des modèles pré-entraînés.
* `/models` : Fichiers sérialisés (`.pkl`) contenant les pipelines de prétraitement et les modèles validés, prêts à être consommés par le backend web.
* `/data` : Contient le jeu de données source `export_IA.csv`.
