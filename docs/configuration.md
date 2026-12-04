# Настройки

Сервер читает YAML-файл из `CONFIG_PATH`: по умолчанию
`config/config.dev.yml`, в прод-образе `config/config.prod.yml`. Любой ключ
можно переопределить переменной окружения: имя ключа в верхнем регистре, точки
заменены на `_`. Например, `smtp.from_email` → `SMTP_FROM_EMAIL`.

Ограничения переопределения:

- Работает только для ключей, которые есть в YAML или в значениях по
  умолчанию (`internal/config/config.go`, `setDefaults`).
- Пустая переменная окружения не переопределяет значение.
- `feature_flags.local_bank` задаётся только в YAML.
- `CORS_ALLOW_ORIGINS` — список через запятую.

Проверки значений: `internal/config/config.go` (`validate`). При
`app.env=prod` включаются строгие проверки из `internal/config/production.go`:
обязательные пароли, запрет dev-значений.

Список переменных для деплоя — `.env.example`. Требования к секретам:
[security/secrets-and-key-rotation.md](security/secrets-and-key-rotation.md).

## Основное

| Ключ (переменная) | Обязателен | По умолчанию | Что это |
|---|---|---|---|
| `app.env` (`APP_ENV`) | да | `dev` | `prod` включает строгие проверки и JSON-логи |
| `app.port` | | 8080 | Порт API |
| `app.frontend_url` (`APP_FRONTEND_URL`) | да | `http://localhost:5173` | Адрес фронтенда для ссылок в письмах и редиректа после входа через Яндекс |
| `app.trusted_proxies` | | `[]` | Прокси, которым верим в `X-Forwarded-For` при подсчёте rate limit. См. [limitations.md](limitations.md#rate-limit-за-caddy) |
| `app.docs_enabled` | | `false` | Отдавать документацию API на `/api/v1/docs` |
| `db.url` (`DB_URL`) | да | | PostgreSQL |
| `db.migrate_url` (`DB_MIGRATE_URL`) | | `db.url` | Подключение для `migrate` и `rotate-crypto` |
| `redis.url` (`REDIS_URL`) | да | `redis://localhost:6379/0` | В проде с паролем |
| `nats.connection.url` (`NATS_CONNECTION_URL`) | | `nats://localhost:4222` | |
| `minio.endpoint`, `minio.access_key`, `minio.secret_key` | да | | MinIO. В проде dev-ключи запрещены |
| `minio.bucket` (`MINIO_BUCKET`) | | `linka-media` | В проде должен совпадать с маршрутом Caddy `/linka-media` |
| `minio.use_ssl` | | `false` | В проде `true`: бэкенд ходит в MinIO через домен |
| `jwt.secret` (`JWT_SECRET`) | да, от 32 символов | | Подпись токенов. Смена выкидывает из сессий всех пользователей |
| `crypto.aes_key` (`CRYPTO_AES_KEY`) | да | | Шифрование почты. Base64, ровно 32 байта |
| `crypto.hmac_key` (`CRYPTO_HMAC_KEY`) | да | | Хеш почты для поиска. Base64, от 32 байт, не равен AES-ключу |
| `yandex.client_id`, `yandex.client_secret`, `yandex.redirect_url` | для деплоя да | | Вход через Яндекс ID. Без ID или секрета маршруты входа отключаются |
| `smtp.host`, `smtp.port`, `smtp.username`, `smtp.password`, `smtp.from_email` | в проде да | `smtp.yandex.ru`, 587 | Почта. Для Яндекса, Gmail, Mail.ru адрес отправителя должен совпадать с логином |
| `smtp.daily_limit_alert` | | 300 | Порог алерта по числу писем в сутки, на отправку не влияет |
| `ttsapi.service_url` (`TTSAPI_SERVICE_URL`) | да | | Сервис озвучки |
| `pictures_bank.url` (`PICTURES_BANK_URL`) | если не локальный банк | `https://pictures.linka.su` | Внешний банк картинок, только https. В `config.prod.yml` пусто, значит в проде переменная обязательна |
| `feature_flags.local_bank` | | `false` | Локальный банк картинок, см. [picturebank/local-bank.md](picturebank/local-bank.md) |

## Авторизация

| Ключ | По умолчанию | Что это |
|---|---|---|
| `auth.access_token_ttl` | нет, задаётся в YAML (15m) | Срок access-токена |
| `auth.refresh_token_ttl` | нет, задаётся в YAML (720h) | Срок refresh-токена |
| `auth.verify_email_token_ttl` | нет, задаётся в YAML (24h) | Срок ссылки подтверждения почты |
| `auth.reset_password_token_ttl` | 1h | Срок ссылки сброса пароля |
| `auth.require_email_verification` | `false`, в проде `true` | Без подтверждения почты не войти |
| `auth.unverified_retention` | 168h | Через сколько удалять неподтверждённые регистрации |
| `auth.cookie_secure` | `false`, в проде `true` | Флаг `Secure` у cookie |
| `auth.bcrypt_cost` | 12 | |
| `auth.*_rate_limit` | см. `config.go` | Лимиты в минуту на пользователя. На IP — в 5 раз больше, глобально — в 100 |
| `profile.email_change_token_ttl` | 24h | Срок ссылки смены почты |

`jwt.access_ttl`, `jwt.refresh_ttl` (`JWT_ACCESS_TTL`, `JWT_REFRESH_TTL`) и
`auth.email_change_token_ttl` код не читает. Сроки токенов задаются ключами
`auth.*` выше.

## Отправка наборов на почту

| Ключ | По умолчанию | Что это |
|---|---|---|
| `pack_share.workers` | 2 | Число воркеров |
| `pack_share.poll_interval` | 500ms | Как часто воркер проверяет очередь |
| `pack_share.max_attempts` | нет, задаётся в YAML (5) | Попыток на задачу |
| `pack_share.daily_sends_per_user` | 10 | Писем в сутки на пользователя |
| `pack_share.daily_bytes_per_user` | 100 MiB | Объём в сутки на пользователя |
| `pack_share.max_attachment_bytes` | 15 MiB | Максимальный размер архива |
| `pack_share.send_retries`, `send_timeout`, `retry_backoff` | 3, 30s, 2s | Повторы SMTP |
| `pack_share.job_timeout` | 10m | Должен быть не меньше `send_retries × send_timeout + retry_backoff + 30s` |

## Озвучка

| Ключ | По умолчанию | Что это |
|---|---|---|
| `ttsapi.rate_limit` | 120 | Запросов к сервису озвучки в минуту |
| `ttsapi.max_concurrent` | 10 | Одновременных запросов |
| `ttsapi.voice_ttl` | 24h, не меньше 5m | Сколько кешировать список голосов |
| `ttsapi.timeout` | 30s | |
| `ttsapi.max_text_len` | 5000 | Длина текста |

Периоды фоновых задач (`cron.*`) описаны в [architecture.md](architecture.md#фоновые-задачи).

## Без значений по умолчанию

Эти ключи должны быть в YAML. В `config.dev.yml` и `config.prod.yml` они
заданы.

- `pack_share.max_attempts`: без него сервер не стартует.
- `auth.access_token_ttl`, `auth.refresh_token_ttl`,
  `auth.verify_email_token_ttl`, `media.batch_delete_limit`,
  `packs.batch_delete_limit`, `folders.batch_delete_limit`: проверки на старте
  нет. Без них сервер запустится с нулевым значением, и токены будут сразу
  просроченными.

## Не используются

`app.public_url`, `app.migrations_dir`, `openai.*`, `jwt.access_ttl`,
`jwt.refresh_ttl`, `auth.email_change_token_ttl`,
`nats.consumers.clamav.*`. Ключи остались от планов, которые не реализованы.
