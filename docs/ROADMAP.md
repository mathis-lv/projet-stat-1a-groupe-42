# Feuille de route, du 21/12/2026 au 21/05/2027

Les tableaux de tâches ont les colonnes du carnet de bord : ils s'y recopient tels quels. La colonne « Remarques » donne le relecteur, les tâches dont celle-ci dépend et le critère de fin.

- Les durées sont des estimations, hors relectures et réunions. Elles s'ajustent au point hebdomadaire.
- Les échéances intermédiaires sont des repères. Seules les dates officielles et les bouclages (48 heures avant) sont fermes.
- Chaque tâche devient une issue GitHub, attribuée à une seule personne et rattachée à la milestone de son livrable. Une ligne qui concerne plusieurs membres donne une issue par membre.
- La liste de chacun, dans l'ordre où traiter les tâches, est dans `docs/taches/`.

## 1. Rôles et échéances

| Phase | Coordinateur | Données | Méthodologie | Rapport | Bouclage | Date officielle |
| --- | --- | --- | --- | --- | --- | --- |
| 1. Note exploratoire | Kyllian | Paulin | Mehdi | Mathis | dim. 03/01, dépôt lun. 04/01 | mar. 05/01, 20 h |
| 2. Note d'étape | Mathis | Kyllian | Paulin | Mehdi | dim. 28/02, dépôt lun. 01/03 | mar. 02/03 |
| 3. Rapport V0 | Mehdi | Mathis | Kyllian | Paulin | dim. 18/04, dépôt lun. 19/04 | mar. 20/04 |
| 4. Rapport final | Paulin | Mehdi | Mathis | Kyllian | mer. 05/05, dépôt jeu. 06/05 | ven. 07/05 |
| 4. Soutenance | Paulin | Mehdi | Mathis | Kyllian | mar. 18/05 | jeu. 20 et ven. 21/05 |

Correspondance avec les postures décrites par l'école : coordinateur = explorateur, données = data miner, méthodologie = data analyst, rapport = rédacteur.

## 2. Ce que le groupe apporte à chaque journée de suivi

Le matériel est prêt 48 heures avant. Le compte rendu est écrit le jour même dans le carnet de bord et dans `docs/suivi/`.

| Suivi | Prêt le | Ce que le groupe apporte |
| --- | --- | --- |
| mar. 12/01 | 10/01 | Note déposée, tableau des variables avec leur taux de réponse, plan d'analyse bivariée provisoire, 3 questions |
| mar. 09/02 | 07/02 | Synthèse d'une page des résultats bivariés, 3 à 4 figures conformes, tableau de qualification des variables, 3 questions |
| mar. 09/03 | 07/03 | Note d'étape déposée, méthode multivariée proposée avec ses variables, plan du rapport, 3 questions |
| mar. 06/04 | 04/04 | Axes lus et commentés, projet de classification, plan dont les titres énoncent un résultat, 3 questions |
| mar. 27/04 | 25/04 | V0 déposée, points à trancher, tableau des corrections prévues, 3 questions |
| ven. 14/05 | 12/05 | Diaporama complet, présentation chronométrée, banque de questions |

## 3. Phase 1 : note exploratoire

Repères : dépôt Git en ordre et postes prêts le 24/12 ; matière réunie le 27/12 ; réunion de cadrage en visio le 28/12 au plus tard ; contenus prêts le 31/12 ; bouclage le 03/01 ; dépôt le 04/01.

