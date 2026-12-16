AgentFlow

AgentFlow is a microservices-based backend system for managing real estate clients, manager assignments, and document workflows.

The system separates business responsibilities into independent services and uses Apache Kafka for asynchronous communication between them. It also incorporates the Transactional Outbox pattern, Redis-based caching and rate limiting, and MinIO for document storage.

Architecture

The project consists of three independent microservices:

Service	Responsibility	Port
client-service	Client management and deal status tracking	8081
manager-service	Manager management and automatic client assignment	8082
document-service	Document management, versioning, and file storage	8083

Each service has its own PostgreSQL database, keeping data ownership isolated.

Service interaction

Services communicate asynchronously through Apache Kafka.

The main client assignment workflow:

1. A client is created through client-service.
2. The service saves the client and creates an Outbox event within the same database transaction.
3. The Outbox processor publishes the event to Kafka.
4. manager-service consumes the event and assigns the client to the least-loaded available manager.
5. The assignment is saved, and another Outbox event is created.
6. client-service consumes the assignment event and updates the client’s manager and deal status.

Manager release follows a similar event-driven workflow.

Architecture patterns and implementation details

* Transactional Outbox — stores integration events in the same database transaction as business changes. A scheduled processor publishes pending events to Kafka.
* Event-driven communication — services exchange business events asynchronously using Kafka topics.
* Database per Service — each microservice maintains its own PostgreSQL database.
* Fixed Window Rate Limiting — Redis-based request limiting using atomic counter increments and expiring keys.
* Caching — Redis caching with Spring Cache annotations and explicit cache eviction and updates.
* Document versioning — documents support multiple versions with independently stored files.
* Pre-signed URLs — MinIO generates temporary upload and download URLs, allowing clients to interact with object storage directly.

Technology Stack

Category	Technologies
Language	Java 17
Framework	Spring Boot, Spring Data JPA
Database	PostgreSQL
Messaging	Apache Kafka
Caching & Rate Limiting	Redis, Spring Cache
Object Storage	MinIO
Database Migrations	Liquibase, Flyway
Object Mapping	MapStruct
Build Tool	Maven
Infrastructure	Docker Compose
Testing	JUnit 5, Mockito, Testcontainers

API Overview

All REST endpoints use versioned API paths.

Client Service

Base path: /api/v1/clients

Method	Endpoint	Description
POST	/	Create a client
GET	/	Get all clients
GET	/{id}	Get a client by ID
PUT	/{id}	Update client information
PATCH	/{id}/status	Update deal status
DELETE	/{id}	Delete a client

Manager Service

Base path: /api/v1/managers

Method	Endpoint	Description
POST	/	Create a manager
GET	/	Get managers with pagination
GET	/{id}	Get a manager by ID
PUT	/{id}	Update manager information
PATCH	/{id}/status	Update manager status
DELETE	/{id}	Delete a manager

Document Service

Base path: /api/v1/documents

Method	Endpoint	Description
POST	/	Initialize document upload
POST	/{documentId}	Create a new document version
PATCH	/{documentId}/version	Complete document upload
PATCH	/{documentId}/version/status	Update version status
GET	/{documentId}/version	Get document version
GET	/{documentId}/version/download	Generate a download URL
DELETE	/{documentId}	Delete document and its versions

Getting Started

Prerequisites

Make sure the following tools are installed:

* Java 17
* Maven
* Docker
* Docker Compose

1. Clone the repository

git clone https://github.com/ptwerq/agent-flow.git
cd agent-flow

2. Start infrastructure

Start PostgreSQL, Kafka, Redis, and MinIO:

docker compose up -d

The PostgreSQL initialization script creates three databases:

* agentflow_clients_db
* agentflow_managers_db
* agentflow_documents_db

3. Run the microservices

Each service is an independent Maven application.

Open separate terminals and run:

Client Service

cd client-service
mvn spring-boot:run

Manager Service

cd manager-service
mvn spring-boot:run

Document Service

cd document-service
mvn spring-boot:run

4. Infrastructure endpoints

Component	Address
Client Service	http://localhost:8081
Manager Service	http://localhost:8082
Document Service	http://localhost:8083
PostgreSQL	localhost:5432
Kafka	localhost:9092
Redis	localhost:6379
MinIO API	http://localhost:9000
MinIO Console	http://localhost:9001

Project Structure

agent-flow/
├── client-service/
│   └── src/
│       ├── main/
│       └── test/
│
├── manager-service/
│   └── src/
│       ├── main/
│       └── test/
│
├── document-service/
│   └── src/
│       ├── main/
│       └── test/
│
├── init-scripts/
│   └── 01-init.sql
│
└── docker-compose.yml

Each service contains its own application code, configuration, persistence layer, and business logic.

⸻

<details>
<summary><strong>Русская версия</strong></summary>

AgentFlow

AgentFlow — микросервисная backend-система для управления клиентами в сфере недвижимости, распределения клиентов между менеджерами и работы с документами.

Система разделяет бизнес-логику на независимые сервисы и использует Apache Kafka для асинхронного взаимодействия между ними. Также реализованы паттерн Transactional Outbox, кеширование и ограничение запросов с помощью Redis, а для хранения документов используется MinIO.

Архитектура

Проект состоит из трёх независимых микросервисов:

