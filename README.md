# Anonymat, estime de soi et désirabilité sociale

![R](https://img.shields.io/badge/R-analyse-276DC3?logo=r&logoColor=white)
![N](https://img.shields.io/badge/N-60-555)
![Projet](https://img.shields.io/badge/L2_Psychologie-2025--2026-555)

Les étudiants répondent-ils de manière moins « socialement désirable » quand leurs réponses sont anonymes ? Et cet effet dépend-il de leur estime de soi ?

<p align="center">
  <img src="figures/interaction_anonymat_estime.png" width="680" alt="Score moyen de désirabilité sociale selon la condition (identifié vs anonyme) et le niveau d'estime de soi">
</p>

**En bref.** Les scores sont plus bas en condition anonyme (d = −0,46), mais la différence n'est pas significative avec 60 participants (p = .08). L'estime de soi n'a pas d'effet (d = 0,03).

> Projet de L2 Psychologie (UE *Initiation à la démarche de recherche – Méthodes*, Université de Bordeaux), réalisé en groupe de cinq. J'ai mené l'analyse sous R et rédigé le rapport. Note : 15/20.

## Méthodes

| | |
|---|---|
| **Plan** | Quasi-expérimental 2 × 2 inter-sujets |
| **Participants** | 60 étudiants, recrutement par convenance ; âge moyen 20,2 ans (ÉT 1,9) ; 65 % de femmes |
| **Anonymat** (provoquée) | *Identifié* (adresse e-mail demandée) vs *Anonyme* |
| **Estime de soi** (invoquée) | Échelle de Rosenberg (9 items, α = .77), dichotomisée à la médiane |
| **Désirabilité sociale** (VD) | Marlowe-Crowne forme C (13 items, score 0–13, α = .67) |
| **Analyses** | Tests t de Student (après Shapiro-Wilk et Levene), d de Cohen, vérification de l'âge et du sexe comme facteurs de confusion |

## Résultats

| Comparaison | Moyennes (ÉT) | Test | Taille d'effet |
|---|---|---|---|
| Anonyme vs Identifié | 4,73 (2,95) vs 6,00 (2,56) | t(58) = −1,78 ; p = .081 | d = −0,46 |
| Estime haute vs faible | 5,32 (2,81) vs 5,40 (2,85) | t(58) = 0,11 ; p = .914 | d = 0,03 |

Moyennes par cellule :

| | Estime faible | Estime haute |
|---|---|---|
| **Identifié** | 6,00 (n = 15) | 6,00 (n = 15) |
| **Anonyme** | 4,95 (n = 20) | 4,30 (n = 10) |

La baisse liée à l'anonymat est plus marquée chez les participants à estime haute (−1,70 contre −1,05 point), soit l'inverse de l'hypothèse. Cette interaction a été évaluée de manière descriptive (critère du cours), sans test statistique.

## Limites

- Échantillon petit (N = 60) : puissance insuffisante pour détecter un effet moyen.
- Le découpage à la médiane fait perdre de l'information et crée des cellules déséquilibrées (n = 10 à 20).
- L'estime de soi est mesurée, pas manipulée : son effet n'est pas causal.
- Un item de Rosenberg a été perdu (erreur de format du questionnaire).

## Ce que je ferais autrement

- Tester l'interaction avec un modèle linéaire, `lm(desirabilite ~ anonymat * estime)`, en gardant l'estime de soi continue.
- Calculer a priori la taille d'échantillon nécessaire pour un effet de d ≈ 0,5.

## Reproduire l'analyse

1. Ouvrir le dossier du dépôt dans RStudio (R ≥ 4.0).
2. Installer les packages : `install.packages(c("car", "psych", "effsize"))`.
3. Exécuter `script/analyse_estime_soi.R`.

Pour respecter la confidentialité promise aux participants, les données réelles ne sont pas publiées. Le script tourne sur `data/donnees_simulees.csv`, qui a la même structure mais des valeurs aléatoires : les résultats obtenus diffèrent donc de ceux présentés ici. La figure et les tableaux ci-dessus proviennent des données réelles.

## Contenu du dépôt

```
data/      donnees_simulees.csv (données simulées, même structure)
script/    analyse_estime_soi.R
figures/   figures du README
doc/       rapport complet (PDF)
```

*LE Ha Tram Anh — Université de Bordeaux, 2026*