| Tâche | État | Échéance prévue | Qui ? | Durée | Remarques | Échéance réelle |
| --- | --- | --- | --- | --- | --- | --- |
| 1.1 Remettre le dépôt en ordre : structure, `.gitignore`, README, dossier `docs/` | En cours | 22/12 | Kyllian | 1 h 30 | Relit : Mathis. Fin : pull request fusionnée, plus de trace du TP sur `main`. | |
| 1.2 Envoyer au tuteur les questions A de `docs/questions-tuteur.md` | Pas commencé | 22/12 | Kyllian | 30 min | Relit : Paulin. Fin : réponses notées dans le fichier et au carnet. | |
| 1.3 Copier le modèle de carnet de bord, le partager avec le tuteur et le groupe, y coller cette feuille de route | Pas commencé | 24/12 | Kyllian | 45 min | Relit : Mathis. Fin : lien du carnet connu des quatre membres. | |
| 1.4 Poste prêt : clone, `renv::restore()`, Quarto et TinyTeX, données en place, une pull request test | Pas commencé | 24/12 | Chacun | 45 min chacun | Suivi : Kyllian. Dépend de 1.1. Fin : quatre auteurs dans l'historique Git. | |
| 1.5 Script d'extraction France depuis la base de l'école | Pas commencé | 27/12 | Paulin | 2 h | Relit : Kyllian. Dépend de 1.1. Fin : 6 770 élèves et 1 278 colonnes retrouvés. | |
| 1.6 Tableau des variables candidates : question exacte, modalités, taux de réponse en France | Pas commencé | 27/12 | Paulin | 3 h | Relit : Mehdi. Dépend de 1.5. Fin : les quatre notions du sujet sont couvertes. | |
| 1.7 Définir les termes du sujet et lister les a priori du groupe | Pas commencé | 27/12 | Kyllian | 2 h | Relit : Mathis. Fin : une page, chaque a priori relié à des variables candidates. | |
| 1.8 Réunir 6 à 8 références candidates, 2 par membre, dont « l'étude d'Harvard » identifiée | Pas commencé | 27/12 | Kyllian | 2 h, plus 1 h pour chacun des trois autres | Relit : Mehdi. Fin : références complètes, avec ce que chacune apporte au sujet. | |
| 1.9 Choisir les méthodes univariées selon le type de variable et la façon de traiter les valeurs manquantes | Pas commencé | 27/12 | Mehdi | 1 h 30 | Relit : Paulin. Dépend de 1.6. Fin : fiche d'une page que chacun sait expliquer. | |
| 1.10 Réunion de cadrage en visio | Pas commencé | 28/12 | Tous | 1 h chacun | Animation : Kyllian. Dépend de 1.6 à 1.9. Fin : notés dans `docs/suivi/` la problématique provisoire, les 3 références, la variable d'intérêt, les variables explicatives et le plan. | |
| 1.11 Plan détaillé et squelette Quarto de la note avec le template de l'école | Pas commencé | 29/12 | Mathis | 1 h 30 | Relit : Mehdi. Dépend de 1.10. Fin : PDF vide conforme, fichier nommé `Groupe42`. | |
| 1.12 Fiche de lecture d'une référence retenue, au gabarit commun | Pas commencé | 30/12 | Kyllian, Mehdi, Mathis | 2 h 30 chacun | Relecture croisée. Dépend de 1.10. Fin : méthode, résultats chiffrés, lien avec le sujet, question soulevée. | |
| 1.13 Analyse univariée de la variable d'intérêt : code, un tableau, une figure, commentaire ; format de résumé commun avec 1.14 | Pas commencé | 31/12 | Mehdi | 4 h | Relit : Paulin. Dépend de 1.5, 1.9, 1.10. Fin : chiffres recalculés par le relecteur. | |
| 1.14 Présenter la base et les variables explicatives retenues, avec un résumé univarié de chacune et le traitement des valeurs manquantes et extrêmes | Pas commencé | 31/12 | Paulin | 3 h | Relit : Kyllian. Dépend de 1.6, 1.10. Fin : choix justifiés par les lectures. | |
| 1.15 Rédiger la partie 1 à partir des trois fiches | Pas commencé | 01/01 | Mathis | 3 h | Relit : Kyllian. Dépend de 1.7, 1.12. Fin : 2 à 3 pages, chaque source reliée au sujet, démarche de réflexion visible. | |
| 1.16 Assembler et mettre en forme la note | Pas commencé | 02/01 | Mathis | 1 h | Relit : Mehdi. Dépend de 1.13 à 1.15. Fin : 4 à 5 pages rendues depuis `main`. | |
| 1.17 Relecture croisée avec la check-list, carnet de bord à jour | Pas commencé | 03/01 | Kyllian | 2 h 30 | Validation par les quatre membres. Dépend de 1.16. Fin : check-list sans case vide. | |
| 1.18 Déposer sur Moodle et contrôler le fichier déposé | Pas commencé | 04/01 | Mathis | 15 min | Suppléant : Paulin. Dépend de 1.17. Fin : fichier rouvert depuis Moodle. | |

## 4. Phase 2 : note d'étape

Repères : retours du tuteur traités le 17/01 ; base de travail et plan d'analyse le 24/01 ; analyses bivariées le 07/02 ; plan de la note le 14/02 ; rédaction le 25/02 ; bouclage le 28/02.

