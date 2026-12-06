# Laboratoire 1 - Temps, synchronisation et causalité

## Objectifs

Ce laboratoire porte sur la synchronisation d'horloges dans un système
distribué.

Vous devrez :

- implémenter les algorithmes de Cristian et de Berkeley;
- mesurer l'effet de la latence, de la dérive et de l'incertitude sur la
  synchronisation;
- concevoir des tests qui vérifient des propriétés du système distribué;
- diagnostiquer une exécution lorsque certains messages ou nœuds sont retardés
  ou indisponibles;
- relier la synchronisation physique aux limites de raisonnement sur la
  causalité.

## Environnement

Le travail est réalisé dans le dépôt GitHub privé fourni à votre équipe.

Les processus communiquent par TCP avec des messages NDJSON, soit un objet JSON
UTF-8 par ligne.

Votre programme doit utiliser l'horloge simulée fournie par le laboratoire. Il
ne doit pas modifier ni utiliser l'horloge système comme source de temps pour
les algorithmes évalués.

Le contrat technique détaillé se trouve dans votre dépôt, notamment dans :

```text
README.md
QUICK-REFERENCE.md
spec/PROTOCOL.md
spec/EVENTS.md
spec/*.schema.json
```

## Partie A - Cristian

Implémentez un serveur de temps et un client utilisant l'algorithme de
Cristian.

Le client doit effectuer plusieurs observations du serveur. Pour chaque
observation, il calcule notamment :

- le RTT;
- une estimation de l'heure du serveur;
- une incertitude associée à l'observation.

Le client doit ensuite choisir comment sélectionner ou combiner ses
observations afin de corriger son horloge logique.

La solution doit terminer proprement lorsqu'une requête expire.

Les scénarios peuvent notamment inclure :

- un RTT variable;
- une réponse très lente;
- une requête sans réponse;
- un délai asymétrique.

## Partie B - Berkeley

Implémentez une ronde de synchronisation Berkeley.

Un nœud est désigné comme dirigeant. L'élection du dirigeant ne fait pas partie
du laboratoire.

Le dirigeant doit :

1. interroger les autres nœuds;
2. recueillir les horloges disponibles;
3. calculer une référence commune;
4. envoyer une correction relative à chaque nœud;
5. corriger également sa propre horloge.

Votre solution doit notamment traiter :

- une valeur aberrante;
- un nœud temporairement inaccessible;
- un message retardé provenant d'une ancienne ronde.

## Tests

Votre suite de tests doit vérifier plusieurs propriétés distinctes. La qualité
des tests est évaluée selon leur capacité à détecter des erreurs réalistes, et
non selon le nombre de tests ou le pourcentage de lignes exécutées.

Elle devrait notamment couvrir :

- Cristian avec différents délais;
- une expiration de requête;
- la correction effective de l'horloge;
- Berkeley avec plusieurs décalages;
- une valeur aberrante;
- un nœud inaccessible;
- un message provenant d'une ancienne ronde.

Les scénarios publics sont fournis dans le dépôt de votre équipe.

Exemples :

```sh
make test SCENARIO=cristian-basic
make test-all
```

En plus des quatre scénarios `dev/scenarios/`, tous les scénarios paramétrés utilisés par l'évaluation automatisée Classroom 50 sont publics et reproductibles localement avant la remise (paramètre `--seed`). Reportez-vous au [guide général](README.md#tests-de-léquipe-conventions-prises-en-charge-hors-ligne) pour les conventions unitaires exécutées automatiquement dans `tests/`.

## Livrables

Le dépôt GitHub de l'équipe doit contenir :

- le code source;
- des scripts `build.sh` et `run.sh` fonctionnels;
- les tests de l'équipe dans `tests/`;
- `DESIGN.md`, maximum 500 mots.

`DESIGN.md` doit expliquer brièvement :

- la sélection des observations de Cristian;
- la gestion d'une valeur aberrante dans Berkeley;
- le comportement lorsqu'un nœud ne répond pas;
- une propriété importante vérifiée par vos tests;
- pourquoi la synchronisation physique ne suffit pas toujours à établir la
  causalité.

## Évaluation

| Élément | Volet | Poids |
| --- | --- | ---: |
| Protocole et exécution | Automatisé (Classroom 50) | 10 % |
| Cristian (délai équilibré et asymétrique) | Automatisé (Classroom 50) | 20 % |
| Berkeley (convergence nominale) | Automatisé (Classroom 50) | 20 % |
| Robustesse aux perturbations (aberrant, indisponible, ancienne ronde) | Automatisé (Classroom 50) | 15 % |
| Tests de l'équipe | Manuel (TA / preuve CI) | 15 % |
| `DESIGN.md` | Manuel (TA) | 5 % |
| Évaluation dynamique | Démonstration orale individuelle | 15 % |

Les tests écrits par l'équipe (`tests/`) sont exécutés automatiquement hors ligne lors de la remise pour fournir un signal technique au personnel enseignant, mais les 15 % associés demeurent évalués par le TA selon la pertinence des propriétés vérifiées. Moodle demeure le carnet de notes officiel.

## Évaluation dynamique

Pendant la démonstration avec le personnel enseignant, vous devrez démontrer la version remise et analyser un scénario ou une trace proposée sur place.

Il pourra vous être demandé de :

- prédire un résultat ou un ajustement d'horloge;
- expliquer une trace Cristian ou Berkeley (incluant le service d'horloge simulée);
- identifier une erreur ou expliquer un cas en échec lors de l'évaluation automatisée;
- retrouver la logique correspondante dans votre code et dans `DESIGN.md`.

Certaines questions sont évaluées individuellement.

## Remise et démonstration

Les dates et heures officielles sont publiées dans Moodle.

La soumission s'effectue via Classroom 50 (`gh student submit`, qui crée une étiquette `submit/*`) avant l'heure limite officielle. Vous pouvez soumettre plusieurs fois avant l'échéance afin de valider votre code sur l'exécuteur public ; seule la dernière remise effectuée au plus tard à l'heure limite publiée dans Moodle est retenue (les règles de Moodle demeurent la référence administrative).

La période entre la remise et la démonstration est consacrée à la préparation des fiches et à l'examen de vos tests et livrables par le personnel du cours ; elle ne constitue pas une période de correction du code remis.
