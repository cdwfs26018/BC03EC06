## 1. Vous avez accès à un dépôt Github fluffy-octo-sniffle, à quel endroit pouvez-vous trouver la définition des éventuelles pipeline CI/CD ?

La définition de la pipeline CI/CD se trouve dans le dossier `.github/workflows/` du dépôt GitHub.

Dans ce projet, le fichier concerné est :

`.github/workflows/build.yaml`

## 2. Proposer au format PNG un schéma qui reprend les étapes essentielles du pipeline CI/CD

Le schéma ci-dessous reprend les étapes essentielles du pipeline CI/CD du dépôt `fluffy-octo-sniffle`.

![Etapes essentielles du pipeline CI/CD](./q2-etapes-essentielles.png)

Le fichier source du schéma est disponible à la racine du dossier : `q2-etapes-essentielles.mmd`.

## 3. Pouvez-vous reproduire à l’identique cette pipeline avec Jenkins ? Si non, quelles sont les informations manquantes ?

Non, il n’est pas possible de la reproduire strictement à l’identique avec Jenkins uniquement à partir du dépôt.

Il est possible de reproduire une pipeline équivalente : récupérer le code, installer Python, installer les dépendances, lancer les tests avec couverture, puis envoyer l’analyse vers SonarQube.

Cependant, certaines informations manquent pour une reproduction identique :

* la valeur du secret `SONAR_TOKEN`, car il est stocké dans les secrets GitHub ;
* la version exacte de Python à utiliser, car le workflow utilise `${{ matrix.python }}` mais aucune matrice n’est définie dans le fichier ;
* la configuration exacte de l’environnement GitHub Actions `ubuntu-latest`, qui peut différer d’un agent Jenkins ;
* la configuration complète d’accès à SonarQube / SonarCloud côté Jenkins.

La bonne approche avec Jenkins est donc de créer une pipeline équivalente, mais pas strictement identique.

## 4. Concernant le projet fluffy-octo-sniffle, que pouvez-vous critiquer sur le fichier compose.yaml à la racine du projet ?

Le fichier compose.yaml permet surtout de lancer un environnement SonarQube avec un conteneur sonarqube et un conteneur cli basé sur sonarsource/sonar-scanner-cli. Il sert donc davantage à l’analyse qualité du code qu’à lancer réellement l’application Water.

Plusieurs points peuvent être critiqués.

D’abord, l’image sonarqube:latest est utilisée. Ce n’est pas idéal dans un contexte CI/CD, car le tag latest peut changer avec le temps. Il serait préférable de fixer une version précise pour rendre l’environnement reproductible.

Ensuite, le token SonarQube est écrit directement dans le fichier avec la variable SONAR_TOKEN. C’est une mauvaise pratique de sécurité, car un token ne doit pas être versionné dans un dépôt Git. Il devrait être placé dans un secret, une variable d’environnement externe ou un fichier non versionné.

On peut aussi remarquer que le service SonarQube expose directement le port 9000 sur la machine hôte. Cela peut être acceptable pour un test local, mais ce n’est pas forcément souhaitable dans un environnement plus sécurisé si l’accès n’est pas contrôlé.

Le volume .:/usr/src monte tout le projet dans le conteneur d’analyse. C’est pratique, mais assez large. Il faut faire attention à ne pas monter inutilement des fichiers sensibles ou non nécessaires.

En résumé, le fichier compose.yaml est suffisant pour un usage local simple autour de SonarQube, mais il n’est pas assez propre pour un environnement CI/CD maîtrisé : version non figée, secret en clair, exposition de port, montage large du projet et présence d’un chemin local commenté.

## 5. Si nous devons augmenter le nombre de conteneurs associés au service sonarqube, quel problème allons-nous rencontrer ?

Si on augmente le nombre de conteneurs du service `sonarqube`, le principal problème sera un conflit de port.

Dans le fichier `compose.yaml`, le service `sonarqube` expose le port suivant :

`9000:9000`

Cela signifie que le port `9000` du conteneur est lié au port `9000` de la machine hôte. Or, plusieurs conteneurs ne peuvent pas utiliser le même port hôte en même temps.

Donc, si on essaie de lancer plusieurs conteneurs `sonarqube`, Docker risque de refuser le démarrage des nouveaux conteneurs à cause du port `9000` déjà utilisé.

Pour corriger cela, il faudrait éviter de publier le même port hôte pour chaque conteneur, ou utiliser un reverse proxy / load balancer devant les conteneurs.

## 6. Dans le cas où on vous demande de créer plusieurs stacks compose et que les services doivent communiquer, quelle notion devez-vous utiliser ?

Pour permettre à plusieurs stacks Docker Compose de communiquer entre elles, il faut utiliser un réseau Docker commun, généralement un réseau externe.

Chaque stack Compose peut déclarer ce réseau avec `external: true`, puis rattacher les services concernés à ce réseau. Les conteneurs pourront alors communiquer entre eux via leurs noms de services ou via des alias DNS.

Cette solution évite d’exposer inutilement les services sur la machine hôte et permet une communication propre entre plusieurs environnements Compose.

## 7. Vous souhaitez accéder à une ressource accessible uniquement sur la machine hôte, que devez-vous utiliser ?

