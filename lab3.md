# Laboratoire 3 - Réplication, quorums et cohérence éventuelle

## Objectifs

Vous implémenterez un service de compteur répliqué qui privilégie la
disponibilité pendant certaines pannes réseau et qui converge après le
rétablissement des communications.

Le laboratoire met en pratique :

- les quorums de lecture et d'écriture;
- la cohérence éventuelle;
- le read repair;
- l'anti-entropie;
- les CRDT.

La CRDT imposée est un **PN-Counter**.

L'OR-Set add-wins peut être étudié comme exemple en cours, mais ne constitue pas
une piste d'implémentation alternative pour ce laboratoire.

## Processus et transport

Le même conteneur de soumission est lancé plusieurs fois. Chaque instance
reçoit un fichier JSON indiquant son identifiant, ses pairs et les paramètres
`N`, `R` et `W`.

Exigences générales :

- communication TCP + NDJSON;
- un objet JSON UTF-8 par ligne;
- toutes les communications inter-nœuds passent par le routeur fourni par le
  cours;
- les réponses sont corrélées avec `message_id` et `in_reply_to`;
- chaque nœud peut coordonner une lecture ou une écriture client;
- aucun nombre de nœuds, identifiant, port ou paramètre de quorum ne doit être
  codé en dur.

Consultez notamment :

```text
spec/PROTOCOL.md
spec/CRDT.md
spec/QUORUMS.md
spec/CONFIG.md
spec/EVENTS.md
QUICK-REFERENCE.md
```

## PN-Counter

Chaque réplique conserve deux cartes croissantes `P` et `N`.

Une mise à jour positive augmente uniquement `P[self]`.

Une mise à jour négative augmente uniquement `N[self]`.

La valeur est :

```text
value = sum(P) - sum(N)
```

La fusion est effectuée composante par composante :

```text
merge.P[i] = max(local.P[i], remote.P[i])
merge.N[i] = max(local.N[i], remote.N[i])
```

La fusion doit être :

- commutative;
- associative;
- idempotente.

Un état ancien, dupliqué ou reçu dans un ordre différent ne doit jamais faire
perdre une mise à jour déjà connue.

## Quorums N / R / W

`N` est le nombre de répliques du groupe.

`R` est le nombre d'états requis pour réussir une lecture.

`W` est le nombre d'acquittements requis pour réussir une écriture.

```text
1 <= R <= N
1 <= W <= N
```

Le coordinateur local compte comme une réponse pour `R` et comme un
acquittement pour `W`.

### Écriture

Le coordinateur :

1. applique d'abord `delta` à son composant local;
2. propage son état;
3. retourne `status=ok` seulement après `W` acquittements.

Si `W` n'est pas atteint avant le délai, la réponse est
`status=quorum_unavailable`.

La mutation locale n'est pas annulée. Elle peut être propagée plus tard par
anti-entropie. Un échec signalé au client peut donc représenter un résultat
ambigu.

### Lecture

Le coordinateur :

1. obtient `R` états valides;
2. les fusionne;
3. calcule la valeur de l'état fusionné;
4. retourne la réponse au client.

Si `R` n'est pas atteint avant le délai, la réponse est
`status=quorum_unavailable`.

## Réparation et convergence

Après une lecture réussie, le coordinateur effectue un read repair des
répliques obsolètes.

Chaque réplique exécute périodiquement une synchronisation anti-entropie avec un
pair.

Après guérison d'une partition, toutes les répliques doivent converger même
sans nouvelle lecture ou écriture client.

Les Merkle trees et le stockage durable ne sont pas requis.

## Protocole public

Les types de messages obligatoires incluent :

```text
counter_update
counter_update_response
counter_read
counter_read_response
replica_merge
replica_merge_response
replica_read
replica_read_response
sync_request
sync_response
status_request
status_response
```

Les formats JSON détaillés, la représentation du PN-Counter et les événements
stdout obligatoires se trouvent dans le dossier `spec/` du dépôt étudiant.

## Scénarios publics

