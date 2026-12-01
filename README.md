# AmbuLink — Prévision de la demande de missions

<p align="center">
  <strong>Forecasting · Time Series Analysis · Decision Support</strong>
</p>

<p align="center">
  Étude de prévision hebdomadaire du nombre de missions d'ambulance par zone géographique, dans le but d'anticiper la demande et de faciliter la planification des ressources.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/Forecasting-Time%20Series-2E8B57?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Completed-2EA44F?style=for-the-badge" />
</p>

---

## 1. Présentation du projet

La disponibilité des ressources de transport sanitaire dépend notamment de la capacité à anticiper les besoins opérationnels.

Ce projet vise à développer une approche de prévision de la demande de missions d'ambulance, à partir de données historiques, afin d'estimer le volume de missions attendu pour chaque zone géographique.

L'étude s'inscrit dans le cadre du **test pratique ING-03 – AmbuLink (2027)**.

Elle repose sur un jeu de données entièrement fictif représentant les missions enregistrées dans cinq zones de Sfax, sur une période de trois mois, du 1er septembre au 30 novembre 2026.

L'objectif final est de transformer les observations historiques en prévisions et en indicateurs susceptibles de soutenir la planification opérationnelle.

## 2. Objectifs

- Constituer un jeu de données représentatif de l'activité des missions d'ambulance.
- Explorer, nettoyer et structurer les données.
- Étudier les tendances temporelles et la répartition géographique de la demande.
- Comparer différentes méthodes de prévision hebdomadaire.
- Sélectionner la méthode présentant les meilleures performances.
- Estimer la demande pour la semaine du 1er au 7 décembre 2026.
- Élaborer des indicateurs d'aide à la décision pour identifier les zones nécessitant une attention particulière.

## 3. Périmètre de l'étude

**Zones géographiques étudiées**

| Zone | Localisation |
|---|---|
| Sfax Centre | Sfax, Tunisie |
| Sakiet Ezzit | Sfax, Tunisie |
| Sakiet Eddaier | Sfax, Tunisie |
| Chihia | Sfax, Tunisie |
| Thyna | Sfax, Tunisie |

**Caractéristiques des données**

| Caractéristique | Valeur |
|---|---|
| Nature des données | Entièrement fictives |
| Période historique | 01/09/2026 – 30/11/2026 |
| Nombre de zones | 5 |
| Granularité initiale | Mission individuelle |
| Granularité de prévision | Hebdomadaire par zone |
| Horizon de prévision | 01/12/2026 – 07/12/2026 |

## 4. Méthodologie

Le travail suit une démarche structurée d'analyse et de prévision des séries temporelles.

### 4.1. Génération des données

Création d'un jeu de données fictif représentant l'activité des missions d'ambulance.

Chaque observation contient notamment :
- La date de la mission.
- L'heure de la mission.
- La zone géographique concernée.

### 4.2. Exploration et analyse descriptive

Une première exploration permet de comprendre la structure et la qualité des données :

- Dimensions et types des variables.
- Détection des valeurs manquantes.
- Identification des doublons.
- Répartition des missions par zone.
- Analyse de l'évolution temporelle de la demande.

### 4.3. Préparation des données

Les données individuelles sont transformées pour obtenir une série temporelle exploitable :

1. Regroupement des missions par jour et par zone.
2. Agrégation des volumes à l'échelle hebdomadaire.
3. Construction d'un historique de demande pour chaque zone.

Cette transformation permet de comparer les évolutions temporelles et d'appliquer les méthodes de prévision sur une base homogène.

### 4.4. Comparaison des méthodes de prévision

Deux approches ont été étudiées :

**Méthode naïve (Naive Forecasting)**

La prévision correspond au nombre de missions observé durant la dernière semaine disponible.

Cette méthode constitue une référence simple pour mesurer l'intérêt d'une approche de prévision plus élaborée.

**Moyenne mobile sur quatre semaines (Moving Average)**

La prévision est calculée à partir de la moyenne des volumes observés durant les quatre dernières semaines disponibles.

Cette approche permet de lisser les fluctuations ponctuelles et de mieux représenter le niveau récent de la demande.

### 4.5. Évaluation des performances

Les deux méthodes sont comparées à l'aide de la **MAE (Mean Absolute Error)**.

\[
MAE = \frac{1}{n}\sum_{i=1}^{n}|y_i-\hat{y}_i|
\]

Cette métrique mesure l'écart absolu moyen entre les valeurs réelles et les valeurs prédites. Une MAE plus faible indique une meilleure précision.

### 4.6. Indicateurs d'aide à la décision

Au-delà des prévisions, des indicateurs complémentaires sont construits pour faciliter l'interprétation des résultats :

