# E-commerce API Testing – Postman

## Project Overview

This project demonstrates manual REST API testing of e-commerce functionalities using **Postman** and the **DummyJSON public API**.

The objective of this project is to validate API functionality, response status codes, response data, authentication, and request-response behavior through positive and negative test scenarios.

The project includes a Postman collection with request-level test scripts and environment variables for handling authentication and request chaining.

## Tools & Technologies

- Postman
- DummyJSON REST API
- JavaScript – Postman test scripts
- GitHub

## API Under Test

DummyJSON provides a public mock REST API for practicing API testing.

Base URL: https://dummyjson.com

## Modules Covered

### Authentication
- Login with valid credentials
- Validate successful authentication response
- Verify access token is returned

### User Profile
- Retrieve authenticated user profile
- Validate profile response
- Verify profile belongs to the logged-in user
- Test profile access with missing or invalid authentication

### Products
- Retrieve product list
- Validate successful response
- Verify product list is not empty
- Test product retrieval with invalid product ID

### Shopping Cart
- Create a shopping cart
- Validate cart response against request data
- Verify cart totals
- Retrieve cart details
- Test invalid cart quantities

## Testing Activities

- Created and organized API requests in a Postman collection
- Performed positive and negative API testing
- Validated HTTP response status codes
- Verified response body data and expected values
- Used Bearer token authentication
- Used Postman environment variables for token and test data
- Created JavaScript assertions using Postman test scripts
- Executed the collection using Postman Collection Runner
- Reviewed failed assertions for further investigation

## Test Execution

### Initial Execution

| Metric | Result |
|---|---:|
| Total assertions | 28 |
| Passed | 23 |
| Failed | 5 |
| Skipped | 0 |
| Runner errors | 0 |
| Iterations | 1 |
| Pass rate | 82.14% |
| Average response time | 343 ms |

**Execution Status:** Initial execution completed. Five assertions failed and are pending investigation and retesting.

The results above represent the initial test run and may change after resolving the failed assertions and executing the collection again.

## Project Structure

```text
Ecommerce-API-Testing-Postman/
│
├── Ecom_API_Project.postman_collection.json
├── README.md
│
└── Test-Evidence/
    └── Postman-Run-Results.png
```

## How to Run the Collection

1. Clone or download this repository.
2. Open Postman.
3. Import the Postman collection JSON file.
4. Create or select a Postman environment.
5. Configure the required environment variables.
6. Run the collection using Postman Collection Runner.
7. Review the passed and failed assertions in the execution results.

## Environment Variables

Configure the required variables in your Postman environment:

| Variable | Purpose |
|---|---|
| `base_url` | Base URL of the API |
| `accessToken` | Token returned from the login request |
| `userId` | User ID used for request chaining |
| `productId` | Product ID used in cart requests |
| `cartId` | Cart ID used to retrieve cart details |

The access token is generated from the login response and stored in the Postman environment during execution.

Do not publish environment files containing real access tokens, passwords, or other sensitive credentials.

## Test Evidence

Postman Collection Runner results are included as execution evidence.

The initial execution screenshot shows the test count, passed and failed assertions, response times, and request-level results.

## Important Note

This project uses DummyJSON, a public mock API intended for practice and learning. It does not represent testing of a live production e-commerce application.

