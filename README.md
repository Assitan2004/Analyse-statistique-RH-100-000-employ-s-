# HR Analytics — Analyse statistique de 100 000 employés

## Présentation du projet

Analyse exploratoire et statistique approfondie d'un jeu de données de 100 000 employés afin d'étudier les relations entre les départements, la performance professionnelle, la satisfaction des employés et le temps de travail.

Ce projet associe statistiques descriptives, statistiques inférentielles et visualisation des données pour accompagner la prise de décision dans le domaine des ressources humaines.

Une attention particulière est portée à la distinction entre significativité statistique et pertinence métier.

## Objectifs

- Explorer, préparer et contrôler la qualité des données RH.
- Analyser les caractéristiques des employés par département.
- Comparer les performances et la satisfaction des employés.
- Vérifier les conditions d'application des tests statistiques.
- Appliquer des tests paramétriques et non paramétriques.
- Mesurer les tailles d'effet.
- Étudier l'influence de la taille d'échantillon sur les résultats statistiques.
- Formuler des conclusions fondées sur les données.

## Présentation du dataset

| Caractéristique | Valeur |
|---|---|
| Nombre d'employés | 100 000 |
| Variables initiales | 20 |
| Départements | 9 |
| Valeurs manquantes | 0 |
| Doublons détectés | 0 |
| Format | CSV |

### Principales variables analysées

| Variable | Description |
|---|---|
| Department | Département |
| Performance_Score | Score de performance |
| Employee_Satisfaction_Score | Satisfaction des employés |
| Work_Hours_Per_Week | Temps de travail hebdomadaire |
| Monthly_Salary | Salaire mensuel |
| Overtime_Hours | Heures supplémentaires |
| Projects_Handled | Nombre de projets traités |
| Years_At_Company | Ancienneté |
| Hire_Date | Date d'embauche |

## Méthodologie

```text
Exploration du dataset
          ↓
Préparation et contrôle qualité
          ↓
Statistiques descriptives
          ↓
Visualisation des distributions
          ↓
Vérification des hypothèses statistiques
          ↓
Tests paramétriques et non paramétriques
          ↓
Calcul des tailles d'effet
          ↓
Interprétation statistique et métier
```

## Préparation des données

- Vérification des valeurs manquantes.
- Recherche des doublons.
- Contrôle des types de données.
- Conversion de la date d'embauche au format datetime.
- Création d'une variable catégorielle de satisfaction.
- Regroupement des observations par département.

### Catégorisation de la satisfaction

| Niveau | Intervalle |
|---|---|
| Faible | [0 ; 2] |
| Moyenne | ]2 ; 4] |
| Élevée | ]4 ; 5] |

## Résultats clés

| Indicateur | Résultat |
|---|---|
| Employés analysés | 100 000 |
| Départements étudiés | 9 |
| Temps de travail médian | 45 heures par semaine |
| Association département et satisfaction | Très faible |
| Différence de performance entre départements | Non significative |
| Différence de temps de travail | Non significative |
| Différence de satisfaction | Significative, mais effet très faible |

## 1. Statistiques descriptives

Calcul et comparaison des indicateurs statistiques par département :

- Moyenne.
- Médiane.
- Écart-type.
- Effectifs.
- Distribution des observations.

Les neuf départements présentent un temps de travail hebdomadaire médian de 45 heures, avec un écart-type proche de 8,9 heures.

Des histogrammes et des boxplots permettent de visualiser les distributions et leur dispersion.

## 2. Analyse des variables qualitatives

Étude de l'association entre le département et le niveau de satisfaction des employés.

| Indicateur | Résultat |
|---|---:|
| Khi-deux | 30,15 |
| Degrés de liberté | 16 |
| p-value | 0,0172 |
| V de Cramer | 0,0123 |
| T de Tschuprow | 0,0087 |

**Interprétation :** l'association est statistiquement significative au seuil de 5 %, mais sa taille d'effet est négligeable en pratique.

Ce résultat illustre l'importance de ne pas interpréter une p-value indépendamment de la taille d'effet.

### Influence de la taille d'échantillon

Un test exact de Fisher a également été réalisé sur un sous-échantillon de 40 employés appartenant aux départements IT et HR.

| Indicateur | Résultat |
|---|---:|
| Taille du sous-échantillon | 40 |
| Odds ratio | 2,2 |
| p-value | 0,4162 |

Aucune association statistiquement significative n'a été détectée sur ce sous-échantillon.

Cette comparaison illustre l'influence potentielle de la taille d'échantillon sur la puissance statistique.

## 3. Vérification des hypothèses statistiques

### Tests de normalité

- Shapiro-Wilk.
- Kolmogorov-Smirnov.
- Jarque-Bera.

Les résultats indiquent des écarts significatifs à la normalité pour les principales variables étudiées, avec des p-values inférieures à 0,0001.

### Tests d'homogénéité des variances

| Variable | Test de Levene — p-value |
|---|---:|
| Performance | 0,3940 |
| Satisfaction | 0,3313 |
| Temps de travail | 0,1987 |

Les tests de Levene et de Bartlett ne mettent pas en évidence de différence significative entre les variances des départements.

