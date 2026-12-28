# A Banking Application

A REST API for basic banking operations, built with Java and Spring Boot as a study project.

> Note: This project is for learning purposes only. It is not intended to handle real money or real customer data.

## Purpose

I built this application to study:

- Designing REST APIs (resources, HTTP methods and status codes)
- Building backend services with Spring Boot
- Organizing code into clear layers
- Validating input and handling errors

## Features


- Create, view, update and close accounts
- Deposit and withdraw money
- Transfer money between accounts
- Check balances and transaction history

## Tech Stack

- Java
- Spring Boot 
- MySQL
- Maven

## Architecture

| Layer      | Responsibility                           |
|------------|------------------------------------------|
| Controller | Receives HTTP requests, returns responses |
| Service    | Holds the business rules                 |
| Repository | Reads and writes data                    |
| Model      | Defines entities such as accounts        |

## Getting Started

### Run the application

By default, Spring Boot serves the API at `http://localhost:8080`.

## API Endpoints


| Method | Endpoint                          | Description        |
|--------|-----------------------------------|--------------------|
| POST   | `/api/accounts`                   | Create an account  |
| GET    | `/api/accounts/{id}`              | Get an account     |
| POST   | `/api/accounts/{id}/deposit`      | Deposit money      |
| POST   | `/api/accounts/{id}/withdraw`     | Withdraw money     |
| POST   | `/api/transfers`                  | Transfer money     |
| GET    | `/api/accounts/{id}/transactions` | List transactions  |



## Possible Improvements

- Authentication and authorization with Spring Security
- API documentation with OpenAPI / Swagger
- More unit and integration tests
- Docker support