Сервис	Ответственность	Порт
client-service	Управление клиентами и отслеживание статусов сделок	8081
manager-service	Управление менеджерами и автоматическое распределение клиентов	8082
document-service	Управление документами, версиями и файловым хранилищем	8083

Каждый сервис имеет собственную базу данных PostgreSQL, что обеспечивает изоляцию данных.

Взаимодействие сервисов

Для асинхронного взаимодействия между сервисами используется Apache Kafka.

Основной сценарий распределения клиента:

1. Клиент создаётся через client-service.
2. Сервис сохраняет клиента и создаёт событие Outbox в рамках той же транзакции базы данных.
3. Outbox Processor публикует событие в Kafka.
4. manager-service получает событие и назначает клиента наименее загруженному доступному менеджеру.
5. Назначение сохраняется, после чего создаётся новое событие Outbox.
6. client-service получает событие о назначении и обновляет информацию о менеджере и статус сделки.

Освобождение менеджера от клиента работает по аналогичному событийно-ориентированному сценарию.

Архитектурные паттерны и особенности реализации

* Transactional Outbox — сохранение интеграционных событий в той же транзакции базы данных, что и бизнес-изменения. Отдельный планировщик публикует ожидающие события в Kafka.
* Event-driven communication — асинхронное взаимодействие микросервисов через бизнес-события и Kafka-топики.
* Database per Service — каждый микросервис использует собственную базу данных PostgreSQL.
* Fixed Window Rate Limiting — ограничение количества запросов с использованием атомарных инкрементов счётчиков и ключей с ограниченным временем жизни в Redis.
* Caching — кеширование с помощью Redis и Spring Cache с явным обновлением и инвалидацией кеша.
* Document versioning — поддержка нескольких версий документа с независимым хранением файлов.
* Pre-signed URLs — генерация временных ссылок MinIO для загрузки и скачивания файлов напрямую из объектного хранилища.

Технологический стек

Категория	Технологии
Язык	Java 17
Фреймворк	Spring Boot, Spring Data JPA
База данных	PostgreSQL
Обмен сообщениями	Apache Kafka
Кеширование и ограничение запросов	Redis, Spring Cache
Объектное хранилище	MinIO
Миграции БД	Liquibase, Flyway
Маппинг объектов	MapStruct
Сборка	Maven
Инфраструктура	Docker Compose
Тестирование	JUnit 5, Mockito, Testcontainers

Обзор API

Все REST-эндпоинты используют версионированные пути.

Client Service

Базовый путь: /api/v1/clients

Метод	Эндпоинт	Описание
POST	/	Создание клиента
GET	/	Получение списка клиентов
GET	/{id}	Получение клиента по ID
PUT	/{id}	Обновление информации о клиенте
PATCH	/{id}/status	Изменение статуса сделки
DELETE	/{id}	Удаление клиента

Manager Service

Базовый путь: /api/v1/managers

Метод	Эндпоинт	Описание
POST	/	Создание менеджера
GET	/	Получение списка менеджеров с пагинацией
GET	/{id}	Получение менеджера по ID
PUT	/{id}	Обновление информации о менеджере
PATCH	/{id}/status	Изменение статуса менеджера
DELETE	/{id}	Удаление менеджера

Document Service

Базовый путь: /api/v1/documents

Метод	Эндпоинт	Описание
POST	/	Инициализация загрузки документа
POST	/{documentId}	Создание новой версии документа
PATCH	/{documentId}/version	Подтверждение загрузки документа
PATCH	/{documentId}/version/status	Изменение статуса версии
GET	/{documentId}/version	Получение версии документа
GET	/{documentId}/version/download	Генерация ссылки на скачивание
DELETE	/{documentId}	Удаление документа и его версий

Запуск проекта

Требования

Перед запуском необходимо установить:

* Java 17
* Maven
* Docker
* Docker Compose

1. Клонирование репозитория

git clone https://github.com/ptwerq/agent-flow.git
cd agent-flow

2. Запуск инфраструктуры

Запустить PostgreSQL, Kafka, Redis и MinIO:

docker compose up -d

SQL-скрипт инициализации PostgreSQL создаёт три базы данных:

* agentflow_clients_db
* agentflow_managers_db
* agentflow_documents_db

3. Запуск микросервисов

Каждый сервис является самостоятельным Maven-приложением.

Необходимо открыть отдельные терминалы и выполнить команды:

Client Service

cd client-service
mvn spring-boot:run

Manager Service

cd manager-service
mvn spring-boot:run

Document Service

cd document-service
mvn spring-boot:run

4. Адреса инфраструктуры

Компонент	Адрес
Client Service	http://localhost:8081
Manager Service	http://localhost:8082
Document Service	http://localhost:8083
PostgreSQL	localhost:5432
Kafka	localhost:9092
Redis	localhost:6379
MinIO API	http://localhost:9000
MinIO Console	http://localhost:9001

Структура проекта

agent-flow/
├── client-service/
│   └── src/
│       ├── main/
│       └── test/
│
├── manager-service/
│   └── src/
│       ├── main/
│       └── test/
│
├── document-service/
│   └── src/
│       ├── main/
│       └── test/
│
├── init-scripts/
│   └── 01-init.sql
│
└── docker-compose.yml

Каждый сервис содержит собственный программный код, конфигурацию, слой работы с данными и бизнес-логику.

</details>