## 4. Comparaison statistique des départements

### ANOVA et Kruskal-Wallis

| Variable | ANOVA — p-value | Kruskal-Wallis — p-value | Eta carré |
|---|---:|---:|---:|
| Performance | 0,4673 | 0,4676 | 0,00008 |
| Temps de travail | 0,8018 | 0,8004 | 0,00005 |
| Satisfaction | 0,0055 | 0,0056 | 0,00022 |

Les deux approches statistiques conduisent à des conclusions similaires :

- Aucune différence significative détectée concernant la performance.
- Aucune différence significative détectée concernant le temps de travail.
- Différence statistiquement significative concernant la satisfaction, mais taille d'effet extrêmement faible.

## 5. Comparaisons post-hoc

Des comparaisons complémentaires ont été réalisées avec :

- Tukey HSD.
- Test t de Student.
- Test U de Mann-Whitney.
- d de Cohen.

### Comparaison Operations et Customer Support

| Indicateur | Résultat |
|---|---:|
| Satisfaction moyenne — Operations | 3,026 |
| Satisfaction moyenne — Customer Support | 2,968 |
| Écart moyen | 0,058 |
| Test t de Student — p-value | 0,00017 |
| Mann-Whitney — p-value | 0,00017 |
| d de Cohen | 0,050 |

Malgré une différence statistiquement significative, l'écart de satisfaction reste très faible sur une échelle de 5 points.

## 6. Analyse des corrélations

Calcul d'une matrice de corrélation de Spearman sur sept variables quantitatives :

- Performance.
- Satisfaction.
- Temps de travail.
- Heures supplémentaires.
- Salaire mensuel.
- Nombre de projets traités.
- Ancienneté.

Les résultats sont représentés sous forme de heatmap afin d'explorer les associations entre les variables.

## Visualisation des données

Les visualisations réalisées comprennent :

- Histogrammes de distribution.
- Diagrammes en boîte (boxplots).
- Comparaisons statistiques par département.
- Heatmap des corrélations de Spearman.

[Consulter les notebooks d'analyse](notebooks/)

## Conclusions et recommandations RH

| Constat | Recommandation |
|---|---|
| Absence de différence significative de performance | Explorer d'autres facteurs associés à la performance |
| Temps de travail comparable entre départements | Approfondir l'analyse des conditions de travail |
| Écarts de satisfaction très faibles | Éviter de fonder une décision RH uniquement sur la p-value |
| Association négligeable entre département et satisfaction | Étudier d'autres variables explicatives |
| Grand volume de données | Accompagner les tests statistiques de mesures de taille d'effet |

L'analyse ne met pas en évidence de différences importantes de performance ou de temps de travail entre les départements.

Les différences observées concernant la satisfaction sont statistiquement significatives, mais leur portée pratique reste très limitée.

Ces résultats ne permettent pas d'établir de relations causales.

## Technologies utilisées

| Domaine | Technologies |
|---|---|
| Programmation | Python |
| Manipulation des données | Pandas, NumPy |
| Statistiques inférentielles | SciPy |
| Analyse descriptive | Statistiques descriptives |
| Tests statistiques | Khi-deux, Fisher, ANOVA, Kruskal-Wallis, Student, Mann-Whitney |
| Tailles d'effet | V de Cramer, T de Tschuprow, Eta carré, Epsilon carré, d de Cohen |
| Visualisation | Matplotlib, Seaborn |
| Environnement | Google Colab, Jupyter Notebook |
| Versionnement | Git, GitHub |

## Structure du dépôt

```text
Analyse-statistique-RH-100-000-employ-s-/
│
├── data/                 # Données RH
├── notebooks/            # Analyses statistiques
├── requirements.txt      # Dépendances Python
└── README.md             # Documentation
```

## Reproduire l'analyse

1. Télécharger le dépôt.
2. Installer les dépendances indiquées dans requirements.txt.
3. Ouvrir les notebooks dans Jupyter Notebook ou Google Colab.
4. Vérifier le chemin d'accès au dataset.
5. Exécuter les cellules dans l'ordre.

## Perspectives d'amélioration

- Analyse multivariée des facteurs associés à la satisfaction.
- Modélisation statistique de la performance.
- Analyse des disparités salariales.
- Segmentation des profils d'employés.
- Développement de modèles prédictifs RH.
- Création d'un tableau de bord interactif avec Power BI.

## Compétences mobilisées

Data Analytics · Data Science · HR Analytics · People Analytics · Python · Pandas · NumPy · SciPy · Statistiques descriptives · Statistiques inférentielles · Tests d'hypothèses · ANOVA · Analyse des corrélations · Tailles d'effet · Data Visualization · Aide à la décision

## Auteur

**Assitan Yayi TOURE**

Étudiante en Mastère Data Engineering et Intelligence Artificielle à l'Efrei Paris.

Data Analytics & Data Engineering | Business Intelligence & Artificial Intelligence

[GitHub](https://github.com/Assitan2004) | [LinkedIn](https://www.linkedin.com/in/assitan-yayi-tour%C3%A9-0667902b1/) | [Portfolio](https://assitan2004.github.io/portfolio/)