| Tâche | État | Échéance prévue | Qui ? | Durée | Remarques | Échéance réelle |
| --- | --- | --- | --- | --- | --- | --- |
| 2.1 Préparer le suivi 1 et écrire son compte rendu | Pas commencé | 10/01 | Mathis | 1 h | Relit : Kyllian. Fin : décisions notées le jour même. | |
| 2.2 Tableau des retours du tuteur sur la note et suites données | Pas commencé | 17/01 | Mathis | 2 h | Relit : Mehdi. Dépend de 2.1. Fin : chaque retour a un responsable et un statut. | |
| 2.3 Écrire la check-list du livrable 2 d'après « Les attendus de la note d'étape » | Pas commencé | 17/01 | Mehdi | 1 h | Relit : Mathis. Dépend du document obtenu. Fin : section complétée dans `docs/checklists.md`. | |
| 2.4 Base de travail : variables retenues, recodages documentés, score selon la convention du tuteur | Pas commencé | 24/01 | Kyllian | 6 h | Relit : Paulin. Dépend de 2.2 et de la réponse A3. Fin : script relançable, liste des variables à jour. | |
| 2.5 Tableau de qualification : valeurs manquantes, modalités rares, sens des échelles | Pas commencé | 24/01 | Kyllian | 3 h | Relit : Mehdi. Dépend de 2.4. Fin : effectif exploitable connu pour chaque variable. | |
| 2.6 Plan d'analyse bivariée et fiche méthode | Pas commencé | 24/01 | Paulin | 5 h | Relit : Mathis. Dépend de 2.2. Fin : chaque question d'étude a ses croisements, chacun sait expliquer chaque outil. | |
| 2.7 Fonctions communes de figures et de tableaux | Pas commencé | 24/01 | Mehdi | 3 h | Relit : Kyllian. Fin : une figure sort conforme à la check-list sans retouche. | |
| 2.8 Analyses bivariées par bloc : activité physique (Paulin), conditions de vie (Kyllian), bien-être et performances (Mathis), variables de contexte (Mehdi) | Pas commencé | 07/02 | Un membre par bloc | 4 h chacun | Relecture croisée. Dépend de 2.4 à 2.7. Découpage à ajuster après le 12/01. Fin : constats chiffrés, hypothèses séparées des faits. | |
| 2.9 Compléments bibliographiques liés aux premiers résultats | Pas commencé | 07/02 | Mathis | 3 h | Relit : Paulin. Fin : 2 à 3 fiches au gabarit commun. | |
| 2.10 Synthèse d'une page pour le suivi 2 | Pas commencé | 07/02 | Paulin | 3 h | Relit : Kyllian. Dépend de 2.8. Fin : envoyée au tuteur avant le 09/02. | |
| 2.11 Plan et squelette de la note d'étape | Pas commencé | 14/02 | Mehdi | 2 h | Relit : Paulin. Dépend de 2.3 et du cadrage du 09/02. Fin : plan validé au point hebdomadaire. | |
| 2.12 Rédaction : chacun son bloc (2.12a), puis assemblage (2.12b) | Pas commencé | 25/02 | Mehdi | 2 h chacun, plus 4 h d'assemblage | Relit : Mathis. Dépend de 2.11. Blocs rédigés le 21/02. Fin : note rendue en PDF depuis `main`. | |
| 2.13 Relecture croisée, check-list, carnet de bord, dépôt | Pas commencé | 28/02 | Mathis | 2 h | Validation par les quatre membres. Dépend de 2.12. Dépôt le 01/03. Fin : fichier déposé et rouvert. | |

## 5. Phase 3 : rapport V0

Repères : méthode multivariée proposée le 07/03 ; plan du rapport le 21/03 ; analyse multivariée réalisée le 28/03 ; axes lus le 04/04 ; classification le 11/04 ; rédaction complète le 15/04 ; bouclage le 18/04.