- **Volume prévisionnel :** nombre de missions attendu par zone.
- **Variation de la demande :** évolution du volume prévu par rapport à la période de référence.
- **Variabilité historique :** écart-type des volumes hebdomadaires, permettant d'apprécier la stabilité ou l'irrégularité de la demande.
- **Niveau de vigilance :** indicateur de priorité opérationnelle construit à partir du volume prévisionnel et de la variation de la demande.

Ces indicateurs permettent de distinguer les zones présentant une demande importante de celles connaissant des évolutions ou des fluctuations nécessitant une attention particulière.

## 5. Résultats et performances

### 5.1. Comparaison des méthodes

L'évaluation a donné les résultats suivants :

| Méthode | MAE globale |
|---|---:|
| Méthode naïve | 8,07 |
| Moyenne mobile (4 semaines) | **5,70** |

<details>
<summary>Interprétation des résultats</summary>

La moyenne mobile obtient une MAE inférieure à celle de la méthode naïve.

Elle réduit l'erreur absolue moyenne d'environ 29,4 % par rapport à la référence naïve.

Elle est donc retenue pour produire les prévisions finales.

</details>

### 5.2. Prévisions hebdomadaires

**Période cible : du 1er au 7 décembre 2026**

| Zone géographique | Missions prévues |
|---|---:|
| Sfax Centre | 87 |
| Sakiet Ezzit | 47 |
| Sakiet Eddaier | 38 |
| Chihia | 27 |
| Thyna | 20 |
| **Total** | **219** |

<details>
<summary>Analyse des prévisions</summary>

Sfax Centre présente le volume prévisionnel le plus important, avec 87 missions, suivie de Sakiet Ezzit avec 47 missions.

Ces estimations permettent d'identifier les zones concentrant les volumes de demande les plus élevés et constituent un point de départ pour réfléchir à la répartition des ressources.

</details>

### 5.3. Exploitation opérationnelle

Les prévisions sont complétées par des indicateurs de variation et de variabilité historique.

L'intérêt de cette approche est de ne pas considérer uniquement le volume de missions attendu, mais également la dynamique de la demande dans chaque zone.

Les résultats peuvent ainsi contribuer à :
- Anticiper les besoins opérationnels.
- Identifier les zones à forte demande.
- Repérer les variations inhabituelles.
- Orienter la réflexion sur la répartition des ressources disponibles.

## 6. Technologies et outils

| Technologie | Utilisation |
|---|---|
| Python | Développement et traitement des données |
| Pandas | Manipulation et agrégation des données |
| NumPy | Calculs numériques et statistiques |
| Matplotlib | Visualisation des données |
| Google Colab | Environnement de développement |
| Git & GitHub | Versionnement et hébergement du projet |

## 7. Structure du dépôt

```text
AmbuLink/
│
├── AmbuLink_ING03_Demand_Forecasting.ipynb
│   └── Notebook : exploration, préparation,
│       analyse, comparaison et prévisions
│
├── missions_fictives.csv
│   └── Jeu de données fictif des missions
│
└── README.md
    └── Documentation du projet
```

## 8. Limites et perspectives

### Limites

Cette étude constitue une expérimentation sur des données synthétiques et présente plusieurs limites :

- Les données ne correspondent pas à l'activité réelle d'AmbuLink.
- La période historique de trois mois reste limitée pour caractériser les tendances saisonnières.
- Les méthodes étudiées reposent principalement sur les observations historiques et ne prennent pas en compte des facteurs externes.
- Les performances obtenues sur ces données fictives ne garantissent pas les mêmes résultats sur des données réelles.

### Perspectives d'amélioration

Plusieurs pistes pourraient enrichir cette approche :

- Exploiter des historiques réels de missions.
- Intégrer des variables explicatives telles que les conditions météorologiques, les jours fériés et les événements locaux.
- Étudier des méthodes avancées de prévision des séries temporelles.
- Optimiser les paramètres des modèles et approfondir leur évaluation.
- Développer un tableau de bord interactif pour visualiser les prévisions et les indicateurs opérationnels.
- Évaluer l'utilité des prévisions dans un scénario réel de planification des ressources.

## 9. Reproductibilité

Pour reproduire l'étude :

1. Cloner le dépôt GitHub.
2. Ouvrir `AmbuLink_ING03_Demand_Forecasting.ipynb` dans Google Colab ou Jupyter Notebook.
3. Charger le fichier `missions_fictives.csv`.
4. Exécuter les cellules dans l'ordre pour reproduire les analyses, l'évaluation et les prévisions.

##  10. Contexte du projet

**AmbuLink – Test pratique ING-03 (2027)**

Projet d'analyse de données et de prévision de la demande, visant à explorer l'utilisation des méthodes statistiques et de l'analyse prédictive dans un contexte d'aide à la décision opérationnelle.


  <sub>AmbuLink · Demand Forecasting · 2027</sub>
</p>
