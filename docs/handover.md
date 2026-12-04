# Передача проекта

Чек-лист для передачи бэкенда команде заказчика.

## Документация

| Что | Где |
|---|---|
| Архитектура и компоненты | [architecture.md](architecture.md) |
| Локальный запуск, тесты, генерация кода | [development.md](development.md) |
| Деплой и CI/CD | [ops/deploy.md](ops/deploy.md) |
| Бэкапы и восстановление | [ops/backup-runbook.md](ops/backup-runbook.md) |
| Настройки и переменные окружения | [configuration.md](configuration.md) |
| Секреты и ротация ключей | [security/secrets-and-key-rotation.md](security/secrets-and-key-rotation.md) |
| API | [api/openapi.yaml](api/openapi.yaml), на сервере `/api/v1/docs` |
| Известные ограничения | [limitations.md](limitations.md) |
| Совместимость с Linka Looks | [compatibility/linka-looks](compatibility/linka-looks) |
| Банк картинок | [picturebank](picturebank) |

## Что должно быть у заказчика

- **Репозиторий на GitHub** с доступом к GHCR, окружением `production` и
  правилами ветки `main` (обязательная проверка «Required PR checks»). Список
  secrets и variables: [ops/deploy.md](ops/deploy.md#настройки-github).
- **Сервер** Linux с Docker Compose и пользователем для деплоя по SSH.
- **Домен** с A-записью на сервер и почтой для Let's Encrypt.
- **Приложение Яндекс ID** с callback
  `https://<домен>/api/v1/auth/yandex/callback`.
- **Почтовый ящик для SMTP.** Для Яндекс 360 логин и адрес отправителя должны
  совпадать.
- **Сервис озвучки** и **банк картинок.** Сейчас это внешние сервисы Линки
  (`tts.linka.su`, `pictures.linka.su`) без ключей доступа. Нужно подтвердить,
  что они останутся доступны, или включить локальный банк картинок.
- **Хранилище для бэкапов** вне сервера. Текущая схема не переживает потерю
  сервера или диска, см. [ops/backup-runbook.md](ops/backup-runbook.md).
- **Куда слать алерты**, если они нужны. См. [ops/deploy.md](ops/deploy.md#мониторинг).

OpenAI не нужен: интеграция не реализована.

## Что поменять при переезде

- В `config/config.prod.yml` прописан текущий домен в `app.public_url`,
  `app.frontend_url`, `yandex.redirect_url` и `cors.allow_origins`. Заменить на
  домен заказчика или задавать через переменные окружения (`APP_FRONTEND_URL`,
  `YANDEX_REDIRECT_URL`, `CORS_ALLOW_ORIGINS`).
- `CODEOWNERS` указывает на аккаунт ревьюера исполнителя. Заменить на команду
  заказчика.
- Сгенерировать новые секреты (`JWT_SECRET`, `CRYPTO_AES_KEY`,
  `CRYPTO_HMAC_KEY`, пароли PostgreSQL, Redis, MinIO, Grafana) и положить в
  окружение `production`.
  - На чистой базе ключи просто генерируются заново.
  - Если переносятся текущие данные, ключи шифрования почты (`CRYPTO_AES_KEY`,
    `CRYPTO_HMAC_KEY`) меняются только через ротацию
    ([security/secrets-and-key-rotation.md](security/secrets-and-key-rotation.md)),
    иначе почты пользователей не расшифруются.
- В истории git есть старые ключи, которые когда-то попали в репозиторий. Их
  отпечатки перечислены в
  [security/secrets-and-key-rotation.md](security/secrets-and-key-rotation.md#historical-exposure-inventory),
  а деплой отказывается работать с ними. Если репозиторий передаётся с историей,
  эти значения нельзя использовать нигде.

## Перенос данных

Если заказчик забирает текущие данные:

1. Остановить бэкенд и снять дамп PostgreSQL и копию бакета MinIO по
   [ops/backup-runbook.md](ops/backup-runbook.md).
2. Восстановить на новом сервере.
3. Перенести `CRYPTO_AES_KEY` и `CRYPTO_HMAC_KEY` без изменений, затем при
   желании провести ротацию.
4. Пользователей нужно будет заново залогинить, если меняется `JWT_SECRET`.

Если старт с чистой базы — миграции применятся при первом деплое.
