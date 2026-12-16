# First REST API project - Spring Boot

A simple REST API for managing products, built with Spring Boot framework as part of Java Programming [CII3SE004CI] course at Vistula University.
Application for create, read, update and delete products. Data is stored in H2 database through Spring Boot Data JPA and API requests is documented with Swagger.

## Installation & run

1. Clone repository.
   ```bash
   git clone https://github.com/igorssubocs/First-Rest-Api-Spring.git
   ```
2. Open project in IntelliJ IDEA.
3. Run project
4. The application starts at `http://localhost:8080`.

Useful addresses:
- Swagger UI: http://localhost:8080/swagger-ui/index.html
- OpenAPI docs: http://localhost:8080/v3/api-docs
- H2 console: http://localhost:8080/console (JDBC URL: `jdbc:h2:mem:testdb`, user: `sa`, no password)

## Tech

- Java
- Spring Boot
- Spring Web
- Spring Data JPA
- H2 DB
- Maven
- Swagger
- Postman

## Project structure

```
src/main/java/pl/edu/vistula/firstrestapispring
├── FirstRestApiSpringApplication.java
├── product
│   ├── api
│   │   ├── ProductController.java
│   │   ├── request
│   │   │   ├── ProductRequest.java
│   │   │   └── UpdateProductRequest.java
│   │   └── response
│   │       └── ProductResponse.java
│   ├── domain
│   │   └── Product.java
│   ├── repository
│   │   └── ProductRepository.java
│   ├── service
│   │   └── ProductService.java
│   └── support
│       ├── ProductExceptionAdvisor.java
│       ├── ProductExceptionSupplier.java
│       ├── ProductMapper.java
│       └── exception
│           └── ProductNotFoundException.java
└── shared
    └── api
        └── response
            └── ErrorMessageResponse.java
```

Request goes through the layers in this order: **Controller > Service > Mapper > Repository > H2 database**, and response goes back the same way. 'ProductExceptionAdvisor' returns '404 Not Found' with an error message, if a product does not exist.

## API endpoints

Base URL: `http://localhost:8080/api/v1/products`

| Method | Endpoint | Description | Response |
|---|---|---|---|
| POST | `/api/v1/products` | Create a product | 201 Created |
| GET | `/api/v1/products/{id}` | Get a product by id | 200 OK / 404 Not Found |
| GET | `/api/v1/products` | Get all products | 200 OK |
| PUT | `/api/v1/products/{id}` | Update a product | 200 OK / 404 Not Found |
| DELETE | `/api/v1/products/{id}` | Delete a product | 204 No Content / 404 Not Found |

Request body:

```json
{
  "name": "Phone"
}
```

Response body:

```json
{
  "id": 1,
  "name": "Phone"
}
```

## Screenshots

### Create a product (POST)
![Create product](screenshots/01-post-create.png)

### Get a product by id (GET)
![Create product](screenshots/02-get-by-id.png)

### Product not found (404)
![Create product](screenshots/03-get-not-found.png)

### Update a product (PUT)
![Create product](screenshots/04-put-update.png)

### Get all products (GET)
![Create product](screenshots/05-get-all.png)

### Delete a product (DELETE)
![Create product](screenshots/06-delete.png)

### Swagger UI
![Create product](screenshots/07-swagger-ui.png)

### H2 Console
![Create product](screenshots/08-h2-console.png)