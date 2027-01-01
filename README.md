
# ApiCiRest — Автоматизированное тестирование API

[![API Tests](https://github.com/ArtemShilov-lab/ApiCiRest/actions/workflows/gradle.yml/badge.svg)](https://github.com/ArtemShilov-lab/ApiCiRest/actions/workflows/gradle.yml)

## О проекте

Проект предназначен для автоматизированного тестирования REST API учебного приложения Mobile Bank.

В рамках проекта реализованы проверки API с использованием REST Assured и валидация ответов сервера по JSON Schema.

## Используемые технологии

- Java 11
- Gradle
- JUnit 5
- REST Assured
- JSON Schema Validator
- GitHub Actions

## Автоматизация тестирования

GitHub Actions автоматически запускает тесты при:
- Push в ветку main.
- Создании Pull Request в ветку main.

По результатам выполнения формируется HTML-отчёт о тестировании.

## Локальный запуск

1. Запустить учебный сервис:

   `java -jar ./artifacts/app-mbank.jar`

2. Запустить тесты:

   `./gradlew clean test --no-daemon --max-workers=1`

## Отчёты

HTML-отчёт доступен после выполнения тестов:

`build/reports/tests/test/index.html`
