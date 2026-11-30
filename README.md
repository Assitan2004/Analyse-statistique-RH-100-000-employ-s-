# Projet 4 — Analyse Statistique de Données RH (100 000 Employés)

## Présentation du projet
Ce projet applique une méthodologie d'analyse exploratoire et de **statistique inférentielle** à un jeu de données Ressources Humaines de **100 000 employés** et **20 variables** (`HR_comma_sep.csv`).

Au-delà des tests d'hypothèses classiques, l'analyse met l'accent sur :
- La **vérification des hypothèses statistiques** (normalité et homoscédasticité) avant de comparer des groupes ;
- La distinction entre **significativité statistique** ($p$-value) et **portée pratique / taille d'effet** sur un grand échantillon ($N = 100\,000$) ;
- L'impact de la **taille d'échantillon** sur la puissance statistique (comparaison entre $N = 100\,000$ et un sous-échantillon de $n = 40$).

---

## Aperçu du dataset
- **Volume :** `100 000` observations × `20` variables initiales (+ création de la variable catégorielle `Satisfaction_Cat` : *Faible* `[0–2]`, *Moyenne* `(2–4]`, *Élevée* `(4–5]`).
- **Qualité des données :** `0` valeur manquante et `0` doublon détectés ; conversion de `Hire_Date` au format `datetime`.
- **Répartition par département :** 9 départements (*Marketing*, *Finance*, *Operations*, *IT*, *Sales*, *Legal*, *Customer Support*, *HR*, *Engineering*), chacun comptant environ `11 000` employés.

---

## Méthodologie & Résultats clés

### 1. Statistiques descriptives et visualisations
- Calcul des moyennes, écarts-types, médianes et effectifs par département sur `Performance_Score`, `Employee_Satisfaction_Score` et `Work_Hours_Per_Week`.
- La médiane du temps de travail hebdomadaire (`Work_Hours_Per_Week`) est de **45.0 h** dans l'ensemble des 9 départements, avec une moyenne proche de **45 h** et un écart-type d'environ **8.9 h**.
- Génération de **boxplots** et d'**histogrammes** pour visualiser la dispersion et la forme des distributions.

### 2. Variables qualitatives : Département × Satisfaction (`Satisfaction_Cat`)
- **Test du Khi-deux d'indépendance :** $\chi^2 = 30.15$, $ddl = 16$, $p = 0.0172$ $\rightarrow$ lien statistiquement significatif au seuil de $5\%$.
- **Tailles d'effet :** **V de Cramer = `0.0123`** et **T de Tschuprow = `0.0087`** $\rightarrow$ association **négligeable** en pratique. Avec $100\,000$ observations, de faibles écarts de l'ordre de $1$ à $2$ points de pourcentage deviennent significatifs sans constituer un levier RH majeur.
- **Test exact de Fisher sur petit échantillon ($n = 40$, IT vs HR) :** *Odds ratio* $= 2.2$, $p = 0.4162$ $\rightarrow$ aucune différence significative détectée sur un échantillon réduit, illustrant l'effet de la taille d'échantillon sur la puissance statistique.

### 3. Conditions d'application : Normalité & Homoscédasticité
- **Normalité** (*Shapiro-Wilk* sur $n = 500$, *Kolmogorov-Smirnov* standardisé, *Jarque-Bera*) : $p < 0.0001$ pour `Performance_Score`, `Employee_Satisfaction_Score` et `Work_Hours_Per_Week`, avec un aplatissement (*kurtosis*) négatif autour de `-1.2` à `-1.3` (distributions plutôt uniformes/platicurtiques que gaussiennes).
- **Homogénéité des variances** (*Levene* et *Bartlett* entre les 9 départements) : $p > 0.05$ sur les trois variables (ex. *Levene* : $p = 0.3940$, $0.3313$ et $0.1987$), indiquant des variances homogènes entre départements.

### 4. Comparaison des 9 départements (Paramétrique vs Non paramétrique)
- **ANOVA à un facteur & test de Kruskal-Wallis :**
  - `Performance_Score` : ANOVA $F = 0.958$ ($p = 0.4673$, $\eta^2 = 0.00008$) ; Kruskal-Wallis $H = 7.658$ ($p = 0.4676$, $\varepsilon^2 \approx 0$) $\rightarrow$ pas de différence entre départements.
  - `Work_Hours_Per_Week` : ANOVA $F = 0.572$ ($p = 0.8018$, $\eta^2 = 0.00005$) ; Kruskal-Wallis $H = 4.589$ ($p = 0.8004$, $\varepsilon^2 \approx 0$) $\rightarrow$ pas de différence entre départements.
  - `Employee_Satisfaction_Score` : ANOVA $F = 2.711$ ($p = 0.0055$, $\eta^2 = 0.00022$) ; Kruskal-Wallis $H = 21.639$ ($p = 0.0056$, $\varepsilon^2 = 0.00014$) $\rightarrow$ différence statistiquement significative mais taille d'effet extrêmement faible.
- **Comparaisons post-hoc & deux groupes (*Tukey HSD*, *t de Student*, *Mann-Whitney U*, *d de Cohen*) :**
  - Sur `Employee_Satisfaction_Score`, *Tukey HSD* met en évidence de légers écarts significatifs entre **Customer Support vs IT** (écart `-0.055`, $p = 0.0105$) et **Customer Support vs Operations** (écart `-0.058`, $p = 0.0054$).
  - Entre **Operations** (moyenne `3.026`) et **Customer Support** (moyenne `2.968`), l'écart moyen est de `0.058` point sur 5 (*t de Student* $p = 0.00017$, *Mann-Whitney U* $p = 0.00017$), avec un **$d$ de Cohen = `0.050`** (effet très faible).

### 5. Corrélations de Spearman
- Calcul de la matrice de corrélation de rang de Spearman sur 7 variables quantitatives (`Performance_Score`, `Employee_Satisfaction_Score`, `Work_Hours_Per_Week`, `Overtime_Hours`, `Monthly_Salary`, `Projects_Handled`, `Years_At_Company`) et visualisation via une *heatmap*.

---

## Conclusion métier
Dans ce jeu de données, **le département seul n'explique ni la performance, ni le volume horaire hebdomadaire, et n'a qu'un impact très marginal sur la satisfaction des employés**. Ce projet illustre pourquoi il est indispensable en Data / Statistiques d'accompagner chaque $p$-value d'une mesure de taille d'effet et d'une lecture métier avant de recommander des actions.

---

## Stack technique
- **Langage :** Python 3
- **Bibliothèques :** `pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`
- **Environnement :** Google Colab / Jupyter Notebook

## Auteur
Projet réalisé dans le cadre de mon parcours en Data / Statistiques.
