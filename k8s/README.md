# Развертывание в Kubernetes

В этом каталоге находятся манифесты для запуска Todo API в локальном Kubernetes-кластере Kind.

Развертывание включает:

- PostgreSQL;
- Redis;
- Kafka;
- миграции PostgreSQL;
- API-сервис Todo API;
- task audit consumer.

## Требования

Перед развертыванием установите:

- Docker;
- `kubectl`;
- `kind`;
- GNU Make.

Проверить доступность инструментов можно командами:

```sh
docker version
kubectl version --client
kind version
```

## Конфигурация

Создайте файл `.env` из примера:

```sh
cp .env.example .env
```

Для Kubernetes дополнительно задайте параметры:

```dotenv
KIND_CLUSTER=todo-local
K8S_NAMESPACE=todo-api
K8S_IMAGE=todo-api:dev

POSTGRES_USER=todo
POSTGRES_PASSWORD=todo-local
POSTGRES_DB=todo
```

Учетные данные PostgreSQL не записываются в Kubernetes-манифесты вручную. Команда `make k8s-config` создает секрет `todo-secrets`.

Параметры `KIND_CLUSTER`, `K8S_NAMESPACE` и `K8S_IMAGE` должны соответствовать Makefile:

| Переменная | Назначение | Значение по умолчанию в примере |
|---|---|---|
| `KIND_CLUSTER` | Имя локального Kind-кластера | `todo-local` |
| `K8S_NAMESPACE` | Namespace Kubernetes | `todo-api` |
| `K8S_IMAGE` | Имя образа приложения | `todo-api:dev` |
| `POSTGRES_USER` | Пользователь PostgreSQL | `todo` |
| `POSTGRES_PASSWORD` | Пароль PostgreSQL | `todo-local` |
| `POSTGRES_DB` | Имя базы данных | `todo` |

## Быстрый запуск через Makefile

Полностью создать кластер и развернуть приложение:

```sh
make k8s-up
```

Цель `k8s-up` последовательно выполняет:

1. создание Kind-кластера, если он отсутствует;
2. создание namespace;
3. создание секрета PostgreSQL;
4. создание ConfigMap с миграциями;
5. загрузку образов PostgreSQL, Redis, Kafka и migrate;
6. сборку образа API;
7. загрузку образа приложения в Kind;
8. развертывание инфраструктуры;
9. применение миграций;
10. запуск API и task audit consumer.

## Ручное развертывание

Если нужно выполнить шаги вручную, сначала создайте кластер:

```sh
kind create cluster --name todo-local
```

Если кластер уже существует, этот шаг можно пропустить.

### Сборка и загрузка образа

Соберите образ приложения:

```sh
docker build -t todo-api:dev -f cmd/todoapp/Dockerfile .
```

Загрузите образ в Kind:

```sh
kind load docker-image todo-api:dev --name todo-local
```

Загрузите также системные образы:

```sh
docker pull postgres:17-bookworm
docker pull redis:7-alpine
docker pull confluentinc/cp-kafka:7.8.0
docker pull migrate/migrate:v4.19.1

kind load docker-image postgres:17-bookworm redis:7-alpine \
  confluentinc/cp-kafka:7.8.0 migrate/migrate:v4.19.1 \
  --name todo-local
```

### Namespace, секрет и миграции

Создайте namespace:

```sh
kubectl apply -f k8s/namespace.yaml
```

Создайте секрет PostgreSQL:

```sh
kubectl create secret generic todo-secrets -n todo-api \
  --from-literal=POSTGRES_USER=todo \
  --from-literal=POSTGRES_PASSWORD=todo-local \
  --from-literal=POSTGRES_DB=todo \
  --dry-run=client -o yaml | kubectl apply -f -
```

Создайте ConfigMap с SQL-файлами миграций:

```sh
kubectl create configmap todo-migrations -n todo-api \
  --from-file=migrations/ \
  --dry-run=client -o yaml | kubectl apply -f -
```

### Запуск инфраструктуры

Примените PostgreSQL, Redis и Kafka:

```sh
kubectl apply -k k8s/base
```

Дождитесь готовности PostgreSQL:

```sh
kubectl wait --for=condition=ready pod -l app=postgres \
  -n todo-api --timeout=180s
```

Дождитесь готовности Redis:

```sh
kubectl wait --for=condition=ready pod -l app=redis \
  -n todo-api --timeout=180s
```

Дождитесь готовности Kafka:

```sh
kubectl wait --for=condition=ready pod -l app=kafka \
  -n todo-api --timeout=600s
```

### Применение миграций

Удалите предыдущий migration Job, если он уже выполнялся:

```sh
kubectl delete job task-events-migration -n todo-api \
  --ignore-not-found=true
```

Запустите миграции:

```sh
kubectl apply -k k8s/migrations
```

Дождитесь завершения Job:

```sh
kubectl wait --for=condition=complete job/task-events-migration \
  -n todo-api --timeout=180s
```

### Запуск приложений

Примените Deployment и Service API и deployment audit consumer:

```sh
kubectl apply -k k8s/app
```

Дождитесь готовности приложений:

```sh
kubectl rollout status deployment/todo-api \
  -n todo-api --timeout=180s

kubectl rollout status deployment/task-audit-consumer \
  -n todo-api --timeout=180s
```

## Проверка развертывания

Показать pod, service и persistent volume claim:

```sh
make k8s-status
```

Или вручную:

```sh
kubectl get pods,svc,pvc -n todo-api
```

Посмотреть логи API:

```sh
kubectl logs -n todo-api deployment/todo-api
```

Посмотреть логи audit consumer:

```sh
kubectl logs -n todo-api deployment/task-audit-consumer
```

Пробросить порт API:

```sh
make k8s-port-forward
```

Эквивалентная ручная команда:

```sh
kubectl port-forward -n todo-api service/todo-api 5050:5050
```

После проброса порта доступны:

- API: `http://localhost:5050/api/v1`
- Swagger: `http://localhost:5050/swagger/index.html`
- Health check: `http://localhost:5050/healthz`
- Readiness check: `http://localhost:5050/readyz`

Проверить API:

```sh
curl http://localhost:5050/healthz
curl http://localhost:5050/readyz
```

## Проверка task events

Создайте, измените или удалите задачу через API.

Откройте pod PostgreSQL и проверьте таблицу audit-событий:

```sh
kubectl exec -n todo-api statefulset/postgres -- \
  psql -U todo -d todo \
  -c 'SELECT * FROM todoapp.task_events ORDER BY recorded_at DESC;'
```

Kafka доставляет события как минимум один раз, поэтому consumer использует `event_id` в качестве первичного ключа и предотвращает повторное сохранение одного события.

## Повторное применение миграций

После добавления новой SQL-миграции пересоздайте Job:

```sh
kubectl delete job task-events-migration -n todo-api
kubectl apply -k k8s/migrations
kubectl wait --for=condition=complete job/task-events-migration \
  -n todo-api --timeout=180s
```

ConfigMap `todo-migrations` также нужно обновить при изменении файлов миграций:

```sh
kubectl create configmap todo-migrations -n todo-api \
  --from-file=migrations/ \
  --dry-run=client -o yaml | kubectl apply -f -
```

## Остановка приложения

Удалить API и consumer:

```sh
make k8s-down
```

Эта команда удаляет приложения, migration Job и инфраструктуру, но сохраняет namespace и PVC с данными PostgreSQL.

Удалить namespace и PVC с подтверждением:

```sh
make k8s-clean
```

При отказе namespace и данные PVC сохраняются.
