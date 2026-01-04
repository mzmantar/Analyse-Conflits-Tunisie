# Analyse des conflits armés en Tunisie (UCDP)

## Description

Ce projet présente une analyse descriptive et exploratoire des événements de violence politique et de conflits armés en Tunisie, basée sur les données du Uppsala Conflict Data Program (UCDP).

## Auteur

**Mohamed Mehdi ZMANTAR**

## Objectifs de l'analyse

- Décrire la structure des événements (nombre, période, qualité des informations)
- Analyser les types de violence (State-based / Non-state / One-sided)
- Identifier les acteurs et dyades dominantes
- Étudier l'évolution temporelle des événements et décès
- Examiner la dimension spatiale (gouvernorats et coordonnées)
- Analyser la létalité et la part de victimes civiles
- Réaliser des analyses croisées (type × temps, type × espace)

## Structure du projet

```
Project_R_Template/
├── qmd/
│   └── analyse-conflits-tunisie.qmd    # Document d'analyse principal
├── csv/
│   └── conflict_data_tun.csv           # Données UCDP Tunisie
├── docs/
│   └── qmd/
│       └── analyse-conflits-tunisie.html  # Rapport HTML généré
├── _extensions/                         # Extensions Quarto
├── _quarto.yml                          # Configuration Quarto
└── README.md                            # Ce fichier
```

## Prérequis

### Logiciels

- [R](https://www.r-project.org/) (version 4.0+)
- [RStudio](https://posit.co/download/rstudio-desktop/) (recommandé)
- [Quarto](https://quarto.org/docs/get-started/) (version 1.3+)

### Packages R requis

```r
install.packages(c(
  "tidyverse",
  "lubridate",
  "knitr",
  "scales",
  "forcats"
))
```

## Installation

1. Cloner ou télécharger ce dépôt
2. Ouvrir le projet dans RStudio : `Analyse_Conflits_Tunisie.Rproj`
3. Installer les packages R requis (voir ci-dessus)
4. Vérifier que Quarto est installé : `quarto --version`

## Utilisation

### Générer le rapport HTML

**Option 1 : Depuis RStudio**
- Ouvrir `qmd/analyse-conflits-tunisie.qmd`
- Cliquer sur "Render" (ou Ctrl+Shift+K)

**Option 2 : Ligne de commande**
```powershell
quarto render qmd/analyse-conflits-tunisie.qmd
```

**Option 3 : Tout le projet**
```powershell
quarto render
```

Le fichier HTML sera généré dans `docs/qmd/analyse-conflits-tunisie.html`

### Prévisualiser en temps réel

Pour visualiser le document avec rechargement automatique lors des modifications :

```powershell
quarto preview qmd/analyse-conflits-tunisie.qmd
```

Cette commande :
- Lance un serveur web local
- Ouvre automatiquement le navigateur
- Recharge la page à chaque modification du fichier
- Utile pendant le développement et l'édition

## Méthodologie

L'analyse utilise une approche descriptive et exploratoire :

- **Nettoyage des données** : traitement des métadonnées UCDP, conversion des types, validation
- **Analyses univariées** : distributions, tendances centrales, dispersions
- **Analyses temporelles** : évolution des événements et décès par année
- **Analyses spatiales** : répartition par gouvernorat, cartographie
- **Analyses croisées** : type de violence × temps, gouvernorat × type
- **Visualisations** : histogrammes, séries temporelles, boxplots, heatmaps

## Données

### Uppsala Conflict Data Program (UCDP) - Geographically Referenced Event Dataset (GED)

- **URL** : [https://data.humdata.org](https://data.humdata.org/dataset/ucdp-data-for-tunisia)
- **Format** : CSV
- **Période couverte** : Visible dans l'analyse
- **Variables clés** : 
  - Date, localisation (coordonnées, gouvernorats)
  - Type de violence (1=State-based, 2=Non-state, 3=One-sided)
  - Acteurs (side_a, side_b, dyade)
  - Décès estimés (best, low, high)
  - Décès par catégorie (civils, combattants A/B, inconnus)

### Variables principales

| Variable | Description |
|----------|-------------|
| `id` | Identifiant unique de l'événement |
| `annee` | Année de l'événement |
| `type_violence` | Type de violence (facteur) |
| `side_a` / `side_b` | Acteurs impliqués |
| `meilleur_estime` | Meilleure estimation des décès |
| `deces_civils` | Nombre de victimes civiles |
| `adm_1` | Gouvernorat (division administrative) |
| `latitude` / `longitude` | Coordonnées géographiques |
| `date_start` / `date_end` | Dates de début/fin |

## Résultats clés

Les principaux résultats sont disponibles dans le rapport HTML généré. L'analyse couvre :

- ✅ Nombre total d'événements et période couverte
- ✅ Distribution temporelle des conflits
- ✅ Répartition géographique par gouvernorat
- ✅ Typologie des violences
- ✅ Identification des acteurs principaux
- ✅ Analyse de la létalité
- ✅ Part des victimes civiles

## Limitations

- **Données événementielles** : dépendance à la couverture médiatique et aux sources
- **Analyse descriptive** : pas d'identification causale
- **Échantillon limité** : généralisation avec prudence
- **Qualité des données** : certaines valeurs manquantes

## Perspectives d'amélioration

- Cartographie interactive avec `leaflet` ou `sf`
- Analyse de séries temporelles avancée
- Modèles prédictifs (avec prudence vu la taille de l'échantillon)
- Comparaison régionale (Maghreb, MENA)
- Analyse de réseaux d'acteurs


---