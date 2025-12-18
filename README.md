# 🐳 Application de Vote Docker

[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.java.com/)
[![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)

Une application de sondage multi-services et conteneurisée, orchestrée avec Docker Compose, pour voter pour votre outil DevOps préféré.

## ✨ Description

Ce projet est une démonstration d'une application polyglotte en microservices. Elle se compose de :
*   Une application web **Python/Flask** pour la collecte des votes.
*   Une file d'attente **Redis** pour stocker les nouveaux votes.
*   Un worker **Java** qui consomme les votes depuis Redis et les stocke dans une base de données PostgreSQL.
*   Une base de données **PostgreSQL** pour le stockage persistant des votes.
*   Une application web **Node.js/Express** avec WebSockets pour afficher les résultats du vote en temps réel.

## 🏛️ Architecture

L'application est composée de plusieurs services qui communiquent via un réseau :

*   **Frontend / App de vote (`poll`)**: Une application Python Flask qui sert la page de vote. Lorsqu'un utilisateur vote, elle envoie le vote à la file d'attente Redis.
*   **File d'attente (`redis`)**: Une base de données en mémoire qui met en file d'attente les votes entrants.
*   **Processeur (`worker`)**: Une application Java qui récupère en continu les votes de Redis, les traite et les persiste dans la base de données PostgreSQL.
*   **Base de données (`db`)**: Une instance PostgreSQL qui stocke les votes traités de manière permanente.
*   **Backend / App de résultats (`result`)**: Une application Node.js qui récupère les résultats des votes depuis la base de données et les affiche sur une page de résultats en temps réel à l'aide de Socket.IO.

```
[Utilisateur] --visite--> [App Vote (Python)] --envoie vote--> [Queue Redis]
                                                                      ^
                                                                      | (consomme)
                                                              [Worker (Java)] --stocke vote--> [DB PostgreSQL]
                                                                                                    ^
                                                                                                    | (lit)
                                                                                      [App Résultats (Node.js)] <--affiche-- [Utilisateur]
```

## 🚀 Démarrage

### Prérequis

*   [Docker](https://docs.docker.com/get-docker/)
*   [Docker Compose](https://docs.docker.com/compose/install/)

### Installation & Utilisation

1.  **Clonez le dépôt :**
    ```sh
    git clone <votre-url-de-dépôt>
    cd Docker-Voting-App
    ```

2.  **Lancez l'application :**
    ```sh
    docker-compose up --build
    ```

3.  **Accédez aux applications :**
    *   **Application de vote** : Ouvrez votre navigateur et allez sur [http://localhost:5000](http://localhost:5000)
    *   **Application de résultats** : Ouvrez votre navigateur et allez sur [http://localhost:5001](http://localhost:5001)

4.  **Arrêtez l'application :**
    ```sh
    docker-compose down
    ```

## 🛠️ Aperçu des Services

*   `poll`: Application Python Flask sur le port `5000`.
*   `result`: Application Node.js Express sur le port `5001`.
*   `worker`: Application Java (pas de port exposé).
*   `redis`: Serveur Redis sur le port `6379`.
*   `db`: Serveur PostgreSQL sur le port `5432`.
