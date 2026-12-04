# Деплой в прод

## Как устроено

Прод — один Linux-сервер с Docker Compose. Всё описано в
`docker-compose.server.yaml`, файлы лежат на сервере в `~/zip-backend`.

| Сервис | Образ | Назначение |
|---|---|---|
| `zip-backend` | `ghcr.io/linka-masterskaya/zip-backend/server:${VERSION}` | Сервер API. Метрики на `127.0.0.1:9091` |
| `postgres` | postgres:17-alpine | База |
| `redis` | redis:7, с паролем | |
| `nats` | nats:2.14, JetStream | Очередь озвучки |
| `minio` | MinIO `RELEASE.2025-09-07T16-13-09Z`, `pull_policy: never` | Хранилище файлов |
| `caddy` | caddy:2, порты 80 и 443 | HTTPS и маршрутизация |
| `prometheus`, `grafana`, `loki`, `alloy` | | Мониторинг и логи |
| `pushgateway`, `backup` | профиль `backup` | Бэкапы, см. [backup-runbook.md](backup-runbook.md) |

Caddy (`deploy/caddy/Caddyfile`) сам получает сертификат Let's Encrypt и
раздаёт:

- `/api/*` → `zip-backend:8080`;
- `/linka-media/*` → MinIO, поэтому бакет должен называться `linka-media`;
- `/grafana/*` → Grafana;
- всё остальное → статика фронтенда из `~/frontend/dist`. Её выкладывает
  репозиторий фронтенда, не этот.

Бэкенд ходит в MinIO через публичный домен по HTTPS (`MINIO_ENDPOINT` = домен,
`MINIO_USE_SSL=true`). Так подписанные ссылки на файлы открываются в браузере.
Поэтому Caddy должен быть запущен раньше бэкенда, и скрипт деплоя это делает.

## CI/CD

Деплой запускается автоматически при пуше в `main`
(`.github/workflows/deploy.yml`):

1. Собирает образ из `Dockerfile.server` (distroless, внутри `server`,
   `migrate`, `rotate-crypto`, `picturebank-seed`,
   `CONFIG_PATH=config/config.prod.yml`) и публикует в GHCR с тегами
   короткого SHA и `latest`.
2. В окружении GitHub `production` собирает `.env` из `.env.example` и
   значений `CI_*` (`scripts/render-deploy-env.sh`) и проверяет его
   (`scripts/validate-deploy-env.sh`). Требования к значениям:
   [secrets-and-key-rotation.md](../security/secrets-and-key-rotation.md).
3. Копирует на сервер `docker-compose.server.yaml`, `deploy/`, `scripts/` и
   `.env`.
4. По SSH запускает `scripts/server-deploy.sh <version>`.
5. Проверяет `http://localhost:9091/readyz`.

`scripts/server-deploy.sh` по шагам:

1. Скачивает новый образ, поднимает Caddy, останавливает бэкенд.
2. Делает `pg_dump` в `~/zip-backend/backup_*.sql`. Дампы старше 7 дней
   удаляются.
3. Применяет миграции: `docker compose run --rm --entrypoint ./migrate zip-backend`.
4. Запускает новую версию и до 60 секунд ждёт `/readyz`.
5. Поднимает весь стек и записывает версию в `.version`.

Если любой шаг падает, скрипт откатывается: восстанавливает дамп через `psql`
и запускает версию из `.version`. Down-миграции не используются.

Ротация ключей шифрования — отдельный ручной workflow `key-rotation.yml`,
описан в [secrets-and-key-rotation.md](../security/secrets-and-key-rotation.md).

## Настройки GitHub

Окружение `production`.

**Secrets:** `DB_URL`, `DB_MIGRATE_URL`, `POSTGRES_USER`, `POSTGRES_PASSWORD`,
`POSTGRES_DB`, `REDIS_URL`, `REDIS_PASSWORD`, `JWT_SECRET`, `CRYPTO_AES_KEY`,
`CRYPTO_HMAC_KEY`, `MINIO_ACCESS_KEY`, `MINIO_SECRET_KEY`, `YANDEX_CLIENT_ID`,
`YANDEX_CLIENT_SECRET`, `OPENAI_API_KEY`, `OPENAI_ORG_ID`, `SMTP_USERNAME`,
`SMTP_PASSWORD`, `GRAFANA_ADMIN_PASSWORD`, `DEPLOY_USER`, `DEPLOY_KEY`.

**Variables:** `APP_PUBLIC_URL`, `APP_FRONTEND_URL`, `CORS_ALLOW_ORIGINS`,
`MINIO_BUCKET`, `CADDY_DOMAIN_NAME`, `CADDY_LETSENCRYPT_EMAIL`,
`YANDEX_REDIRECT_URL`, `OPENAI_BASE_URL`, `PICTURES_BANK_URL`, `SMTP_HOST`,
`SMTP_PORT`, `SMTP_FROM_EMAIL`, `SMTP_TLS`, `SMTP_REQUIRE_FROM_MATCH`,
`GRAFANA_ROOT_URL`, `TTSAPI_SERVICE_URL`, `DEPLOY_HOST`.

Ключи `OPENAI_*` и `APP_PUBLIC_URL` код не читает. Их можно оставить пустыми.

Без Яндекс ID деплой не пройдёт: валидатор требует `YANDEX_CLIENT_ID`,
`YANDEX_CLIENT_SECRET` и `YANDEX_REDIRECT_URL` вида
`https://<CADDY_DOMAIN_NAME>/api/v1/auth/yandex/callback`.

В правилах ветки `main` обязательной проверкой должен быть статус
«Required PR checks».

## Первый запуск на новом сервере

1. Установить Docker с Compose, завести пользователя для деплоя и добавить его
   публичный SSH-ключ. Приватный ключ положить в secret `DEPLOY_KEY`.
2. Направить A-запись домена на сервер.
3. Заранее скачать образ MinIO, потому что в compose стоит `pull_policy: never`:
   `docker pull quay.io/minio/minio:RELEASE.2025-09-07T16-13-09Z`.
4. Выложить фронтенд в `~/frontend/dist`.
5. Заполнить окружение `production` в GitHub и запустить деплой: пуш в
   `main` или повторный запуск workflow.
6. Если нужны бэкапы — создать `~/zip-backend/.env.backup` вручную, CI его не
   генерирует. Дальше по [backup-runbook.md](backup-runbook.md).

## Мониторинг

- Grafana: `https://<домен>/grafana`. `GRAFANA_ROOT_URL` должен включать
  `/grafana`.
- Prometheus собирает метрики бэкенда и pushgateway. Правила алертов лежат в
  `deploy/prometheus/rules/`.
- Alertmanager в стеке нет. Правила видны в Prometheus и Grafana, но
  уведомлений сейчас никто не получает. Чтобы получать их, нужно добавить
  Alertmanager и секцию `alerting` в `deploy/prometheus/prometheus.yml` или
  перенести правила в Grafana-managed alerts.
- Логи контейнеров собирает Alloy и отправляет в Loki, смотреть их в Grafana.
