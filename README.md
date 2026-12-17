# Todo API

Todo API — REST-сервис для управления пользователями, задачами и статистикой.

Проект написан на Go и использует PostgreSQL, Redis и Kafka:

- PostgreSQL хранит пользователей, задачи и task events.
- Redis кэширует статистику.
- Kafka используется для асинхронной публикации событий задач.
- Transactional outbox гарантирует запись события вместе с изменением задачи в одной транзакции.
- Audit consumer сохраняет полученные события в отдельную таблицу.
- Swagger предоставляет интерактивную документацию API.

## Технологии

- Go 1.26
- PostgreSQL 17
- Redis 7
- Apache Kafka в образе Confluent Kafka
- Docker Compose
- Kubernetes / Kind
- Swag / OpenAPI

## Структура проекта

```text
cmd/todoapp/                 HTTP API
cmd/task-audit-consumer/     Kafka audit consumer
internal/core/               Общая инфраструктура и middleware
internal/features/users/     Пользователи
internal/features/tasks/     Задачи и task events
internal/features/statistics/Статистика
migrations/                  SQL-миграции
docs/                        Сгенерированная Swagger-документация
k8s/                         Kubernetes-манифесты
```

## Требования

Для локального запуска:

- Go 1.26
- Docker и Docker Compose
- GNU Make

Для запуска в Kubernetes дополнительно нужны:

- `kubectl`
- `kind`

## Конфигурация

Создайте файл `.env` из примера:

```sh
cp .env.example .env
```

Задайте реальные учетные данные PostgreSQL и, при необходимости, параметры Redis и Kafka.

Основные переменные:

| Переменная | Назначение | Пример |
|---|---|---|
| `HTTP_ADDRESS` | Адрес HTTP-сервера | `0.0.0.0:5050` |
| `HTTP_SHUTDOWN_TIMEOUT` | Таймаут graceful shutdown | `30s` |
| `POSTGRES_HOST` | Хост PostgreSQL | `127.0.0.1` или `todoapp-postgres` |
| `POSTGRES_PORT` | Порт PostgreSQL | `5432` |
| `POSTGRES_USER` | Пользователь PostgreSQL | `todo` |
| `POSTGRES_PASSWORD` | Пароль PostgreSQL | `todo` |
| `POSTGRES_DB` | Имя базы PostgreSQL | `todo` |
| `POSTGRES_TIMEOUT` | Таймаут операций с PostgreSQL | `30s` |
| `LOGGER_LEVEL` | Уровень логирования | `DEBUG` |
| `LOGGER_FOLDER` | Каталог файловых логов | `./out/logs` |
| `STATISTICS_CACHE_REDIS_ADDR` | Адрес Redis | `localhost:6379` |
| `STATISTICS_CACHE_REDIS_PASSWORD` | Пароль Redis | пусто |
| `STATISTICS_CACHE_REDIS_DB` | Номер базы Redis | `0` |
| `STATISTICS_CACHE_REDIS_TTL` | Время жизни кэша статистики | `30s` |
| `TASK_EVENTS_BROKERS` | Адреса Kafka-брокеров | `localhost:9092` |
| `TASK_EVENTS_TOPIC` | Основная тема событий | `todo.task-events.v1` |
| `TASK_EVENTS_DEAD_LETTER_TOPIC` | Тема недоставленных событий | `todo.task-events.v1.dlq` |
| `TASK_EVENTS_CONSUMER_GROUP` | Consumer group | `todo-task-audit-v1` |
| `TASK_EVENTS_POLL_INTERVAL` | Интервал опроса outbox | `500ms` |
| `TASK_EVENTS_LEASE_DURATION` | Длительность lease записи outbox | `30s` |
| `TASK_EVENTS_BATCH_SIZE` | Размер batch outbox publisher | `50` |

Файл `.env` не должен попадать в Git.

## Быстрый запуск через Docker Compose

Запустите PostgreSQL:

```sh
make env-up
```

Запустите Redis и Kafka:

```sh
make redis-up
make kafka-up
```

Примените миграции:

```sh
make migrate-up
```

Соберите и запустите API и audit consumer:

```sh
make todoapp-deploy
```

Проверить состояние контейнеров:

```sh
make ps
```

После запуска доступны:

- API: `http://localhost:5050/api/v1`
- Swagger: `http://localhost:5050/swagger/index.html`
- Health check: `http://localhost:5050/healthz`
- Readiness check: `http://localhost:5050/readyz`

Остановить API и consumer:

```sh
make todoapp-undeploy
```

Остановить Kafka и PostgreSQL:

```sh
make kafka-down
make env-down
```

Полностью очистить Docker Compose-контейнеры:

```sh
docker compose down
```

## Локальный запуск Go-приложений

