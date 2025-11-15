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

## Dépannage

Lors de la mise en place, nous avons rencontré et résolu plusieurs problèmes :

### 1. L'initialisation de la base de données est ignorée

- **Symptôme :** Dans les journaux, le message `PostgreSQL Database directory appears to contain a database; Skipping initialization` apparaît. Le script `init.sql.gz` n'est pas exécuté.
- **Cause :** Le conteneur a déjà été démarré une fois et un volume de données (`pgdata`) existe déjà. Pour des raisons de sécurité, l'image PostgreSQL n'écrase jamais une base de données existante.
- **Solution :** Forcer une réinitialisation en supprimant le conteneur et le volume de données (voir les étapes de la section "Comment démarrer").

### 2. Erreurs SQL de type "role does not exist"

- **Symptôme :** Les journaux affichent une erreur telle que `ERROR: role "some_user" does not exist` lors de l'exécution du script `init.sql.gz`.
- **Cause :** Le script SQL tente d'assigner la propriété de tables ou d'objets à des utilisateurs (par exemple, `root` ou `SB48748N`) qui ont été définis dans l'environnement de production d'origine mais qui n'existent pas dans notre environnement Docker. L'utilisateur créé ici est `mon_user`.
- **Solution :** Une correction globale a été appliquée au script `init.sql` pour remplacer toutes les instructions `OWNER TO ...;` par `OWNER TO mon_user;`, assurant que toutes les tables appartiennent à l'utilisateur défini dans `docker-compose.yml`.

### 3. Fichier `init.sql.gz` corrompu

- **Symptôme :** Les journaux affichent l'erreur `gzip: ... not in gzip format`.
- **Cause :** Lors de la modification et de la recompression du fichier `init.sql.gz`, une corruption s'est produite, probablement à cause d'un problème de redirection de flux entre WSL et Windows.
- **Solution :** Le fichier a été corrigé et recompressé en utilisant une méthode robuste s'assurant que toute l'opération se déroule au sein de l'environnement WSL pour garantir l'intégrité du fichier final.

## Vérifier l'état du service

Pour suivre l'état de l'initialisation (qui peut être longue pour un fichier volumineux) ou pour déboguer des problèmes, utilisez la commande suivante pour afficher les journaux en temps réel :

```bash

docker-compose logs -f postgres

```



---



## Python API Server for LLM Integration



En plus de la configuration de la base de données, un serveur API en Python a été créé pour permettre à un Large Language Model (LLM) de requêter la base de données en langage naturel.



### Architecture et Librairies



Le serveur est construit sur une architecture modulaire :



- **FastAPI / MCP (`mcp`)**: Le serveur utilise le framework `FastMCP` (via la librairie `mcp`) pour exposer des "outils" qu'un LLM peut consommer. Nous avons défini un outil principal, `ask_database`.

- **LangChain (`langchain-community`, `langchain-openai`)**: Cette librairie est utilisée pour la tâche complexe de traduction d'une question en langage naturel en une requête SQL sécurisée.

- **Psycopg2 (`psycopg2-binary`)**: Le driver Python standard pour se connecter à la base de données PostgreSQL.

- **Pydantic (`pydantic-settings`)**: Utilisé pour gérer la configuration de manière propre et sécurisée à partir d'un fichier `.env`.



### Comment lancer le serveur API



1.  **Mettre à jour la clé API :**

    Ouvrez le fichier `.env` et remplacez `"VOTRE_CLE_API_OPENAI"` par votre véritable clé API OpenAI.



2.  **Installer les dépendances :**

    Il est fortement recommandé d'utiliser un environnement virtuel.

    ```bash

    # Créez un environnement virtuel (à faire une seule fois)

    python -m venv venv



    # Activez-le (Windows)

    .\venv\Scripts\activate

    # (macOS/Linux: source venv/bin/activate)



    # Installez toutes les librairies nécessaires

    pip install -r requirements.txt

    ```



3.  **Lancer le serveur :**

    ```bash

    uvicorn main:mcp --reload

    ```

    Le serveur sera accessible sur `http://127.0.0.1:8000`. Un LLM peut maintenant être configuré pour utiliser les outils exposés par ce serveur.
