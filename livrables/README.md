# Livrables

Un dossier par livrable. Les références bibliographiques sont communes à tous (`livrables/references.bib`, à créer avec la première référence).

| Dossier | Livrable | Échéance officielle | Format imposé |
| --- | --- | --- | --- |
| `1_note_exploratoire/` | Note exploratoire | mar. 05/01/2027, 20 h | 4 à 5 pages, Word ou PDF, un fichier nommé `Groupe42` |
| `2_note_etape/` | Note d'étape | mar. 02/03/2027 | Voir « Les attendus de la note d'étape » (document à obtenir) |
| `3_rapport/` | Rapport V0, puis rapport final | mar. 20/04/2027, puis ven. 07/05/2027 | 20 à 25 pages de l'introduction à la conclusion, annexes de 15 pages au plus |
| `4_soutenance/` | Diaporama | jeu. 20 et ven. 21/05/2027 | 12 minutes de présentation, 13 minutes de questions |

Chaque rendu est bouclé 48 heures avant sa date officielle.

## Template de l'école

Le groupe utilise le template Quarto de l'école : <https://github.com/chlesieur/templates_ensai>. Il produit un PDF avec LaTeX.

Pour démarrer un livrable :

1. Copier dans le dossier du livrable `modèle_rapport_1.qmd` ou `modèle_rapport_2.qmd` (renommé sans accent) et `footnotes-fix.tex`.
2. Faire pointer la ligne `bibliography:` vers `../references.bib`.
3. Le logo attendu par le template est déjà dans `livrables/ressources/ensai_logo_1.png` : adapter le chemin de l'image.
4. Vérifier que le rendu fonctionne avant d'écrire : bouton Render de RStudio, ou `quarto render` dans un terminal.

Seul le PDF réellement déposé sur Moodle est versionné, sous son nom de dépôt. Les rendus intermédiaires ne le sont pas.
