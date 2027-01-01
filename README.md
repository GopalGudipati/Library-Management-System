# Library Management System

A Java and Spring Boot microservices project for user, book catalog, and borrowing workflows. The repository includes a Eureka discovery server, an API gateway, and separate user, book, and borrow services.

## Architecture

| Service | Local port | Responsibility |
| --- | ---: | --- |
| Discovery server | 8761 | Eureka registry |
| API gateway | 8080 | Routes `/users/**`, `/books/**`, and `/borrows/**` |
| User service | 8081 | User API and PostgreSQL persistence |
| Book service | 8082 | Book catalog and inventory API |
| Borrow service | 8083 | Borrowing API and PostgreSQL persistence |
| PostgreSQL | 5432 | Local databases initialized by `init.sql` |

The gateway routes requests through Eureka. The book service can also run independently for the lightweight Render deployment in `render.yaml`; that deployment is not the full microservices stack.

## Stack

- Java 21, Spring Boot 3.4.1, Spring Cloud 2024.0.0
- Spring Cloud Gateway and Netflix Eureka
- Spring Data JPA and PostgreSQL 16
- Maven, Springdoc OpenAPI, and Actuator

## Run locally

Install Docker Desktop, Java 21, and Maven 3.9 or newer.

Start PostgreSQL from the repository root:

```bash
docker compose up -d postgres
```

Build and run tests:

```bash
mvn clean verify
```

Start each service in a separate terminal from the repository root. Start discovery first, then the gateway and domain services:

```bash
mvn -pl discovery-server spring-boot:run
mvn -pl api-gateway spring-boot:run
mvn -pl user-service spring-boot:run
mvn -pl book-service spring-boot:run
mvn -pl borrow-service spring-boot:run
```

The gateway is at `http://localhost:8080` and Eureka is at `http://localhost:8761`. User, book, and borrow services expose OpenAPI at `/swagger-ui/index.html` on their own ports.

If Maven cannot resolve a module while starting it directly, run `mvn -DskipTests install` once from the root, then start the services.

## Configuration

Database settings are read from the service `application.yml` files. Common variables include `DB_URL`, `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USERNAME`, and `DB_PASSWORD`. Set `EUREKA_CLIENT_ENABLED=false` to run the book service without the registry.

The credentials in the compose file are development defaults. Use private credentials for any shared deployment and never commit production secrets.

## Project layout

```text
api-gateway/       Gateway routes and discovery client
book-service/      Book catalog and inventory
borrow-service/    Borrow workflow
discovery-server/  Eureka registry
user-service/      User service
docker-compose.yml Local PostgreSQL
init.sql           Database initialization
pom.xml            Maven parent and modules
render.yaml        Book-service deployment blueprint
```

## Health and API docs

Services with Actuator expose `/actuator/health`. OpenAPI UI is available for the user, book, and borrow APIs at `/swagger-ui/index.html` on each service port.
