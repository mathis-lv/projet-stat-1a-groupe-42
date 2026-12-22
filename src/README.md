# Scripts R

Les scripts sont numérotés dans l'ordre où ils s'exécutent. Une dizaine par étape du projet.

| Numéros | Étape | Exemples de noms |
| --- | --- | --- |
| `00` à `09` | Préparation des données | `00_config.R`, `01_extraire_france.R`, `02_selectionner_variables.R`, `03_qualifier_variables.R` |
| `10` à `19` | Analyse univariée | `10_univarie.R` |
| `20` à `29` | Analyse bivariée | `20_bivarie.R` |
| `30` à `39` | Analyse multivariée | `30_multivarie.R` |
| `40` à `49` | Classification | `40_classification.R` |

Les fonctions partagées (thème graphique, mise en forme des tableaux) vont dans `src/fonctions/`.

## Règles

1. Un script se nomme `NN_verbe_objet.R`, en minuscules, sans accent ni espace.
2. Chaque script doit tourner depuis une session R neuve, après les scripts de numéro inférieur.
3. Les chemins sont relatifs à la racine du projet. Pas de `setwd()`, pas de chemin propre à un ordinateur.
4. Aucun script ne modifie un fichier de `data/raw/`. Les bases de travail s'écrivent dans `data/derived/`.
5. Les figures et les tableaux des livrables sont produits par le code, jamais retouchés à la main ni copiés depuis une capture d'écran.
6. Un package ajouté se déclare avec `renv::snapshot()` dans la même pull request.

## En-tête de script

```r
# Objet    : ce que fait le script, en une phrase
# Entrées  : fichiers lus
# Sorties  : fichiers écrits
# Auteur   : prénom, date de création
```
