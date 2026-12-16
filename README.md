<div align="center">

# 🏢 AgentFlow

**Microservices backend for real estate client, manager and document workflows**

![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![MinIO](https://img.shields.io/badge/MinIO-C72E49?style=for-the-badge&logo=minio&logoColor=white)
![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)

**🇬🇧 English** · [🇷🇺 Русский](#-русская-версия)

</div>

---

## 📖 Overview

AgentFlow splits business responsibilities into independent services that communicate asynchronously through **Apache Kafka**. It uses the **Transactional Outbox** pattern, **Redis** caching and rate limiting, and **MinIO** document storage.

## 🧩 Architecture

| Service | Responsibility | Port |
|---|---|:---:|
| `client-service` | Client management and deal status tracking | `8081` |
| `manager-service` | Manager management and automatic client assignment | `8082` |
| `document-service` | Document management, versioning and file storage | `8083` |

Each service owns a separate PostgreSQL database.

### Client assignment flow

```mermaid
sequenceDiagram
    participant C as client-service
    participant K as Kafka
    participant M as manager-service
    C->>C: Save client + Outbox event (one transaction)
    C->>K: Outbox processor publishes event
    K->>M: Consume event
    M->>M: Assign least-loaded manager + Outbox event
    M->>K: Publish assignment event
    K->>C: Consume event
    C->>C: Update manager and deal status
```

Manager release follows a similar event-driven workflow.

## ✨ Key Features

- **Transactional Outbox**: integration events are stored in the same transaction as business changes and published by a scheduled processor.
- **Event-driven communication**: services exchange business events via Kafka topics.
- **Database per Service**: isolated data ownership.
- **Fixed Window Rate Limiting**: atomic Redis counters with expiring keys.
- **Caching**: Redis with Spring Cache annotations, explicit eviction and updates.
- **Document versioning**: every version has an independently stored file.
- **Pre-signed URLs**: clients upload and download directly from MinIO.

## 🛠 Tech Stack

| Category | Technologies |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot, Spring Data JPA |
| Database | PostgreSQL |
| Messaging | Apache Kafka |
| Caching & Rate Limiting | Redis, Spring Cache |
| Object Storage | MinIO |
| Migrations | Liquibase, Flyway |
| Mapping | MapStruct |
| Build | Maven |
| Infrastructure | Docker Compose |
| Testing | JUnit 5, Mockito, Testcontainers |

## 🚀 Getting Started

**Prerequisites:** Java 17, Maven, Docker, Docker Compose.

```bash
# 1. Clone
git clone https://github.com/ptwerq/agent-flow.git
cd agent-flow

# 2. Start PostgreSQL, Kafka, Redis and MinIO
docker compose up -d
```

The init script creates `agentflow_clients_db`, `agentflow_managers_db` and `agentflow_documents_db`.

```bash
# 3. Run each service in a separate terminal (from the project root)
cd client-service && mvn spring-boot:run
cd manager-service && mvn spring-boot:run
cd document-service && mvn spring-boot:run
```

| Component | Address |
|---|---|
| Client Service | http://localhost:8081 |
| Manager Service | http://localhost:8082 |
| Document Service | http://localhost:8083 |
| PostgreSQL | `localhost:5432` |
| Kafka | `localhost:9092` |
| Redis | `localhost:6379` |
| MinIO API | http://localhost:9000 |
| MinIO Console | http://localhost:9001 |

## 📡 API

<details>
<summary><b>Client Service</b> · <code>/api/v1/clients</code></summary>

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/` | Create a client |
| `GET` | `/` | Get all clients |
| `GET` | `/{id}` | Get a client by ID |
| `PUT` | `/{id}` | Update client information |
| `PATCH` | `/{id}/status` | Update deal status |
| `DELETE` | `/{id}` | Delete a client |

</details>

<details>
<summary><b>Manager Service</b> · <code>/api/v1/managers</code></summary>

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/` | Create a manager |
| `GET` | `/` | Get managers with pagination |
| `GET` | `/{id}` | Get a manager by ID |
| `PUT` | `/{id}` | Update manager information |
| `PATCH` | `/{id}/status` | Update manager status |
| `DELETE` | `/{id}` | Delete a manager |

</details>

<details>
<summary><b>Document Service</b> · <code>/api/v1/documents</code></summary>

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/` | Initialize document upload |
| `POST` | `/{documentId}` | Create a new version |
| `PATCH` | `/{documentId}/version` | Complete upload |
| `PATCH` | `/{documentId}/version/status` | Update version status |
| `GET` | `/{documentId}/version` | Get document version |
| `GET` | `/{documentId}/version/download` | Generate download URL |
| `DELETE` | `/{documentId}` | Delete document and versions |

</details>

## 📁 Project Structure

```text
agent-flow/
├── client-service/
│   └── src/{main,test}/
├── manager-service/
│   └── src/{main,test}/
├── document-service/
│   └── src/{main,test}/
├── init-scripts/
│   └── 01-init.sql
└── docker-compose.yml
```

---

## 🇷🇺 Русская версия

<details>
<summary><b>Развернуть</b></summary>

### 📖 О проекте

AgentFlow — микросервисная backend-система для управления клиентами в сфере недвижимости, распределения их между менеджерами и работы с документами. Сервисы взаимодействуют асинхронно через **Apache Kafka**. Реализованы **Transactional Outbox**, кеширование и ограничение запросов в **Redis**, документы хранятся в **MinIO**.

### 🧩 Архитектура

| Сервис | Ответственность | Порт |
|---|---|:---:|
| `client-service` | Управление клиентами и статусами сделок | `8081` |
| `manager-service` | Управление менеджерами и распределение клиентов | `8082` |
| `document-service` | Документы, версии и файловое хранилище | `8083` |

У каждого сервиса своя база данных PostgreSQL.

**Распределение клиента:**

1. `client-service` сохраняет клиента и Outbox-событие в одной транзакции.
2. Outbox Processor публикует событие в Kafka.
3. `manager-service` назначает наименее загруженного доступного менеджера.
4. Назначение сохраняется, создаётся новое Outbox-событие.
5. `client-service` получает его и обновляет менеджера и статус сделки.

Освобождение менеджера от клиента работает по аналогичному сценарию.

### ✨ Особенности

- **Transactional Outbox**: события сохраняются вместе с бизнес-изменениями и публикуются планировщиком.
- **Event-driven communication**: обмен бизнес-событиями через Kafka-топики.
- **Database per Service**: изоляция данных.
- **Fixed Window Rate Limiting**: атомарные счётчики в Redis с ограниченным временем жизни.
- **Caching**: Redis и Spring Cache с явным обновлением и инвалидацией.
- **Версионирование документов**: файл каждой версии хранится отдельно.
- **Pre-signed URLs**: загрузка и скачивание напрямую из MinIO.

### 🚀 Запуск

Нужны Java 17, Maven, Docker и Docker Compose. Команды и адреса приведены в разделе [Getting Started](#-getting-started), эндпоинты — в разделе [API](#-api).

</details>