Запустите инфраструктуру и примените миграции:

```sh
make env-up
make redis-up
make kafka-up
make migrate-up
make env-port-forward
```

Запустите API:

```sh
make todoapp-run
```

В отдельном терминале запустите audit consumer:

```sh
make task-audit-consumer
```

Закрыть проброс порта PostgreSQL:

```sh
make env-port-close
```

## API

Базовый префикс всех маршрутов:

```text
/api/v1
```

### Пользователи

| Метод | Маршрут | Описание |
|---|---|---|
| `POST` | `/users` | Создать пользователя |
| `GET` | `/users` | Получить список пользователей |
| `GET` | `/users/{id}` | Получить пользователя |
| `PATCH` | `/users/{id}` | Частично изменить пользователя |
| `DELETE` | `/users/{id}` | Удалить пользователя |

Создание пользователя:

```sh
curl -X POST http://localhost:5050/api/v1/users \
  -H 'Content-Type: application/json' \
  -d '{
    "full_name": "Ivan Ivanov",
    "phone_number": "+79991234567"
  }'
```

Список пользователей с пагинацией:

```sh
curl 'http://localhost:5050/api/v1/users?limit=20&offset=0'
```

### Задачи

| Метод | Маршрут | Описание |
|---|---|---|
| `POST` | `/tasks` | Создать задачу |
| `GET` | `/tasks` | Получить список задач |
| `GET` | `/tasks/{id}` | Получить задачу |
| `PATCH` | `/tasks/{id}` | Частично изменить задачу |
| `DELETE` | `/tasks/{id}` | Удалить задачу |

Создание задачи:

```sh
curl -X POST http://localhost:5050/api/v1/tasks \
  -H 'Content-Type: application/json' \
  -d '{
    "title": "Prepare release",
    "description": "Run tests and publish the application",
    "id": 1
  }'
```

Список задач пользователя:

```sh
curl 'http://localhost:5050/api/v1/tasks?user_id=1&limit=20&offset=0'
```

Изменение статуса задачи:

```sh
curl -X PATCH http://localhost:5050/api/v1/tasks/1 \
  -H 'Content-Type: application/json' \
  -d '{"completed":true}'
```

Удаление задачи:

```sh
curl -X DELETE http://localhost:5050/api/v1/tasks/1
```

### Статистика

```text
GET /api/v1/statistics
```

Параметры запроса:

- `user_id` — необязательный ID пользователя.
- `from` — необязательная начальная дата в формате `YYYY-MM-DD`.
- `to` — необязательная конечная дата в формате `YYYY-MM-DD`.

Пример:

```sh
curl 'http://localhost:5050/api/v1/statistics?user_id=1&from=2026-01-01&to=2026-12-31'
```

## Миграции PostgreSQL

Создать новую миграцию:

```sh
make migrate-create seq=add_feature
```

Применить все миграции:

```sh
make migrate-up
```

Откатить последнюю миграцию:

```sh
make migrate-down
```

Действия выполняются через контейнер `migrate/migrate:v4.19.1`.

## Outbox и task events

При создании, обновлении или удалении задачи API записывает событие в таблицу `todoapp.task_outbox`.

Outbox publisher публикует записи в Kafka. Audit consumer получает событие и сохраняет его в `todoapp.task_events`.

Повторная доставка события не создает дубликат благодаря уникальному первичному ключу `event_id`.

Событие можно проверить через SQL-клиент PostgreSQL:

```sql
SELECT *
FROM todoapp.task_events
ORDER BY recorded_at DESC;
```

## Swagger

После запуска API документация доступна по адресу:

```text
http://localhost:5050/swagger/index.html
```

Перегенерировать Swagger-файлы:

```sh
make swagger-gen
```

## Docker

Собрать образ приложения:

```sh
docker build -t todo-api:dev -f cmd/todoapp/Dockerfile .
```

Docker-образ содержит два исполняемых файла:

- `/app/todoapp`
- `/app/task-audit-consumer`

## Запуск в Kubernetes

Запуск полного локального окружения в Kind:

```sh
make k8s-up
```

Перед запуском в `.env` должны быть определены Kubernetes-параметры проекта, включая:

- `KIND_CLUSTER`
- `K8S_NAMESPACE`
- `K8S_IMAGE`

Проверить состояние:

```sh
make k8s-status
```

Пробросить API-порт:

```sh
make k8s-port-forward
```

Затем Swagger будет доступен по адресу:

```text
http://localhost:5050/swagger/index.html
```

Удалить приложение и инфраструктуру:

```sh
make k8s-down
```

Удалить namespace и данные PVC с подтверждением:

```sh
make k8s-clean
```

Дополнительная инструкция находится в [k8s/README.md](k8s/README.md).
