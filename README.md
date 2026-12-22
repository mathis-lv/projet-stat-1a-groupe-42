# Projet de statistique 1A, groupe 42

**Sujet 15.** Les conditions de vie et les activités physiques sont-elles associées au bien-être et aux performances scolaires ?

Étude de statistique exploratoire sur le questionnaire élève de l'enquête PISA 2022 (OCDE), restreinte à la France, menée en R à l'ENSAI de décembre 2026 à mai 2027.

## Où trouver quoi

| Besoin | Fichier |
| --- | --- |
| Qui fait quoi, pour quand | [`docs/ROADMAP.md`](docs/ROADMAP.md) |
| Mes tâches, dans l'ordre | [`docs/taches/`](docs/taches/), un fichier par membre, et les [issues GitHub](https://github.com/mathis-lv/projet-stat-1a-groupe-42/issues) |
| Consignes officielles (calendrier, livrables) | [`docs/consignes-officielles.md`](docs/consignes-officielles.md) |
| Ce qu'un rendu doit respecter | [`docs/checklists.md`](docs/checklists.md) |
| Questions à poser au tuteur et ses réponses | [`docs/questions-tuteur.md`](docs/questions-tuteur.md) |
| Décisions du groupe | [`docs/decisions.md`](docs/decisions.md) |
| Usages de l'IA | [`docs/journal-ia.md`](docs/journal-ia.md) |
| Points hebdomadaires et comptes rendus de suivi | [`docs/suivi/`](docs/suivi/) |
| Données : où les mettre, ce qui est versionné | [`data/README.md`](data/README.md) |
| Règles d'écriture des scripts | [`src/README.md`](src/README.md) |
| Livrables et template de l'école | [`livrables/README.md`](livrables/README.md) |

Le carnet de bord officiel est un Google Docs partagé avec le tuteur. Les tableaux de `docs/ROADMAP.md` ont les mêmes colonnes que lui et s'y recopient tels quels.

## Équipe et rôles

Un référent par rôle, avec rotation à chaque phase. Le référent ne fait pas tout : il s'assure que c'est fait, à temps et relu.

| Phase | Coordinateur | Données | Méthodologie | Rapport |
| --- | --- | --- | --- | --- |
| 1. Note exploratoire (05/01/2027) | Kyllian | Paulin | Mehdi | Mathis |
| 2. Note d'étape (02/03/2027) | Mathis | Kyllian | Paulin | Mehdi |
| 3. Rapport V0 (20/04/2027) | Mehdi | Mathis | Kyllian | Paulin |
| 4. Rapport final et soutenance (07/05 et 20-21/05/2027) | Paulin | Mehdi | Mathis | Kyllian |

## Installation

1. Installer R (le fichier `renv.lock` a été créé avec R 4.6.1), RStudio et [Quarto](https://quarto.org/docs/get-started/).
2. Installer LaTeX pour le template de l'école : `quarto install tinytex` dans un terminal.
3. Cloner le dépôt et ouvrir `projet-stat-1a-groupe-42.Rproj` dans RStudio.
4. Lancer `renv::restore()` dans la console pour installer les packages du projet.
5. Placer les données comme indiqué dans [`data/README.md`](data/README.md).

## Arborescence

```
data/         données (raw : fichiers d'origine ; derived : bases de travail régénérées)
src/          scripts R numérotés dans l'ordre d'exécution
livrables/    un dossier par livrable, références bibliographiques communes
docs/         organisation : feuille de route, check-lists, décisions, suivi
renv/         verrouillage des packages
```

## Règles de travail

1. Une issue GitHub par tâche, attribuée à une seule personne, avec un ou deux relecteurs et un niveau d'importance (P1 indispensable, P2 importante, P3 utile).
2. Une branche par issue, créée depuis `main` à jour, supprimée après la fusion.
3. Une pull request par branche. Le relecteur relance le code ou le rendu avant d'approuver.
4. `main` doit toujours s'exécuter : on ne fusionne rien qui casse un script ou un rendu.
5. `git status` se lit avant chaque commit. La base complète n'entre jamais dans le dépôt.
6. Au point hebdomadaire, le coordinateur de la phase passe en revue les tâches terminées. Avant chaque dépôt, les quatre membres valident le livrable avec sa check-list.
7. Tout usage de l'IA est noté dans `docs/journal-ia.md`. Chacun doit pouvoir expliquer sans aide ce qu'il a intégré.