Pour accéder depuis un conteneur à une ressource disponible uniquement sur la machine hôte, il faut utiliser le nom DNS spécial `host.docker.internal`.

Sous Linux, il peut être nécessaire de l’ajouter explicitement dans le fichier `compose.yaml` avec `extra_hosts` :

```yaml
extra_hosts:
  - "host.docker.internal:host-gateway"
```

Cela permet au conteneur de joindre la machine hôte sans utiliser directement son adresse IP.

## 8. Si vous souhaitez établir un accès complémentaire suivant un autre alias DNS entre 2 services, que pensez-vous devoir utiliser ?

Pour créer un accès complémentaire avec un autre alias DNS entre deux services, il faut utiliser les **alias réseau Docker Compose**.

Un alias permet à un service d’être joignable avec un autre nom que son nom de service principal, à condition que les deux services soient sur le même réseau Docker.

Exemple :

```yaml
services:
  sonarqube:
    image: sonarqube:latest
    networks:
      cicd:
        aliases:
          - sonar.local

  cli:
    image: sonarsource/sonar-scanner-cli
    networks:
      - cicd

networks:
  cicd:
```

Dans cet exemple, le service `cli` peut joindre SonarQube avec le nom `sonarqube`, mais aussi avec l’alias DNS `sonar.local`.

La notion à utiliser est donc : **les alias de réseau Compose**, via la clé `networks.aliases`.


## 9. Comment remplacer l’injection de valeurs dans une variable d’environnement ?

Pour remplacer l’injection directe d’une valeur dans une variable d’environnement, il faut utiliser un **secret Docker Compose**.

Au lieu d’écrire une valeur sensible directement dans le fichier `compose.yaml`, comme un mot de passe ou un token, on la place dans un fichier secret. Docker monte ensuite ce secret dans le conteneur, généralement dans `/run/secrets/`.

Exemple :

```yaml
services:
  db:
    image: postgres:latest
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/postgres_password
    secrets:
      - postgres_password

secrets:
  postgres_password:
    file: ./secrets/postgres_password.txt
```

Cette solution est plus propre que de mettre directement le mot de passe dans une variable d’environnement, car la valeur sensible n’apparaît pas en clair dans le fichier `compose.yaml`.

## 10. En dépit de toute considération pour la sécurité, comment créer une image basée sur postgres:latest avec le mot de passe mypassword par défaut pour le compte postgres ?

```Dockerfile
FROM postgres:latest
ENV POSTGRES_PASSWORD=mypassword
```

## Travaux pratiques - Etape 9. Fonctionnalités Rundeck et étapes associées

Rundeck est pertinent pour compléter Jenkins sur la partie exploitation. Jenkins est adapté à la construction, aux tests et à la publication d'artefacts, tandis que Rundeck sert plutôt à automatiser des procédures opérationnelles répétables sur des nœuds cibles comme exécution de jobs, déclenchement manuel contrôlé, exécution planifiée, filtrage de nœuds, journalisation des exécutions, gestion d'options d'entrée, stockage de clés et contrôle des droits.

Dans ce projet, plusieurs étapes peuvent être associées à Rundeck.

Premièrement, Rundeck peut prendre en charge le déploiement de l'application Water sur la machine hôte ou sur un groupe de serveurs Linux. L'étape 8, aujourd'hui exécutée par Jenkins, pourrait devenir un job Rundeck nommé `deploy-water`. Ce job recevrait en option le tag de l'image à déployer, par exemple `localhost:5001/water:ci`, puis exécuterait les commandes `docker pull`, `docker rm -f water-app` et `docker run` sur les nœuds ciblés. L'intérêt est de séparer la livraison de l'image, gérée par Jenkins, de l'opération de déploiement, gérée par Rundeck avec des droits, des validations et un historique d'exécution plus orientés exploitation.

Deuxièmement, Rundeck peut gérer le rollback applicatif. On pourrait créer un job `rollback-water` qui prend en paramètre un tag d'image précédent, vérifie sa présence dans le registre local, arrête le conteneur courant et relance Water avec cette version. Cette procédure serait utile en cas d'échec après déploiement ou de régression détectée. Elle serait documentée, réexécutable et traçable dans l'historique Rundeck.

Troisièmement, Rundeck peut exécuter des contrôles post-déploiement. Un job `check-water` pourrait appeler l'URL `/water`, vérifier le code HTTP attendu, consulter les logs du conteneur `water-app`, et remonter une erreur si le service ne répond pas. Ce job pourrait être appelé automatiquement après le déploiement ou lancé manuellement par l'équipe d'exploitation.

Quatrièmement, Rundeck peut automatiser des tâches récurrentes de maintenance. Par exemple, un job planifié pourrait nettoyer les anciennes images Docker locales, vérifier l'espace disque disponible, contrôler que le registre local répond toujours, ou redémarrer proprement un service si un contrôle de santé échoue. Ce type de tâche est moins lié à la CI et relève davantage de l'administration de l'environnement.

Rundeck peut donc intervenir après Jenkins, une fois l'image construite et publiée. Dans une organisation plus complète, Jenkins déclencherait éventuellement un webhook ou un appel API Rundeck après un `push` réussi vers le registre. Rundeck exécuterait ensuite les procédures d'exploitation sur les nœuds autorisés, avec journalisation, contrôle d'accès et paramètres maîtrisés.
