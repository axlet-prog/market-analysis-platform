# market-analysis-platform

## Стек

Java 25, Spring Boot 4.1.4, Spring MVC для HTTP и Spring Boot Actuator для проверки состояния сервиса. Сборка — Gradle Wrapper с Kotlin DSL.

## Локальный запуск

Установите JDK 25 и выполните из корня проекта:

```bash
./gradlew bootRun
```

В Windows PowerShell используйте `.\gradlew.bat bootRun`.

После запуска откройте [страницу состояния сервиса](http://localhost:8080/actuator/health). При успешном запуске она вернёт `{"status":"UP"}`. Чтобы остановить сервис, нажмите Ctrl+C в терминале.

## Локальная PostgreSQL

### Первоначальная настройка окружения

Установите Docker с поддержкой Docker Compose и запустите Docker. Выполняйте команды из корня проекта. Если файла `.env` ещё нет, скопируйте шаблон:

```bash
cp .env.example .env
```

В PowerShell используйте `Copy-Item .env.example .env`. В файле `.env` задайте пользователя (`POSTGRES_USER`), пароль (`POSTGRES_PASSWORD`) и порт на компьютере (`POSTGRES_PORT`). В шаблоне указан порт `5431`. При первом запуске PostgreSQL создаст базу `market_analysis` и пользователя с указанным паролем.

### Запуск PostgreSQL

```bash
docker compose up -d --wait postgres
```

Команда запустит PostgreSQL 18 в фоне и дождётся успешной проверки готовности.

### Подключение к БД

В клиенте БД укажите хост `localhost`, порт из `POSTGRES_PORT`, базу `market_analysis` и учётные данные из `.env`. Если `POSTGRES_PORT` пуст или отсутствует, используйте порт `5432`.

Открыть `psql` внутри контейнера можно без установки клиента на компьютер:

```bash
docker compose exec postgres sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
```

Для выхода из `psql` введите `\q`.

### Остановка контейнера

```bash
docker compose stop postgres
```

Данные сохранятся в томе `postgres-data`. Для продолжения работы повторите команду запуска.

### Полное удаление локальной БД вместе с данными

**Команда удалит контейнер и том `postgres-data` со всеми данными локальной БД.** При следующем запуске PostgreSQL создаст базу заново с учётными данными из `.env`.

```bash
docker compose down --volumes
```
