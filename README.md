# Configuration Docker pour PostgreSQL avec Restauration de Base de Données

Ce projet met en place un service PostgreSQL à l'aide de Docker Compose. Au premier démarrage, il restaure une base de données à partir d'un fichier de dump SQL compressé (`init.sql.gz`).

## Fichiers

- `docker-compose.yml` : Fichier de configuration pour Docker Compose. Il définit le service `postgres`, configure les variables d'environnement (nom de la base, utilisateur, mot de passe) et monte les volumes nécessaires.
- `init.sql.gz` : Dump SQL compressé contenant la structure et/ou les données de la base de données à restaurer au démarrage.

## Comment démarrer

Pour lancer le service avec une base de données propre et initialisée à partir de `init.sql.gz`, suivez ces étapes :

1.  **Arrêter les services et supprimer les conteneurs existants :**
    ```bash
    docker-compose down
    ```

2.  **Supprimer l'ancien volume de données (IMPORTANT pour forcer la réinitialisation) :**
    ```bash
    docker volume rm postgres_pgdata
    ```

3.  **Démarrer les services en arrière-plan :**
    ```bash
    docker-compose up -d
    ```


## Vérifier l'état du service

Pour suivre l'état de l'initialisation (qui peut être longue pour un fichier volumineux) ou pour déboguer des problèmes, utilisez la commande suivante pour afficher les journaux en temps réel :

```bash

docker-compose logs -f postgres

```



---



