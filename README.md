# Qualité des données de consommation énergétique avec Apache Hop

Projet du cours **Qualité des données** (Prof. Zoubida Kedad), Master 2 DataScale, Université de Versailles Saint-Quentin-en-Yvelines (UVSQ), 2026-2027.

**Membres du groupe :** Ahmed Iacob Essallami Mana, HUANG Yanmo, NDIAYE Ngoné, NDIAYE Mouhamadou Lamine

> Les données sont **fictives** : elles ont été fournies dans le cadre du cours pour l'exercice et ne concernent aucune personne réelle.

## Objectif

Le projet part de quatre sources, soit six tables : S1 Paris et S2 Evry (pour chaque ville, une table Population et une table Consommation), S3 CSP (salaires par catégorie socioprofessionnelle) et S4 IRIS (rattachement des rues aux IRIS). Le projet :

1. calcule trois tables cibles : consommation moyenne annuelle par IRIS à Paris, par IRIS à Evry, et par CSP ;
2. **mesure** la qualité des sources et des tables cibles avec 5 facteurs et 2 contrôles complémentaires, soit 48 mesures ;
3. **améliore** les données (une copie corrigée par table, les sources restent intactes) ;
4. **mesure à nouveau** avec les mêmes règles, pour comparer avant et après.

Tout le traitement s'exécute dans Apache Hop (pipelines et workflows), sans script externe.

## Résultats

| | Avant amélioration | Après amélioration |
|---|---|---|
| Mesures sous 1 (sur 48) | 22 | 6 |
| Mesures à 0 | 12 | 0 |

Les 6 mesures restées sous 1 correspondent à des défauts qu'on ne peut pas corriger sans inventer d'information (adresses absentes, numéro 2bis sans relevé propre, CSP absentes de S3, rue VOLTAIRE absente du référentiel IRIS, doublons potentiels non confirmés).

Le détail des 48 mesures, avant et après, est dans `data/audit/comparaison_detaillee.csv`.

## Facteurs de qualité mesurés

Chaque mesure donne un score entre 0 et 1 (1 = aucun défaut). Une mesure applique la métrique d'un facteur ou d'un contrôle à une colonne précise, notée `Table.Colonne`, avec un identifiant de M01 à M48.

| Facteur | Ce qui est vérifié | Score | Mesures |
|---|---|---|---|
| Complétude | la valeur est présente | lignes remplies / total des lignes | M01 à M14 |
| Conformité | bon format ou bon domaine | valeurs au bon format / valeurs remplies | M15 à M25 |
| Unicité | une clé n'apparaît qu'une fois ; M32 signale en plus les personnes semblables entre Paris et Evry, sans rien supprimer | clés différentes / total des lignes | M26 à M32 |
| Cohérence | règle entre colonnes d'une ligne | lignes qui respectent la règle / lignes remplies | M33 à M35 |
| Homogénéité | Paris et Evry à la même échelle et la même granularité | M36 : 1 si médiane Paris / médiane Evry est entre 0,1 et 10, sinon 0 ; M37 : 1 si la part d'adresses avec code postal est la même dans les deux villes, sinon 0 | M36, M37 |

Deux **contrôles complémentaires** s'ajoutent. Les facteurs testent chaque table séparément ; ces contrôles repèrent ce qu'ils ne voient pas : une valeur remplie et bien formatée mais irréaliste, une jointure qui échoue entre deux tables, une table cible incomplète.

| Contrôle | Ce qui est vérifié | Score | Mesures |
|---|---|---|---|
| Plausibilité (pipeline `Evaluation_Exactitude`) | la valeur est dans un intervalle réaliste : [1 ; 50] kWh/jour pour les relevés, [365 ; 18 250] kWh/an pour les moyennes des cibles | valeurs dans l'intervalle / valeurs testées | M38, M39, M48 |
| Données calculées : jointures | chaque ligne trouve sa correspondance (relevé → IRIS, personne → relevé, personne → CSP) | lignes reliées / lignes testées | M40 à M44 |
| Données calculées : couverture | chaque table cible contient tous les IRIS de la ville et toutes les CSP de S3 | IRIS ou CSP présents / IRIS ou CSP attendus | M45 à M47 |

## Principales corrections

