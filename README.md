# Architecture Microservices avec Spring Boot, Docker et Consul (TP-25)

Ce projet illustre la mise en œuvre d'une architecture microservices moderne en utilisant **Spring Boot**, la conteneurisation avec **Docker** et la découverte de services via **HashiCorp Consul**.

## 🚀 Vue d'ensemble

Le système est décomposé en trois microservices autonomes qui collaborent pour fournir une solution complète :

*   **Client Service** : Gestion des données clients.
*   **Voiture Service** : Gestion du parc automobile.
*   **Gateway Service** : Point d'entrée unique (API Gateway) utilisant Spring Cloud Gateway pour le routage et la sécurité.

## 🛠️ Stack Technique

*   **Framework** : Spring Boot 3.x
*   **Service Discovery** : HashiCorp Consul
*   **Passerelle** : Spring Cloud Gateway
*   **Conteneurisation** : Docker & Docker Compose
*   **Build Tool** : Maven
*   **Langage** : Java 17+

## 🏗️ Architecture du Projet

Le projet utilise **Consul** comme registre de services. Chaque microservice s'enregistre dynamiquement, permettant au Gateway de router les requêtes sans connaître les adresses IP statiques des services.

```text
tp25/
├── clientService/      # Microservice de gestion des clients
├── voitureService/     # Microservice de gestion des véhicules
├── gatewayService/     # Passerelle API (Routage)
└── docker-compose.yml  # Fichier d'orchestration Docker
```

## 🚀 Guide de Démarrage

### 1. Compilation des Microservices
Exécutez la commande suivante dans chaque répertoire de service (`clientService`, `voitureService`, `gatewayService`) :
```bash
mvn clean package -DskipTests
```

### 2. Construction des Images Docker
```bash
docker build -t clientservice ./clientService
docker build -t voitureservice ./voitureService
docker build -t gatewayservice ./gatewayService
```

### 3. Lancement de l'Infrastructure
Utilisez Docker Compose pour démarrer Consul et tous les microservices :
```bash
docker-compose up -d
```

## 🌐 Accès aux Services

*   **Consul Dashboard** : [http://localhost:8500](http://localhost:8500) (Visualisation des services enregistrés)
*   **API Gateway** : [http://localhost:8888](http://localhost:8888)
*   **Client Service** (via Gateway) : `http://localhost:8888/clients`
*   **Voiture Service** (via Gateway) : `http://localhost:8888/voitures`

## 📝 Instructions de Développement
1. S'assurer que Consul est opérationnel avant de démarrer les services.
2. Vérifier les configurations dans `application.properties` ou `application.yml` pour l'enregistrement Consul.
3. Les Dockerfiles utilisent des images de base légères (JRE Alpine) pour optimiser la taille des conteneurs.

---
*Projet réalisé dans le cadre du TP-25 - Mastère spécialisé / Cycle Ingénieur.*
