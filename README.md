# task-scheduler-microservices
Microservices-based task scheduler built with Java, Spring Boot, MongoDB and PostgreSQL.

## 🇧🇷 Sobre o projeto

Sistema de agendamento de tarefas desenvolvido com arquitetura de microsserviços utilizando Java e Spring Boot.

O projeto foi criado com foco em aprendizado de:
- arquitetura de microsserviços
- comunicação entre serviços
- Spring Security
- bancos de dados relacionais e NoSQL
- documentação de sistemas distribuídos

---

## 🇺🇸 About the project

Task scheduling system built with microservices architecture using Java and Spring Boot.

This project focuses on learning:
- microservices architecture
- service communication
- Spring Security
- relational and NoSQL databases
- distributed systems documentation

---

## 🏗️ Architecture

```mermaid
graph TD

    Frontend[Frontend]

    BFF[Backend For Frontend]

    TaskService[Task Service]
    UserService[User Service]
    NotificationService[Notification Service]

    MongoDB[(MongoDB)]
    PostgreSQL[(PostgreSQL)]

    Cron[Cron]
    Security[Security]

    Frontend -->|HTTP/REST| BFF

    BFF -->|gRPC/REST| TaskService
    BFF -->|gRPC/REST| UserService
    BFF -->|gRPC/REST| NotificationService

    Security --> TaskService
    Security --> UserService

    Cron --> NotificationService

    TaskService -->|Query/Write| MongoDB
    UserService -->|Query/Write| PostgreSQL
```

---

## 🚀 Technologies

- Java
- Spring Boot
- Spring Security
- MongoDB
- PostgreSQL
- REST API
- gRPC
- Microservices
- Docker (future implementation)

---

## 📚 Study Goals

- Understand microservices architecture
- Learn Spring ecosystem
- Practice backend development
- Improve system design skills
- Build a professional portfolio project
