# Spring Data REST Demo

Petit projet d'exemple montrant l'utilisation de Spring Boot avec Spring Data JPA et Spring Data REST.

## Description

Ce projet expose une API REST pour gérer des entités `Client` et `Compte`. Il utilise une base de données en mémoire H2 pour faciliter le développement et les tests.

**Fonctionnalités clés :**
- **SDR (Spring Data REST)** : Exposition automatique des repositories JPA.
- **Projections** : Vues spécifiques des données (ex: `clientDetails`).
- **Configuration** : Exposition explicite des IDs pour l'entité `Compte`.
- **Initialisation** : Données de test générées au démarrage (via `CommandLineRunner`).

## Technologies

- **Java 17**
- **Spring Boot 3.x**
- **Spring Data JPA**
- **Spring Data REST**
- **H2 Database**
- **Lombok**

## Prérequis

- JDK 17 installé
- Maven (ou utiliser le wrapper `mvnw` fourni)

## Installation et Démarrage

1. **Cloner le projet** :
   ```bash
   git clone <url-du-repo>
   cd Spring_Data_REST
   ```

2. **Compiler le projet** :
   ```cmd
   mvn clean package -DskipTests
   ```

3. **Lancer l'application** :
   ```cmd
   mvn spring-boot:run
   ```
   Ou via le jar généré :
   ```cmd
   java -jar target/SpringDataREST-0.0.1-SNAPSHOT.jar
   ```

L'API sera accessible à l'adresse : `http://localhost:8080`

## Utilisation de l'API

L'interface HAL Explorer (si activée) ou un simple navigateur peut être utilisé pour explorer l'API.

### Points de terminaison principaux

- **Clients** : `GET /clients`
- **Comptes** : `GET /comptes`

### Exemples de requêtes

**Récupérer tous les clients :**
```http
GET http://localhost:8080/clients
```

**Récupérer un client avec la projection `clientDetails` :**
Cette projection limite les champs retournés (ex: Nom et Email uniquement).
```http
GET http://localhost:8080/clients/1?projection=clientDetails
```

**Note sur les IDs** : 
La configuration expose les IDs pour l'entité `Compte`, ce qui permet de les voir directement dans le corps des réponses JSON.

## Données Initiales

Au démarrage, l'application initialise :
- 2 Clients : "Amal" et "Ali".
- Des comptes associés (Epargne/Courant) avec des soldes aléatoires.

## Problèmes Courants (Troubleshooting)

### Erreur `MalformedInputException` lors du build

Si vous rencontrez une erreur de type `MalformedInputException: Input length = 1` lors de la phase `resources`, cela est généralement dû à un problème d'encodage avec le filtrage Maven.

**Solutions appliquées dans ce projet :**
- Le `pom.xml` configure le plugin `maven-resources-plugin` pour utiliser `UTF-8`.
- Le filtrage est désactivé pour éviter la corruption des fichiers binaires ou mal encodés.

**Si le problème persiste :**
1. Vérifiez que `src/main/resources/application.properties` est bien encodé en UTF-8.
2. Ouvrez le fichier dans votre IDE et réenregistrez-le avec l'encodage UTF-8.

## Tests

Pour exécuter les tests unitaires :
```cmd
mvn test
```
