# DiskAPI

Backend API для загрузки и управления файлами и папками на ASP.NET Core 9.

## Возможности

- Модульный монолит с модулями Access, Files и Users.
- Cookie-аутентификация, роли, PBKDF2-хеширование паролей и постепенная миграция старых SHA-1-хешей.
- Управление сессиями: просмотр и отзыв активных сессий.
- Загрузка и проверка файлов, локальное хранилище, потоковое скачивание и HTTP range-запросы.
- Корзина с восстановлением файлов и папок, автоматическая очистка по сроку хранения.
- Пагинация, поиск и сортировка файлов и папок.
- PostgreSQL и EF Core migrations.
- Ограничение частоты входа, health/readiness endpoints, метрики Prometheus и структурированные логи.
- Интеграционные и модульные тесты; CI для сборки, тестов, анализа зависимостей и Docker image.

## Архитектура

```mermaid
flowchart TB
    Client[HTTP clients] --> API[ASP.NET Core API]
    API --> Access[Access module]
    API --> Files[Files module]
    API --> Users[Users module]
    API --> Common[Shared contracts and middleware]
    Access --> DB[(PostgreSQL)]
    Files --> DB
    Files --> Storage[Local file storage]
    Users --> DB
```

Код разделён по зонам ответственности. App собирает приложение и инфраструктуру, Common содержит общие контракты и middleware, а бизнес-функции сгруппированы по модулям.

## Структура

- src/App — точка входа, конфигурация, база данных, миграции и файловое хранилище.
- src/Common — общие DTO, абстракции, middleware и метрики.
- src/Modules/Access — аутентификация и сессии.
- src/Modules/Files — файлы, папки и запросы к ним.
- src/Modules/Users — управление пользователями.
- tests/DiskApi.Tests — модульные и HTTP integration tests через TestServer.

## Быстрый запуск

Требуются .NET 9 SDK для локальной разработки и Docker Compose v2 для запуска всего стека.

    docker compose up --build

После запуска:

- Swagger UI: http://localhost:8080/st/swagger
- Liveness: http://localhost:8080/st/health/live
- Readiness PostgreSQL: http://localhost:8080/st/health/ready
- Метрики Prometheus: http://localhost:8080/st/metrics

В Development-окружении при первой инициализации базы создаётся администратор admin с паролем admin123. Эти учётные данные предназначены только для локальной демонстрации. Задайте ADMIN_LOGIN, ADMIN_PASSWORD и ADMIN_EMAIL через переменные окружения для собственного окружения.

Остановить контейнеры можно командой:

    docker compose down

Чтобы удалить также данные PostgreSQL, используйте docker compose down -v. Эта команда удаляет локальный том базы данных.

Для запуска приложения вне Docker сначала поднимите PostgreSQL:

    docker compose -f docker-compose.dev.yml up -d
    dotnet run --project src/App/App.csproj

Приложение применяет ожидающие EF Core migrations при старте. Строка подключения задаётся параметром конфигурации ConnectionStrings__DefaultConnection.

## API

Базовый путь по умолчанию — /st. Его можно изменить параметром BASE_PATH.

| Назначение | Endpoint |
|---|---|
| Вход и создание cookie-сессии | POST /st/api/v1/access/authentificate |
| Смена пароля | POST /st/api/v1/access/change-password |
| Активные сессии | GET /st/api/v1/access/sessions |
| Отзыв одной или всех сессий | DELETE /st/api/v1/access/sessions/{id} и DELETE /st/api/v1/access/sessions |
| Файлы и корзина | /st/api/v1/files |
| Папки и корзина | /st/api/v1/files/folders |
| Загрузка и скачивание | /st/api/v1/upload/files |
| Пользователи | /st/api/v1/users |

Swagger содержит схемы запросов, ответов и параметры авторизации. JSON API использует snake_case для имён свойств.

## Проверки

    dotnet test src/App/App.sln --configuration Release
    dotnet build src/App/App.sln --configuration Release

CI workflow запускает сборку, форматирование выбранных участков кода, анализаторы, тесты, аудит NuGet-зависимостей и сборку Docker image.

## Конфигурация

Основные параметры задаются через appsettings или переменные окружения:

| Параметр | Назначение |
|---|---|
| ConnectionStrings__DefaultConnection | Строка подключения к PostgreSQL |
| BASE_PATH | Префикс URL приложения; по умолчанию /st |
| ADMIN_LOGIN, ADMIN_PASSWORD, ADMIN_EMAIL | Начальная учётная запись администратора |
| SENTRY_DSN | Необязательная отправка ошибок в Sentry |
| LOG_LEVEL | Уровень интеграции логирования с Sentry |

Compose-файлы содержат локальные Development-настройки PostgreSQL. Не используйте их пароли и начальные учётные данные при развёртывании в публичной среде.

Дополнительные замечания по безопасности и подготовке развёртывания описаны в [SECURITY.md](SECURITY.md). План дальнейшего развития проекта: [PROJECT_ROADMAP.md](PROJECT_ROADMAP.md).
