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
