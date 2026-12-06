# LOG736 - Guides des laboratoires

Ce dépôt public contient les guides officiels des laboratoires du cours
**LOG736 - Fondements des systèmes distribués**.

Ces documents présentent les objectifs, les exigences, les livrables et les
critères d'évaluation des laboratoires. Ils sont indépendants d'une session
particulière.

## Laboratoires

| Laboratoire | Guide |
| --- | --- |
| Laboratoire 1 - Temps, synchronisation et causalité | [Consulter le guide](lab1.md) |
| Laboratoire 2 - Consensus et réplication avec Raft | [Consulter le guide](lab2.md) |
| Laboratoire 3 - Réplication, quorums et cohérence éventuelle | [Consulter le guide](lab3.md) |

## Où se trouvent les autres informations?

**Moodle** demeure la référence administrative pour :

- les dates et heures de remise;
- les dates de démonstration;
- les dérogations;
- les notes et la rétroaction.

Le **dépôt GitHub privé de votre équipe** contient :

- le squelette de départ;
- le `Makefile`;
- `build.sh` et `run.sh`;
- les fichiers `spec/` détaillant le contrat technique;
- les scénarios publics de développement;
- les fichiers à compléter comme `DESIGN.md` et, lorsque requis, `PAXOS.md`.

Ce dépôt public ne contient ni solutions de référence, ni scénarios cachés, ni
logique d'évaluation privée.

## Remise GitHub et évaluation automatisée (Classroom 50)

Le cours utilise **Classroom 50** pour la création des dépôts d'équipe, la soumission des travaux et l'exécution des tests automatisés publics.

1. Acceptez le travail d'équipe avec l'extension CLI fournie :
   ```sh
   gh student accept <organisation> <classe> <lab1|lab2|lab3>
   ```
2. Développez et testez localement avec les cibles du `Makefile` ou avec le mode local public (`--seed`) avant de soumettre.
3. Soumettez explicitement la version à évaluer à l'aide de `gh student submit` (qui crée et pousse une étiquette `submit/*`) :
   ```sh
   gh student submit
   ```
4. Chaque étiquette `submit/*` déclenche l'évaluation automatisée publique sur GitHub Actions et publie une *Release* contenant la note partielle automatisée, le détail des scénarios et le statut d'exécution de vos tests unitaires. En cas d'erreur technique d'infrastructure, la soumission est signalée comme évaluation indisponible (et non comme un zéro académique).

Seule la dernière soumission effectuée au plus tard à l'échéance officielle publiée dans **Moodle** est retenue pour la correction (les règles d'échéance et de dérogation de Moodle demeurent la référence administrative). Moodle demeure également l'unique carnet de notes officiel.

La période suivant la remise est utilisée par le personnel enseignant pour vérifier vos tests d'équipe, lire vos livrables (`DESIGN.md`, `PAXOS.md`) et préparer la démonstration ; elle ne constitue pas une période de correction du code remis.

## Tests de l'équipe (conventions prises en charge hors ligne)

Pour permettre au vérificateur automatisé d'exécuter vos tests unitaires dans l'image `toolchain` sans accès réseau (`--network=none`), placez vos tests dans `tests/` selon l'une des conventions suivantes :

- **Python :** `tests/test_*.py` ou `*_test.py` avec `unittest` ou `pytest` sans dépendance externe (`pytest` 9.0.2 est préinstallé dans l'image `toolchain` `v3`).
- **Go :** `*_test.go` avec `go test` sans dépendance externe (`GOPROXY=off`, module ou sources locales).
- **Node.js :** `*.test.{js,mjs,cjs}` ou `*.spec.{js,mjs,cjs}` utilisant le module standard `node:test` (`node --test`). TypeScript, Jest, Mocha et Vitest ne sont pas préinstallés hors ligne.
- **Java :** classes de test autonomes (p. ex. `tests/*Test.java`) définissant `public static void main(String[] args)` et utilisant `assert` ou une exception en cas d'échec (compilées par `javac` et exécutées avec `java -ea`). Maven, Gradle et JUnit ne sont pas préinstallés hors ligne.
- **C / C++ et scripts autonomes :** script shell exécutable sans conteneur dans `tests/*.sh` ou cible littérale `test-unit:` dans le `Makefile` utilisant `gcc`/`g++`.

Les tests d'intégration qui lancent `podman` ou `docker` demeurent exécutés localement avec `make test` / `make test-all` et sont automatiquement exclus de l'étape unitaire isolée.

## Environnement général

Les laboratoires utilisent GitHub et Podman. Le dépôt étudiant est configuré
automatiquement avec les images de cours correspondant à la session.

Pour afficher la configuration active dans votre dépôt étudiant :

```sh
make course-info
```

Les langages pris en charge sont :

- C/C++;
- Go;
- Java;
- Python;
- Node.js.

Le `Makefile` fourni constitue l'interface recommandée pour construire et
tester la soumission.

## Utilisation de l'IA générative

L'utilisation d'outils d'IA générative est permise, mais elle n'est ni
obligatoire ni évaluée en tant que telle. Aucun journal d'utilisation de l'IA
n'est demandé.

Chaque membre de l'équipe demeure responsable du travail remis et doit pouvoir
expliquer les choix de conception, le comportement du système, les traces
observées et le code pendant l'évaluation dynamique.

Les règles habituelles de l'ÉTS concernant l'intégrité académique et
l'attribution des sources demeurent applicables.