Le dépôt étudiant fournit quatre scénarios d'intégration :

- `quorum-basic` : `N=3`, `R=2`, `W=2`, plusieurs mises à jour et une lecture;
- `partition-dual-write` : `N=5`, `R=2`, `W=2`, partition `3|2`, écritures des
  deux côtés puis convergence;
- `anti-entropy-heal` : une réplique manque plusieurs mises à jour puis se
  rattrape sans nouveau trafic client;
- `quorum-unavailable` : `N=5`, `W=3`, une partition minoritaire ne peut pas
  annoncer une écriture comme réussie.

Exemples :

```sh
make test SCENARIO=quorum-basic
make test-all
```

La batterie d'évaluation automatisée Classroom 50 (incluant états dupliqués ou anciens, read repair et reconvergence par anti-entropie) repose sur des scénarios publics paramétrés par `--seed` que vous pouvez reproduire localement avant de remettre votre travail. Reportez-vous au [guide général](README.md#tests-de-léquipe-conventions-prises-en-charge-hors-ligne) pour les conventions de tests unitaires dans `tests/`.

## Livrables

Le dépôt GitHub de l'équipe doit contenir :

- le code source;
- des scripts `build.sh` et `run.sh` fonctionnels;
- les tests de l'équipe dans `tests/`;
- `DESIGN.md`, maximum 500 mots.

## DESIGN.md

Le document doit expliquer brièvement :

- le rôle de `N`, `R` et `W`;
- le comportement lorsque `W` n'est pas atteint;
- pourquoi deux partitions peuvent diverger tout en restant disponibles;
- pourquoi la fusion du PN-Counter converge sous réordonnancement et
  duplication;
- pourquoi l'anti-entropie doit fonctionner sans trafic client;
- l'effet de `R + W > N` sur l'intersection des quorums;
- une garantie de cohérence que votre système ne fournit pas.

## Évaluation

| Élément | Volet | Poids |
| --- | --- | ---: |
| Lectures et écritures par quorum | Automatisé (Classroom 50) | 20 % |
| Correction du PN-Counter | Automatisé (Classroom 50) | 20 % |
| Anti-entropie et convergence | Automatisé (Classroom 50) | 15 % |
| Partitions, disponibilité et récupération | Automatisé (Classroom 50) | 15 % |
| Protocole et environnement d'exécution | Automatisé (Classroom 50) | 5 % |
| Tests de l'équipe | Manuel (TA / preuve CI) | 5 % |
| `DESIGN.md` | Manuel (TA) | 5 % |
| Évaluation dynamique individuelle | Démonstration orale individuelle | 15 % |

Les tests écrits par l'équipe (`tests/`) sont exécutés automatiquement hors ligne lors de la remise comme signal vérifié pour le TA ; les 5 % associés restent évalués selon la qualité des propriétés vérifiées. Moodle demeure le carnet de notes officiel.

## Évaluation dynamique

Pendant la démonstration avec le personnel enseignant, un scénario ou une trace proposée sur place peut présenter :

- une partition;
- des valeurs `N`, `R` et `W`;
- des états PN-Counter divergents;
- une trace d'anti-entropie ou de read repair.

Vous devrez pouvoir :

- prévoir les réponses possibles;
- fusionner des états manuellement;
- expliquer la convergence;
- identifier une erreur de protocole ou de quorum dans votre code ou dans `DESIGN.md`.

## Remise et démonstration

Les dates et heures officielles sont publiées dans Moodle.

La soumission s'effectue via Classroom 50 (`gh student submit`, qui crée une étiquette `submit/*`) avant l'heure limite officielle. Vous pouvez soumettre plusieurs fois avant l'échéance afin de valider votre code sur l'exécuteur public ; seule la dernière remise effectuée au plus tard à l'heure limite publiée dans Moodle est retenue (les règles de Moodle demeurent la référence administrative).

La période entre la remise et la démonstration est consacrée à la préparation des fiches et à l'examen de vos tests et livrables par le personnel du cours ; elle ne constitue pas une période de correction du code remis.
