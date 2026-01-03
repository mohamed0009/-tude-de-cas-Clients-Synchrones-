# Étude de Cas : Clients Synchrones - RestTemplate vs Feign vs WebClient

Comparaison des différents clients HTTP synchrones Spring avec intégration Eureka et Consul pour la découverte de services.

## Technologies

- **Spring Boot 3.x**
- **Spring Cloud**
- **Eureka Server**
- **Consul**
- **RestTemplate**
- **OpenFeign**
- **WebClient**

## Architecture

Le projet contient plusieurs microservices :

- **discovery-service** - Serveur Eureka pour la découverte de services
- **service-voiture** - Service de gestion des voitures
- **service-client** - Service de gestion des clients

