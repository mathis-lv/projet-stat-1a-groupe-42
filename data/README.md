# Données

Git ne suit dans ce dossier que ce fichier et, une fois ajouté, l'extrait France. Tout le reste est ignoré par `.gitignore`.

| Dossier | Contenu | Règle |
| --- | --- | --- |
| `data/raw/` | Fichiers d'origine | Jamais modifiés. Aucun script n'y écrit, sauf le script d'extraction qui crée l'extrait France une fois. |
| `data/derived/` | Bases de travail | Toujours régénérées par les scripts de `src/`, jamais modifiées à la main, jamais versionnées. |

## Fichiers attendus dans `data/raw/`

| Fichier | Taille | Versionné | Origine |
| --- | --- | --- | --- |
| `stu_qqq.rds` | environ 700 Mo | Non, jamais | `U:/Enseignements/Projet Stat 1A 2026` |
| `stu_qqq_france.rds` | environ 7 Mo | Oui, une seule fois | Produit par `src/01_extraire_france.R` |
| `dico_var_pisa_2022.xlsx` | 0,6 Mo | Non | Fourni par l'école |
| Questionnaire élève (PDF) | 1,2 Mo | Non | Fourni par l'école |

## À savoir

- GitHub refuse les fichiers de plus de 100 Mo : la base complète ne peut pas être poussée, et ne doit pas l'être.
- Un fichier binaire modifié puis recommité ajoute sa taille entière à l'historique. L'extrait France se commite donc une fois et ne se modifie plus. Les recodages et les sélections se font dans `data/derived/`.
- Contrôles à refaire après l'extraction : 6 770 élèves et 1 278 colonnes (constat du 10/12/2026, à recalculer en R).
- Convention de l'école : tous les élèves ont le même poids. Les résultats s'écartent donc un peu des chiffres publiés, et les livrables doivent le dire.
- Le dépôt est public. Avant d'y ajouter l'extrait, attendre la réponse du tuteur à la question correspondante de `docs/questions-tuteur.md`.