| Tâche | État | Échéance prévue | Qui ? | Durée | Remarques | Échéance réelle |
| --- | --- | --- | --- | --- | --- | --- |
| 3.1 Préparer le suivi 3, tableau des retours sur la note d'étape | Pas commencé | 07/03 | Mehdi | 2 h | Relit : Paulin. Fin : chaque retour a un responsable. | |
| 3.2 Choix argumenté de la méthode multivariée et de ses variables, fiche méthode | Pas commencé | 07/03 | Kyllian | 4 h | Relit : Mathis. Dépend des résultats bivariés. Fin : proposition présentée au tuteur le 09/03. | |
| 3.3 Base pour l'analyse multivariée, perte d'effectif chiffrée | Pas commencé | 14/03 | Mathis | 4 h | Relit : Kyllian. Dépend de 3.2 validé. Fin : comparaison avec l'échantillon de départ. | |
| 3.4 Réaliser l'analyse multivariée et ses figures | Pas commencé | 28/03 | Kyllian | 5 h | Relit : Mehdi. Dépend de 3.3. Fin : script relançable, figures conformes. | |
| 3.5 Plan du rapport et squelette Quarto complet | Pas commencé | 21/03 | Paulin | 5 h | Relit : Mehdi. Dépend de 3.1. Fin : structure imposée rendue en PDF, titres qui énoncent un résultat. | |
| 3.6 Rédiger l'introduction et les parties bivariées | Pas commencé | 28/03 | Paulin pour l'introduction, chacun son bloc | 4 h, plus 2 h chacun | Relecture croisée. Dépend de 3.5. Fin : texte dans le squelette. | |
| 3.7 Séance commune de lecture des axes | Pas commencé | 04/04 | Kyllian | 1 h 30 chacun | Tous présents. Dépend de 3.4. Fin : chaque membre explique un axe à l'oral. | |
| 3.8 Synthèse pour le suivi 4 et projet de classification | Pas commencé | 04/04 | Mehdi | 2 h | Relit : Kyllian. Dépend de 3.7. Fin : envoyée au tuteur avant le 06/04. | |
| 3.9 Classification et choix du nombre de classes | Pas commencé | 11/04 | Mathis | 5 h | Relit : Kyllian. Dépend de 3.4 et du cadrage du 06/04. Fin : choix justifié, script relançable. | |
| 3.10 Rédiger la partie multivariée | Pas commencé | 11/04 | Kyllian | 3 h | Relit : Paulin. Dépend de 3.7. Fin : texte dans le squelette. | |
| 3.11 Décrire les classes | Pas commencé | 13/04 | Mehdi | 3 h | Relit : Mathis. Dépend de 3.9. Fin : un profil par classe. | |
| 3.12 Rédiger la typologie (Mathis) et la conclusion avec ses limites (Mehdi) | Pas commencé | 15/04 | Mathis, Mehdi | 3 h et 2 h | Relecture croisée. Dépend de 3.11. Fin : 20 à 25 pages de l'introduction à la conclusion. | |
| 3.13 Bibliographie et annexes méthodologiques, une annexe par membre | Pas commencé | 15/04 | Mehdi | 2 h, plus 1 h 30 chacun | Relit : Paulin. Fin : annexes citées dans le texte, 15 pages au plus. | |
| 3.14 Harmoniser le style, les libellés et les arrondis | Pas commencé | 18/04 | Paulin | 3 h | Relit : Mehdi. Dépend de 3.12. Fin : check-list sans case vide. | |
| 3.15 Relecture croisée, carnet de bord, dépôt | Pas commencé | 18/04 | Mehdi | 2 h | Validation par les quatre membres. Dépôt le 19/04. Fin : fichier déposé et rouvert. | |

## 6. Phase 4 : rapport final et soutenance

Repères : retours sur la V0 traités le 02/05 ; contrôles terminés le 04/05 ; bouclage du rapport le 05/05 ; diaporama et première répétition le 12/05 ; seconde répétition le 18/05.

