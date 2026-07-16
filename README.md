# Microservices Demo

A Java Spring Boot Microservices project demonstrating service discovery and API Gateway using Spring Cloud.

## 🚀 Tech Stack

- Java 21
- Spring Boot
- Spring Cloud
- Spring Cloud Gateway
- Netflix Eureka
- Maven

## 📁 Project Structure

```text
micro-services/
├── api-gateway/
├── auth-service/
├── eureka-service/
└── user-service/
```

## 🛠 Services

| Service | Port | Description |
|---------|------|-------------|
| Eureka Server | 8761 | Service Registry |
| API Gateway | 8080 | Routes client requests |
| Auth Service | 8081 | Authentication APIs |
| User Service | 8082 | User Management APIs |

## ✨ Features

- Service Discovery using Eureka
- API Gateway Routing
- REST APIs
- Maven Multi-Service Workspace
- Microservices Architecture

## ▶️ Running the Project

1. Start Eureka Server
2. Start API Gateway
3. Start Auth Service
4. Start User Service

Open Eureka Dashboard:

http://localhost:8761

## 📌 Current Endpoints

### Auth Service

GET /api/auth/login

Response:

```
Login Success!
```

### User Service

GET /api/users/hello

Response:

```
Hello World!
```

## 🔮 Future Enhancements

- JWT Authentication
- Spring Security
- MySQL Integration
- Docker
- Docker Compose
- Config Server
- Circuit Breaker
- Centralized Logging

## 👨‍💻 Author

**Arun Kumar**