| Défaut | Correction |
|---|---|
| Consommations de Paris environ 1 000 fois plus élevées qu'à Evry | hypothèse d'une unité en Wh, conversion en kWh (facteur 0,001) |
| Noms de rue d'Evry avec le type de voie, jointure IRIS impossible | suppression du type de voie, noms en majuscules sans accents |
| Codes postaux mal formés (750050 à Paris ; 9100000, 910000, 91000a à Evry) | correction au format attendu (750050 devient 75005) |
| CSP de Paris en libellés au lieu de codes | remplacement de chaque libellé par son code de S3 |
| Rue BROCA rattachée à deux IRIS | rattachement selon le référentiel IRIS et le code postal (Val de Grace 1) |
| Valeur de 548 kWh/jour à Evry | isolée par la règle IQR (borne 41,41) et tracée dans un journal |
| 5 consommations vides, 1 salaire moyen vide | valeurs estimées, signalées comme estimées |
| 6 paires de personnes semblables entre Paris et Evry | listées pour vérification, **aucune suppression** sans preuve |

Chaque correction est tracée dans `data/ameliore/journaux/`.

## Organisation du dépôt

```
data-quality-energy-apache-hop/
├── project-config.json          configuration du projet Hop
├── metadata/                    configurations d'exécution "local"
├── workflows/
│   ├── projet_complet.hwf       évaluation avant, amélioration, évaluation après
│   ├── evaluation.hwf           lance les 7 workflows d'évaluation
│   ├── amelioration.hwf         lance les 6 pipelines d'amélioration et la recherche de doublons
│   └── facteurs/                un workflow par facteur et par contrôle (7 : wf_completude.hwf, ...)
├── pipelines/
│   ├── calcul/                  calcul des 3 tables cibles
│   ├── evaluation/              un pipeline par facteur et par contrôle (7 : Evaluation_*.hpl)
│   └── amelioration/            un pipeline par table + Verifier_Doublons_Potentiels.hpl
└── data/
    ├── sources/                 données brutes (Données.ods et 6 CSV), jamais modifiées
    ├── reference/               référentiels IRIS et libellés CSP
    ├── ameliore/                copies corrigées et journaux des corrections
    ├── cibles/avant, apres      tables cibles calculées avant et après amélioration
    └── audit/avant, apres       scores des 48 mesures ; historique.csv garde toutes les exécutions
```

Les dossiers `_version_initiale*` conservent les premières versions des pipelines, à titre d'historique.

## Exécuter le projet

Prérequis : Apache Hop.

1. Cloner le dépôt.
2. Enregistrer le dossier comme projet Hop, depuis l'interface (bouton projet de la barre du bas) ou en ligne de commande :
   ```bash
   ./hop-conf.sh --project-create --project projet_qd --project-home /chemin/vers/data-quality-energy-apache-hop
   ```
3. Sélectionner le projet et la configuration d'exécution `local`.
4. Ouvrir `workflows/projet_complet.hwf` et le lancer.

Les chemins utilisent `${PROJECT_HOME}` : il suffit de garder l'organisation des dossiers.

### Paramètres

| Paramètre | Rôle | Valeurs |
|---|---|---|
| `PHASE` | étiquette de l'évaluation | `avant` ou `apres` |
| `DOSSIER` | données évaluées | `sources` ou `ameliore` |
| `PARIS_UNIT_FACTOR` | conversion des consommations de Paris | `0.001` |
| `SEUIL_CONSO_MAX` | borne haute IQR pour Evry | `41.4057534375` (à recalculer si les données changent) |

Les mêmes pipelines d'évaluation tournent avant et après : seuls `PHASE` et `DOSSIER` changent, ce qui rend la comparaison valable.

## Historique des mesures

`data/audit/historique.csv` est écrit en ajout : chaque exécution ajoute ses lignes sans effacer les précédentes. Chaque ligne garde l'identifiant du lancement, l'identifiant de l'exécution, la date (UTC), le pipeline, la phase et le score. Les fichiers `data/audit/avant` et `data/audit/apres` gardent le dernier résultat de chaque phase.

Ce stockage en CSV conserve les informations du métamodèle proposé dans le rapport (Métrique, Exécution, Résultat) ; leur séparation en trois tables relationnelles serait une évolution. Ne pas lancer deux évaluations en même temps sur le même historique.

## Limites

- L'unité de Paris (Wh) est une hypothèse déduite de la comparaison avec Evry, pas une information du fichier.
- Les intervalles de plausibilité sont des ordres de grandeur de travail, pas des normes physiques.
- Les 6 paires de personnes semblables entre Paris et Evry ne sont pas confirmées (homonymes possibles).
- 4 adresses d'Evry, 2 CSP absentes de S3 (Etudiant, Retraitée) et la rue VOLTAIRE absente du référentiel IRIS restent sans correction, faute d'information.
