# Разработка

## Что нужно

- Go 1.26 (`go.mod`).
- Docker с Compose: локальная инфраструктура и интеграционные тесты
  (testcontainers поднимает PostgreSQL, Redis и MinIO сам).
- [golangci-lint](https://golangci-lint.run/) v2.13.2 — та же версия, что в CI.
- Node.js 24 — только для генерации кода по OpenAPI.

## Запуск локально

```bash
cp .env.example .env
make run-local
```

`make run-local` поднимает инфраструктуру из `compose.dev.yaml`, применяет
миграции (`go run ./cmd/migrate`) и запускает сервер с
`config/config.dev.yml`. Сервер работает в текущем терминале.

`compose.dev.yaml` поднимает:

| Сервис | Порты | Доступ |
|---|---|---|
| PostgreSQL 15 | 5432 | `linka` / `linka`, база `linka` |
| MinIO | 9000, консоль 9001 | ключи из `.env` |
| NATS с JetStream | 4222, мониторинг 8222 | — |
| Redis | 6379 | без пароля |
| Mailpit | SMTP 1025, веб 8025 | все письма видны в веб-интерфейсе |
| Loki, Alloy | — | логи |

API: `http://localhost:8080/api/v1`. Документация API, если включён
`app.docs_enabled`: `http://localhost:8080/api/v1/docs`.

Полезные команды:

```bash
make dev-up      # только инфраструктура
make dev-down    # остановить
make dev-reset   # остановить и удалить данные
make migrate-embed   # применить миграции
```

Не используйте `make migrate`, `make migrate-down` и `make migrate-reset`:
они ждут переменную `MIGRATE_DB_URL`, которой нет в `.env.example` (там
`DB_MIGRATE_URL`). Используйте `make migrate-embed`.

`docker-compose.yml` в корне устарел и для локальной разработки не нужен.
Рабочая схема — `compose.dev.yaml` и сервер через `go run`.

`make run` без `run-local` берёт `SMTP_HOST=mailpit` из `.env`, а такое имя
резолвится только внутри Docker-сети. Запускайте через `make run-local` или
задайте `SMTP_HOST=localhost`.

## Тесты

```bash
make test        # go test ./... -race -count=1, нужен Docker
make test-e2e    # e2e-тесты с тегом e2e
make lint
```

- Интеграционные тесты сами поднимают контейнеры через testcontainers.
- Тесты почты пропускаются, если на `localhost:1025` не запущен Mailpit.
- Тест ротации ключей:
  `go test ./cmd/rotate-crypto -run '^TestDatabaseRotationAndRollbackPreserveReadableData$'`.
- CI дополнительно гоняет e2e для `./internal/storage`, `make test-e2e` его не
  включает.

## Миграции

```bash
make migration-generate NAME=add_something
```

Правила нумерации описаны в [README](../README.md#миграции-бд). Коротко:
timestamp новой миграции больше всех в `main`, имя файла после мержа не
меняется.

## OpenAPI и генерация кода

Контракт API — `docs/api/openapi.yaml`. Из него генерируются Go-типы и типы
TypeScript для фронтенда:

```bash
make oapi        # Go: scripts/generate-oapi.sh
make ts-types    # TypeScript: docs/api/openapi.types.ts
make mock        # моки для тестов
```

CI проверяет, что сгенерированный код совпадает со спекой и что маршруты в
коде совпадают с маршрутами в спеке. Меняя API, правьте сначала
`openapi.yaml`, потом перегенерируйте.

## Проверки в PR

Workflow `.github/workflows/pr.yml`: линтер, порядок миграций, OpenAPI (линт,
генерация, расхождение маршрутов, типы TS), unit- и интеграционные тесты, e2e,
тест ротации ключей, сборка, Gitleaks, Trivy. Все проверки сведены в один
статус «Required PR checks». Именно его нужно сделать обязательным в правилах
ветки `main`.
