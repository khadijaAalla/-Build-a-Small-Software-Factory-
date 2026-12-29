# -Build-a-Small-Software-Factory-  ## Étape 0 : préparation des outils et du dépôt

**Objectif :** avoir un dépôt prêt, un agent IA configuré et des tests automatiques avant de développer.

Projet réalisé par Khadija Aalla (seule), sous Windows.

### Outils utilisés
| Outil | Version | Rôle |
|---|---|---|
| Java (Temurin) | 21 | Langage de l'application |
| Git | 2.56.1 | Historique du code |
| GitHub CLI (`gh`) | 2.108.0 | Gérer GitHub depuis le terminal |
| Node.js | 24.14.1 | Installer OpenCode et les skills |
| OpenCode | 2.7.0 | Agent IA de développement (modèle DeepSeek V4.1 Flash Free) |

### Étapes réalisées
1. Vérification des outils.
2. Connexion à GitHub (`gh auth login`) et création du dépôt privé `campus-booking`.
3. Installation de 12 skills de Matt Pocock (`npx skills@latest add mattpocock/skills`).
4. Connexion d'un modèle gratuit (`/connect`) et configuration avec `@setup-matt-pocock-skills` : tickets dans GitHub Issues, documents dans `docs/`, un seul contexte.
5. Génération du projet Spring Boot avec start.spring.io (Maven, Java 21, Web, Thymeleaf, JPA, H2, Validation).
6. Ajout par l'agent d'une vérification automatique avec GitHub Actions : elle a réussi.
7. Ajout des règles du projet dans `AGENTS.md` et création du journal.

### Rôle de chaque fichier
| Fichier ou dossier | Rôle |
|---|---|
| `README.md` | Présentation du projet et des étapes |
| `AGENTS.md` | Règles que l'agent lit au début de chaque session |
| `.agents/skills/` | Fiches d'instructions de l'agent |
| `skills-lock.json` | Enregistre les skills installées et leur origine |
| `docs/agents/issue-tracker.md` | Explique à l'agent comment gérer les tickets |
| `docs/agents/domain.md` | Explique à l'agent où lire le vocabulaire et les décisions |
| `docs/log.md` | Journal des sessions, utile pour le rapport |
| `pom.xml` | Dépendances et construction du projet avec Maven |
| `mvnw`, `mvnw.cmd`, `.mvn/` | Lancent Maven sans l'installer (Linux, Windows) |
| `.gitignore` | Fichiers que Git ne doit pas enregistrer |
| `.gitattributes` | Règles de Git, par exemple pour les fins de ligne |
| `BookingApplication.java` | Point de démarrage de l'application |
| `application.properties` | Configuration de l'application |
| `BookingApplicationTests.java` | Vérifie que l'application se charge |
| `.github/workflows/ci.yml` | Lance `./mvnw verify` à chaque envoi et pull request |

### Problèmes rencontrés et solutions
| Problème | Solution |
|---|---|
| `JAVA_HOME` pointait vers Java 17 | Correction vers Java 21 |
| Commande `opencode` non reconnue | Installation avec `npm.cmd install -g @opencode/cli` |
| 39 skills installées au lieu de 12 | Suppression et réinstallation des 12 choisies |
| Fichiers de configuration non créés | Envoi de la confirmation à l'agent |
