# OurChemist

OurChemist is a Spring Boot REST API for managing a pharmacy or chemist
inventory. It supports chemist registration and login, drug stock and batch
management, dispensing logged-in-user sales, and dispensing history.

The application uses MongoDB for persistence and exposes a JSON API on port
`8081` by default.

## Features

- Register and authenticate chemists
- Track each user's login state
- Add drugs and purchase batches
- Update and delete drug records
- List all drugs or search by name, generic name, or brand
- Dispense drugs to customers
- Reduce stock at both the drug and batch level
- Record dispensing transactions and view their history
- Return consistent success/error payloads through a global exception handler
- Allow CORS requests from common local frontend origins

## Technology Stack

- Java 21
- Spring Boot 3.3.0
- Spring Web
- Spring Data MongoDB
- MongoDB
- Lombok
- Maven
- JUnit 5 / Spring Boot Test

## Project Structure

```text
OurChemist/
├── pom.xml
├── resources/
│   └── application.properties
├── src/
│   └── ng/ourChemo/
│       ├── Main.java
│       ├── config/
│       ├── controllers/
│       ├── data/
│       │   ├── models/
│       │   └── repositories/
│       ├── dtos/
│       │   ├── requests/
│       │   └── responses/
│       ├── exceptions/
│       ├── services/
│       └── utils/
└── test/
    └── ng/ourChemo/services/
```

## Prerequisites

- JDK 21
- Maven 3.8 or newer
- MongoDB running locally or a MongoDB connection URI

Verify the Java and Maven installations:

```bash
java -version
mvn -version
```

## MongoDB Setup

The default configuration in `resources/application.properties` uses:

```properties
spring.data.mongodb.uri=mongodb://localhost:27017/test
spring.application.name=ourChemo
server.port=8081
```

Start a local MongoDB instance, for example:

```bash
mongod
```

The application expects MongoDB to be available before it starts. It will
create the required collections automatically as data is saved.

To use another MongoDB URI, override the Spring property at startup:

```bash
mvn spring-boot:run -Dspring-boot.run.arguments="--spring.data.mongodb.uri=mongodb://localhost:27017/your_database"
```

## Run the Application

From the project root:

```bash
mvn spring-boot:run
```

The API is available at:

```text
http://localhost:8081
```

You can also build and run the packaged application:

```bash
mvn clean package
java -jar target/ourChemo-1.0.0.jar
```

## API Overview

Every controller response is wrapped by `ApiResponse`:

```json
{
  "successful": true,
  "data": {}
}
```

Error responses also use `ApiResponse` with `successful` set to `false`.

### Authentication

#### Register a chemist

```http
POST /auth/register
Content-Type: application/json
```

```json
{
  "username": "chemist1",
  "password": "replace-with-a-secure-password",
  "fullName": "Jane Doe"
}
```

Usernames are stored and looked up in lowercase.

#### Log in

```http
POST /auth/login
Content-Type: application/json
```

```json
{
  "username": "chemist1",
  "password": "replace-with-a-secure-password"
}
```

Login success is represented by the persisted `loggedIn` state on the user.
Dispensing requires the user's state to be logged in.

#### Log out

```http
POST /auth/logout
Content-Type: application/json
```

```json
{
  "username": "chemist1"
}
```

### Drug Inventory

#### Get all drugs

```http
GET /drugs/all
```

Drugs are returned alphabetically by name.

#### Search drugs

```http
GET /drugs/search?word=para
```

The search is case-insensitive and checks the drug name, generic name, and
brand.

#### Add a drug or purchase batch

```http
POST /drugs/add
Content-Type: application/json
```

```json
{
  "name": "Paracetamol",
  "genericName": "Acetaminophen",
  "strength": "500mg",
  "dosageForm": "Tablet",
  "brand": "Emzor",
  "unitPrice": 500,
  "costPrice": 400,
  "purchaseQuantity": 100,
  "expiryDate": "2027-12-31"
}
```

- `name`, `brand`, and a positive `unitPrice` are required.
- Adding the same name and brand creates or updates that drug record.
- A positive `purchaseQuantity` creates a batch and increases total stock.
- If `expiryDate` is omitted, it defaults to one month from the purchase date.

#### Update a drug

```http
PUT /drugs/update
Content-Type: application/json
```

```json
{
  "name": "Paracetamol",
  "brand": "YabaMade",
  "price": 800
}
```

The drug is identified by name. Only non-empty brand values and positive prices
are applied.

#### Delete a drug

```http
DELETE /drugs/delete
Content-Type: application/json
```

```json
{
  "name": "Paracetamol"
}
```

Deleting a drug also removes its associated batches.

#### Dispense drugs

```http
POST /drugs/dispense
Content-Type: application/json
```

```json
{
  "username": "chemist1",
  "items": [
    {
      "batchId": null,
      "drugName": "Paracetamol",
      "quantity": 2
    }
  ]
}
```

The user must exist and be logged in. `batchId` is optional. When omitted, the
service checks batches for enough remaining quantity. For each item, the
service:

1. Finds the drug by name.
2. Checks available total and batch quantity.
3. Decrements batch and total stock.
4. Calculates the item total using the drug's current unit price.
5. Saves a dispensing record with the username and timestamp.

#### View dispensing history

```http
GET /drugs/history
```

Records are sorted from newest to oldest.

## HTTP Status Codes

| Status | Meaning |
| --- | --- |
| `200 OK` | Request completed successfully |
| `400 Bad Request` | Invalid or incomplete request, or insufficient stock |
| `404 Not Found` | Drug or medicine was not found |
| `409 Conflict` | Duplicate username |
| `500 Internal Server Error` | Unexpected server-side failure |

The `DELETE /drugs/delete` request is also wrapped in a `200 OK` response for
successful deletion.

## CORS

CORS is enabled for:

- `http://localhost:5173`
- `http://localhost:3000`

The allowed methods are `GET`, `POST`, `PUT`, `DELETE`, and `OPTIONS`.

## Testing

Run the test suite:

```bash
mvn test
```

Tests use the configured MongoDB database and integration tests may modify or
delete test collections. Do not point the test configuration at production
MongoDB data.

## Data Collections

MongoDB collections used by the application:

| Collection | Purpose |
| --- | --- |
| `users` | Chemist accounts and login state |
| `drugs` | Drug inventory records |
| `batches` | Purchase batches and remaining quantities |
| `dispensed_drugs` | Dispensing transactions and history |

## Security and Production Notes

This project currently provides application-level login state but does not
implement password hashing, JWT/session tokens, endpoint authorization, or
role-based access control. Before production use:

- Hash passwords with a suitable password encoder
- Add authentication and authorization middleware
- Use HTTPS
- Do not expose MongoDB without authentication
- Add request and model validation
- Replace test/development credentials and data
- Externalize secrets and environment-specific configuration
