# Product Catalog Service

Product Catalog is the ecommerce platform's catalog microservice. It is a Java 17 and Spring Boot application in a system split across five independently maintained repositories.

## Platform services

| Service | Responsibility | Repository |
| --- | --- | --- |
| **Product Catalog** (this repository) | Product and category data, search, and imports | [ProductCatalogService_Aug26](https://github.com/KunalKurve/ProductCatalogService_Aug26) |
| User Auth | User registration, authentication, and session/token handling | [UserAuthService_Aug26](https://github.com/KunalKurve/UserAuthService_Aug26) |
| Notification | Kafka-driven welcome email notifications | [NotificationService_Aug26](https://github.com/KunalKurve/NotificationService_Aug26) |
| Payment | Payment initiation and payment-provider integrations | [PaymentService_Aug26](https://github.com/KunalKurve/PaymentService_Aug26) |
| Service Discovery | Eureka registry for service registration and discovery | [ServiceDiscovery_Aug26](https://github.com/KunalKurve/ServiceDiscovery_Aug26) |

These are separate repositories; this repository does not provide a top-level launcher or deployment orchestrator.

## Application overview

The application exposes REST APIs for reading and modifying products, searching the catalog, and importing product and category data from CSV. A product contains a name, description, price, quantity, image URL, category, and visibility scope; categories group products. API DTOs map between the service's product model and client/provider representations.

The code currently has two product-service implementations:

- **Fake Store-backed API:** `ProductController` explicitly injects `FakeStoreProductService`. Its product list and CRUD operations call the external Fake Store API. Product-by-ID lookups use Redis as a cache, and responses are mapped into the application's product model.
- **Storage-backed service:** `StorageProductService` uses Spring Data JPA repositories for MySQL and the OpenSearch product repository. Its create path saves the product in MySQL and indexes it in OpenSearch. It also contains a private-product role-check path that calls User Auth through Eureka.

The search API reads from OpenSearch, and CSV imports write through the JPA repositories. Those paths are separate from the Fake Store-backed product controller. The `ProductController` is explicitly wired to the Fake Store service, so the role-check implementation in `StorageProductService` is not used by that controller's `/products/{productId}/users/{userId}` route.

## REST API

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/products` | List products from the configured Fake Store provider |
| `GET` | `/products/{id}` | Fetch a product; the Fake Store-backed implementation checks Redis before requesting the provider |
| `GET` | `/products/{productId}/users/{userId}` | User-aware product lookup route |
| `POST` | `/products` | Create a product through the Fake Store provider |
| `PUT` | `/products/{id}` | Replace a product through the Fake Store provider |
| `PATCH` | `/products/{id}` | Partially update a product through the Fake Store provider |
| `DELETE` | `/products/{id}` | Delete a product through the Fake Store provider |
| `POST` | `/search` | Paginated product-name search using OpenSearch |
| `POST` | `/search/sort` | Paginated, case-insensitive product-name search with requested sort fields |
| `POST` | `/products/import` | Import products from a multipart CSV file |
| `POST` | `/categories/import` | Import categories from a multipart CSV file |

Both search endpoints accept a JSON `SearchRequestDto` with `query`, `pageSize`, and `pageNumber`; `/search/sort` also accepts `sortParams`. The default `/search` ordering is price descending, then ID ascending.

CSV import endpoints expect the uploaded file in the multipart field named `file`. Product CSV headers are `id`, `name`, `description`, `price`, `quantity`, `imageUrl`, `scope`, and `categoryId`; category CSV headers are `id`, `name`, and `description`. Imports process records in batches and report imported/failed counts with row-level errors.

## Technology and dependencies

- Java 17 and Spring Boot
- Spring Web and Spring Data JPA
- MySQL for relational product/category persistence
- OpenSearch for product search/indexing
- Redis for caching Fake Store product lookups
- Spring Cloud Netflix Eureka client for service discovery
- Apache Commons CSV for bulk imports

## Requirements and configuration

Install Java 17 and configure the backing services required for the code paths you run. Review [`application.properties`](src/main/resources/application.properties) for application and service settings. Keep provider credentials and other secrets outside committed source files.

## Run and test

From the repository root:

```bash
./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd spring-boot:run`. Run the test suite with:

```bash
./mvnw test
```

## Related services

- [User Auth](https://github.com/KunalKurve/UserAuthService_Aug26)
- [Notification](https://github.com/KunalKurve/NotificationService_Aug26)
- [Payment](https://github.com/KunalKurve/PaymentService_Aug26)
- [Service Discovery](https://github.com/KunalKurve/ServiceDiscovery_Aug26)
