# Архитектура бэкенда

Бэкенд Линки — один Go-бинарник `cmd/server`. HTTP API, фоновые задачи и
воркеры работают в одном процессе. Рядом в образе лежат служебные утилиты:
`migrate`, `rotate-crypto`, `picturebank-seed`.

## Компоненты

| Компонент | Зачем | Настройки |
|---|---|---|
| HTTP API | REST API для фронтенда, порт `app.port` (8080). Цепочка middleware: recovery, request-id, метрики, CORS, security-заголовки (`internal/app/server.go`) | `app.*`, `cors.*` |
| Сервер метрик | `/metrics`, `/health`, `/livez`, `/readyz` на `server.metrics_port` (9091). Наружу не публикуется | `server.*` |
| PostgreSQL | Основная база. Миграции goose вшиты в бинарник (`migrations/`) | `db.*` |
| Redis | Rate limit, одноразовые токены, счётчики писем, кеш банка картинок | `redis.url`, `redis.pool_size`, `redis.client_name` |
| NATS JetStream | Очередь задач озвучки: стрим `AI_JOBS`, subject `ai.tts.jobs`. Стрим и consumer создаются при старте | `nats.*` |
| MinIO (S3) | Медиа пользователей (`media/<org>/…`), системные картинки (`system/pictures-bank/…`). Бакет создаётся при старте и закрыт для анонимного доступа | `minio.*` |
| SMTP | Письма: подтверждение почты, сброс пароля, смена почты, отправка набора на почту. Шаблоны в `internal/mailer/templates` | `smtp.*` |
| Сервис озвучки | Внешний `ttsapi.service_url` (по умолчанию tts.linka.su), без авторизации | `ttsapi.*` |
| Яндекс ID | Вход через OAuth: `/api/v1/auth/yandex/login` и `/callback`. Если не заданы `client_id` или `client_secret`, маршруты не регистрируются | `yandex.*` |
| Банк картинок | Внешний `pictures_bank.url` (по умолчанию pictures.linka.su) или локальный банк в PostgreSQL + MinIO при `feature_flags.local_bank: true`. Подробно: [picturebank/local-bank.md](picturebank/local-bank.md) | `pictures_bank.*`, `feature_flags.local_bank` |

PostgreSQL, Redis, NATS и MinIO обязательны: без любого из них сервер не
стартует. `/readyz` проверяет все четыре.

## Фоновые задачи

Все работают внутри процесса сервера.

| Задача | Период | Что делает |
|---|---|---|
| Consumer озвучки | постоянно | Берёт задачи из NATS, вызывает сервис озвучки, кладёт аудио в MinIO |
| `VoiceRefresher` | `cron.voice_refresh.interval` (1h) | Обновляет список голосов |
| `TTSCleaner` | `cron.tts_cleanup.interval` (6h) | Чистит старые задачи озвучки и неиспользуемое аудио |
| `MediaOrphanScanner` | `cron.media_orphan_scanner.interval` (1h) | Удаляет из MinIO файлы без записи в базе |
| `RegistrationCleaner` | 1h | Удаляет неподтверждённые регистрации старше `auth.unverified_retention` (7 дней) |
| Очистка аватаров | 15s | Удаляет старые файлы аватаров после замены |
| Отправка наборов на почту | `pack_share.poll_interval` | Воркеры outbox-таблицы `pack_share_jobs` |

## Отправка набора на почту

`POST /api/v1/packs/{id}/share` не шлёт письмо сразу, а ставит задачу в
таблицу `pack_share_jobs`. Воркеры (`pack_share.workers`) собирают архив
Linka Looks 3.0 и отправляют его вложением. Статус задачи:
`GET /api/v1/pack-share-tasks/{id}`. На пользователя действуют суточные
лимиты по числу писем и объёму, на вложение — лимит размера.

Если набор нельзя выразить в формате Looks, запрос сразу отвечает 409 и
задача не создаётся. Какие наборы это касается:
[limitations.md](limitations.md#экспорт-в-linka-looks).

## Остановка

При остановке процесс по очереди гасит HTTP API, затем фоновые воркеры, затем
подключения к инфраструктуре, последним — сервер метрик
(`internal/app/app.go`).