| Tâche | État | Échéance prévue | Qui ? | Durée | Remarques | Échéance réelle |
| --- | --- | --- | --- | --- | --- | --- |
| 4.1 Préparer le suivi 5, tableau des retours sur la V0 | Pas commencé | 25/04 | Paulin | 3 h | Relit : Kyllian. Fin : chaque retour a un responsable et un statut. | |
| 4.2 Reprendre les analyses demandées | Pas commencé | 02/05 | Mathis | 4 h | Relit : Mehdi. Dépend de 4.1. Fin : scripts et figures à jour. | |
| 4.3 Passer les figures finales à la check-list | Pas commencé | 02/05 | Mathis | 3 h | Relit : Kyllian. Dépend de 4.2. Fin : aucune figure non conforme. | |
| 4.4 Réécrire l'introduction, les transitions et la conclusion | Pas commencé | 02/05 | Kyllian | 5 h | Relit : Paulin. Dépend de 4.1. Fin : résumé, limites et perspectives en conclusion. | |
| 4.5 Vérifier la reproductibilité depuis un clone neuf | Pas commencé | 04/05 | Mehdi | 3 h | Relit : Mathis. Dépend de 4.2. Fin : rendu identique sur un second poste. | |
| 4.6 Contrôler chaque chiffre du texte | Pas commencé | 04/05 | Mehdi | 3 h | Relit : Paulin. Dépend de 4.4. Fin : chaque nombre retrouvé dans une sortie R. | |
| 4.7 Bibliographie et annexes définitives | Pas commencé | 04/05 | Paulin | 2 h | Relit : Mehdi. Fin : format homogène, annexes citées. | |
| 4.8 Infographie de synthèse | Pas commencé | À fixer (question B2) | Mehdi | 4 h | Relit : Kyllian. Dépend des attendus du chargé de TR. | |
| 4.9 Relecture finale à quatre, check-list, dépôt | Pas commencé | 05/05 | Kyllian | 2 h | Validation par les quatre membres. Dépôt le 06/05. Fin : fichier déposé et rouvert. | |
| 4.10 Plan de soutenance et répartition de la parole | Pas commencé | 10/05 | Kyllian | 2 h | Relit : Mathis. Dépend de 4.9. Fin : durée fixée par partie, chacun parle. | |
| 4.11 Diaporama : diapositives de chacun (4.11a), gabarit et assemblage (4.11b) | Pas commencé | 12/05 | Paulin | 2 h, plus 1 h 30 chacun | Relit : Kyllian. Dépend de 4.10. Fin : prêt pour la soutenance blanche. | |
| 4.12 Banque de questions du jury : 5 questions par membre sur les parties des autres (4.12a), compilation et entraînement (4.12b) | Pas commencé | 12/05 | Mathis | 2 h, plus 1 h 30 chacun | Relit : Paulin. Fin : chacun répond sans aide sur chaque analyse. | |
| 4.13 Deux répétitions chronométrées | Pas commencé | 12/05 et 18/05 | Paulin | 2 h chacun | Tous présents. Dépend de 4.11. Fin : 12 minutes tenues deux fois. | |
| 4.14 Bilan final du carnet de bord : contribution de chacun (4.14a), rédaction (4.14b) | Pas commencé | À fixer (question B3) | Paulin | 2 h, plus 30 min chacun | Dépend de `docs/journal-ia.md`. Fin : les quatre rubriques remplies, deux exemples de prompts dont une erreur de l'IA. | |
| 4.15 Figer le dépôt : étiquette de version, README à jour | Pas commencé | 18/05 | Mathis | 1 h | Relit : Mehdi. Fin : un clone du dépôt redonne le rapport rendu. | |

## 7. Charge estimée, en heures

| Membre | Phase 1 | Phase 2 | Phase 3 | Phase 4 | Total |
| --- | --- | --- | --- | --- | --- |
| Kyllian | 13,5 | 15 | 17 | 14,5 | 60 |
| Paulin | 11 | 14 | 17 | 14 | 56 |
| Mehdi | 11 | 16 | 18 | 15,5 | 60,5 |
| Mathis | 11 | 14 | 17 | 15,5 | 57,5 |

S'y ajoutent environ 17 heures de réunions par personne : 22 points hebdomadaires de 30 minutes et 6 créneaux de suivi d'une heure.

Sur l'ensemble du projet, chacun fait de la bibliographie, du code, un bloc d'analyse et de la rédaction, et tient chaque rôle une fois.

## 8. Risques

| Risque | Parade |
| --- | --- |
| Dépôt sans rapport avec le sujet à 15 jours du livrable 1 | Tâches 1.1 à 1.6 en premier, réunion de cadrage le 28/12 au plus tard |
| Base complète ajoutée par erreur à un dépôt public | `.gitignore` en place avant toute copie de données, `git status` relu avant chaque commit |
| Chemins et versions de R différents entre l'école et les postes personnels | Chemins relatifs, `renv`, test sur un poste de l'école à la rentrée |
| Échantillon vidé par la suppression des lignes incomplètes | Valeurs manquantes traitées variable par variable, effectif indiqué sous chaque figure |
| Attendus inconnus : note d'étape, infographie, valeurs plausibles | Questions A envoyées par courriel, questions B posées le 12/01 |
| Contribution déséquilibrée ou membre qui décroche | Un responsable par tâche, point hebdomadaire, tuteur associé tôt |
| Analyses que le groupe ne sait pas expliquer, usage de l'IA non tracé | Journal IA, fiches méthode, séances de lecture commune, banque de questions |
| Rendu non conforme ou panne de dernière minute | Bouclage 48 heures avant, check-list, suppléant pour chaque dépôt |
