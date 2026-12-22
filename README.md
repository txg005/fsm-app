# FSM App

Система учёта полевых работ: Android-приложение инженера и REST-сервер.

## Состав

- `android/`: Kotlin, Jetpack Compose, Room, Coroutines/Flow, Ktor client; локальные черновики, фото/GPS, durable Outbox, Foreground Service и журнал.
- `backend/`: Kotlin/Ktor, PostgreSQL, авторизация, приватное хранение фото, атомарное закрытие заявок и идемпотентность.
- `compose.yaml`: сервер и PostgreSQL для локального запуска.

## Запуск

- [Сервер, переменные окружения и Docker Compose](backend/README.md)
- [Android: сборка, эмулятор, разрешения и демонстрационный сценарий](android/README.md)
- [Итоговая проверка и остающиеся ограничения](docs/ACCEPTANCE.md)
- [Демонстрация за 5–10 минут и её предусловия](docs/DEMO.md)
- [Windows: JDK, wrapper и Android Studio](docs/BUILD-WINDOWS.md)
- [CI: команды, артефакты и границы покрытия](docs/CI.md)

Для первой настройки создайте локальный `.env` из `.env.example`, **только если `.env` ещё нет**, и замените заглушки. Существующий `.env` не перезаписывать. Затем выполните из корня:

```sh
docker compose config --quiet
docker compose up --build -d
```

Проверка сервера: `http://127.0.0.1:8080/health` должна вернуть `ok`. Android-эмулятор использует `http://10.0.2.2:8080`. Для физического телефона нужен отдельный доступный адрес или настроенный USB-туннель. Локальный HTTP — только для разработки; внешнее развёртывание требует HTTPS.

Не публикуйте `.env`, пароли или токены. `docker compose config` без `--quiet` может вывести подставленные секреты. `docker compose down -v` удаляет демонстрационные данные и фото.

## Статус проверки

Актуальная проверенная точка `main`: **`2e92d14c312bc532447174fc03ac71e68b6c1aa8`** (после объединения PR №1–20). [Итоговый CI run 51152562525](https://github.com/txg005/fsm-app/actions/runs/51152562525) прошёл все 6 проверок без ошибок и пропусков:
- **Backend PostgreSQL**: **9 unit + 17 PostgreSQL integration**, `installDist` PASS (включая проверки потери ответа Netty и pre-commit crash recovery).
- **Android SDK36 build and lint**: **25 JVM**, `lintDebug`, `assembleDebug`, `assembleDebugAndroidTest` PASS.
- **Android 21-case regression & process restart (API36/KVM)**: **21 instrumentation test** + две раздельные фазы `am force-stop` (`seed=1 passed; verify=1 passed`, сохранение PID/очереди/фото).
- **Android Service real HTTP & live UI (API36, native PG16)**: два сквозных прогона с настоящим `dataSync` Foreground Service и реальным Ktor/PostgreSQL 16 — обычный сценарий закрытия и прерывание (`ABANDON`) с повтором без дубликатов.
- **Android real permission denial & Photo Picker cancellation (API36)**: `started=2 passed=2`, свежая установка без `-g` — реальный отказ системного диалога геолокации (`DENIED` без потери черновика/фото и с постановкой в `QUEUED`) и отмена нативного Photo Picker.

Подробная история проверок, Stage3/Stage4 evidence и сохранённый baseline — в [ACCEPTANCE.md](docs/ACCEPTANCE.md).

Отдельно пользователь сообщил об успешных Windows wrapper `--version` для обоих проектов, backend `test installDist`, Android unit/lint/debug APK и эмуляторном сценарии нового UI: engineer2, фото/GPS, два ACK и подтверждённое CLOSED. Это пользовательские сообщения, **не автоматическая Windows/device-матрица**.

Остаётся за рамками облачного CI: физический Android-телефон (реальная камера, реальный GPS, OEM-политики FGS и Keystore), прочие версии API/экраны, отказ `POST_NOTIFICATIONS`/таймаут FGS, переключение аккаунтов во время активной передачи, долговечность Docker volumes и production HTTPS. CI APK не обещает обновление уже установленного APK: debug-подписи разных сред могут различаться; не удаляйте приложение/данные для обхода несовпадения. Условия повторной демонстрации и сохранности данных — в [DEMO.md](docs/DEMO.md).

## Документы проекта

- [Правила разработки](CLAUDE.md)
- [Задание и объём первого этапа](docs/TASK.md)
- [Согласованные решения](docs/DECISIONS.md)
- [Порядок работы команды агентов](AGENTS.md)
- [Архитектура](docs/architecture.md)
- [API v1.0](docs/api-contract.md)
- [План реализации](docs/implementation-plan.md)
- [Матрица проверок](docs/acceptance-and-risks.md)
