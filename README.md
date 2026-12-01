# Prévision de la demande de missions – AmbuLink


<p align="center">
  <strong>Forecasting · Time Series Analysis · Decision Support</strong>
</p>

<p align="center">
  Test pratique ING-03 – 2027 · Étude de prévision hebdomadaire du nombre de missions d'ambulance par zone géographique, dans le but d'anticiper la demande et de faciliter la planification des ressources.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/Forecasting-Time%20Series-2E8B57?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Completed-2EA44F?style=for-the-badge" />
</p>

## 1. Présentation du projet

Ce projet consiste à prévoir le nombre de missions d'ambulance pour la semaine suivante, par zone géographique, afin de fournir des informations utiles à l'organisation des ressources.

L'étude porte sur cinq zones fictives de Sfax :
- Sfax Centre
- Sakiet Ezzit
- Sakiet Eddaier
- Chihia
- Thyna

Les données utilisées sont entièrement fictives et couvrent la période du 1er septembre au 30 novembre 2026.

## 2. Objectifs

- Générer un jeu de données fictif représentant des missions.
- Explorer et préparer les données.
- Analyser l'évolution de la demande par zone.
- Comparer plusieurs méthodes de prévision.
- Prévoir le nombre de missions pour la semaine du 1er au 7 décembre 2026.
- Construire des indicateurs d'aide à la décision.

## 3. Méthodologie

Le projet suit les étapes suivantes :

1. **Génération des données :** création d'un jeu de données fictif contenant les dates, les heures et les zones des missions.
2. **Exploration :** analyse des données, des valeurs manquantes, des doublons et de la répartition des missions.
3. **Préparation :** regroupement des missions par jour, puis par semaine et par zone.
4. **Prévision :** comparaison de deux méthodes :
   - Méthode naïve : utilisation des valeurs de la semaine précédente.
   - Moyenne mobile : calcul de la moyenne des quatre dernières semaines.
5. **Évaluation :** comparaison des méthodes à l'aide de la MAE (Mean Absolute Error).
6. **Aide à la décision :** calcul des variations, de la variabilité historique et des niveaux de vigilance.

## 4. Résultats

La moyenne mobile sur quatre semaines a obtenu les meilleurs résultats lors de l'évaluation :

| Méthode | MAE globale |
|---|---:|
| Méthode naïve | 8,07 |
| Moyenne mobile (4 semaines) | **5,70** |

La moyenne mobile a donc été retenue pour les prévisions finales.

### Prévisions du 1er au 7 décembre 2026

| Zone | Nombre de missions prévu |
|---|---:|
| Sfax Centre | 87 |
| Sakiet Ezzit | 47 |
| Sakiet Eddaier | 38 |
| Chihia | 27 |
| Thyna | 20 |
| **Total** | **219** |

## 5. Structure du dépôt

- `AmbuLink_ING03_Demand_Forecasting.ipynb` : notebook contenant les différentes étapes du projet, les analyses, les graphiques et les prévisions.
- `missions_fictives.csv` : jeu de données fictif utilisé pour l'étude.

## 6. Technologies utilisées

- Python
- Pandas
- NumPy
- Matplotlib
- Google Colab
- GitHub

## 7. Limites et perspectives

Cette étude repose sur des données fictives et une période historique de trois mois. Les résultats ne représentent donc pas la demande réelle d'AmbuLink.

Pour aller plus loin, on pourrait utiliser des données réelles, intégrer des facteurs supplémentaires (météo, jours fériés, événements locaux) et tester d'autres méthodes de prévision.

---

**Projet réalisé dans le cadre du test pratique AmbuLink – ING-03.**
