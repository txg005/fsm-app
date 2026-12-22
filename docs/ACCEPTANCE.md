# Итоговая проверка первого этапа FSM

## Объём и границы вывода

Первый этап: Android-приложение инженера и собственный REST-сервер, уровень B с локальной работой и синхронизацией. Полный CRUD относится к локальным черновикам inspection_results; заявки создаются серверными demo seeds. Нет диспетчерской панели, регистрации, push, непрерывного GPS или автоматического слияния конфликтов.

Документ фиксирует выполненные проверки, пользовательские сообщения о ручном прогоне и ещё не проверенные сценарии. Успешная сборка не означает исполнения instrumentation tests или полной приёмки на физическом устройстве.

## Актуальный статус: main `2e92d14…`

После объединения PR №14–20 проверен exact main **`2e92d14c312bc532447174fc03ac71e68b6c1aa8`**: [итоговый CI run 51152562525](https://github.com/txg005/fsm-app/actions/runs/51152562525). Все 6 checks завершились успешно.

| Среда / источник | Фактический результат | Граница вывода |
| --- | --- | --- |
| CI Backend PostgreSQL | **9 unit + 17 integration**, 0 failures/errors/skips; `installDist` PASS | Hosted Linux + PostgreSQL 15.10 + контролируемые JVM fault/replay тесты (`PR #14`, `PR #16`); не физическое отключение питания |
| CI Android build | **25 JVM**, 0 failures/errors/skips; `lintDebug` + app/test APK PASS | Проверка сборки и JVM-тестов; не гарантия совместимости debug-подписи с локально установленным APK |
| CI Android regression & force-stop (API36) | **21 instrumentation**, 0 failures/errors/skips + **Process restart** (`seed=1 passed; verify=1 passed`) | Hosted API36/KVM; `am force-stop --user 0` без сети (offline proof), не низкоуровневый LMK и не все версии Android |
| CI Service HTTP E2E (API36, native PG16) | **Service E2E PASS** (реальный UI → `dataSync` FGS → Ktor/PG16 `160016` → `CLOSED` UI) | Одиночный позитивный сквозной прогон на hosted-эмуляторе; Worker изолирован задержкой для проверки именно Service |
| CI Interrupted Service cancel/retry E2E | **Interrupted Service E2E PASS** (реальный `ABANDON` и повтор с прежними ключами без дубликатов) | Контролируемое прерывание тестовым harness против реального Ktor/PG16; не полная матрица OEM-остановок |
| CI Permission UI & Photo Picker (API36) | **Permission UI PASS** (`started=2 passed=2`, без `-g`) | Реальный системный отказ GPS (`DENIED`) и отмена Photo Picker на API36/KVM; не проверяет реальный GPS-приёмник и камеру |

### Что добавилось после PR №12 (`c651a29…` → `2e92d14…`)

- **PR №14 & PR №16 (надёжность backend)**: добавлены тесты реального процесса Netty + PostgreSQL на потерю ответа после commit (точный replay по `operationId` без дубликатов) и падение JVM до SQL commit после записи фото (восстановление и очистка без дубликатов).
- **PR №15 (`force-stop` restart proof)**: двухфазный `ProcessRestartTest` в offline-эмуляторе подтвердил смену PID после `am force-stop`, сохранность локальных фото/Room и восстановление `RUNNING` → `PENDING` без дубликатов.
- **PR №18 & PR №19 (сквозные Service E2E)**: подтверждена реальная работа `SyncService` (`dataSync`, foreground-уведомление, обновление UI через Room/Flow) против живого Ktor/PostgreSQL 16 как в штатном проходе, так и при отмене/прерывании (`ABANDON`) с безопасным повтором.
- **PR №20 (реальные системные диалоги API36)**: подтверждён реальный отказ в системном диалоге геолокации (`LocationDto.missing("DENIED")`, сохранение черновика/фото/Outbox) и отмена нативного Photo Picker (`GLOBAL_ACTION_BACK` без искажения черновика). Для поиска обычной кнопки отказа `permission_deny_button` тест получает точный resource namespace установленного `PermissionController` через публичные API `PackageManager`/`Resources` (так как manifest package `com.google.android.permissioncontroller` отличается от resource namespace `com.android.permissioncontroller`).

**Это не all-acceptance PASS на физическом устройстве.** Реальная камера, реальный GPS-приёмник, физический телефон и прочие версии Android в облачном CI не проверяются.

## Предыдущая CI-точка: main `c651a29…`

После объединения PR9–12 проверен exact main **`c651a29c659f79baa3f39e5d8ef61d56300d0856`**: [итоговый CI run 39797634913](https://github.com/txg005/fsm-app/actions/runs/39797634913). Это evidence объединённого кода, не прогноз результата следующего docs PR.

| Среда / источник | Фактический результат | Граница вывода |
| --- | --- | --- |
| CI Backend PostgreSQL | **9 unit + 15 integration**, 0 failures/errors/skips; installDist PASS | Hosted Linux + PostgreSQL; HTTP testApplication, не Netty packet-drop/crash-kill |
| CI Android build | **25 JVM**, 0 failures/errors/skips; lint **0 errors**; app + test APK PASS | Число latest lint warnings не пересчитано; не гарантия APK upgrade |
| CI Android emulator | **21 instrumentation**, 0 failures/errors/skips, API36/KVM | 15 Room/media/engine + 6 lifecycle/Compose; одно hosted-device окружение, не физический телефон |

### Stage3: что добавилось и что действительно исправлено

- [Первый runtime run 39745307730](https://github.com/txg005/fsm-app/actions/runs/39745307730): 21 tests, 1 failure, 0 errors/skips. `savingRemainsTrueUntilEveryQueuedLocalWriteFinishes` дошёл до assertion «Saving must remain true while the latest local write is blocked»: первая запись уже сохранена, последняя ещё ожидает. Это реальный ранний сброс `saving`, не timeout fixture.
- Минимальный fix в FsmModel: счётчик pending saves вместо безусловного `saving=false` в каждом finally; editLock/Room сохранены, отмена пробрасывается, decrement выполняется в finally. Исходная регрессия не ослаблена. Итоговый merged run выше: **все21 GREEN**.
- Шесть lifecycle tests проверяют login/list/detail/form/close: landscape/IME, сохранение route/выбора и ввода при Activity recreation, локальную очередь записей, блокировки QUEUED и отображение Room ACK/CLOSED/ошибок. **Activity recreation — не process death. Room ACK вводится fixture-транзакцией: это Room → UI, не Service/upload/live-backend E2E.** Полной ручной матрицы это не заменяет.
- Четыре новые backend-регрессии PR12: одинаковые upload key/body в конкурентных запросах дают один photo/blob и точный receipt/replay; разные ключи одной фотографии сохраняют два receipts и общий server ref; после переназначения заявки старые собственные upload/close receipts и attached/staged photos недоступны прежнему инженеру; один operation UUID независимо работает в двух employee scopes. Проверяются HTTP-ответы, SQL counts/сохранённые receipts, приватные binary reads и bytes файлов. Client barrier не доказывает все DB interleavings; crash-kill/сетевой packet-drop этим не проверены.

**Не all-acceptance PASS.** Process-death и Netty packet-drop — ещё не проверенные продолжения, не результат этого run. Физический телефон, полная permission/Service/account-switch матрица остаются ниже. Подпись debug APK между средами может различаться; правила сохранности данных и signing ниже остаются в силе.

## Предыдущая CI-точка: main `0c3f0ed…`

Исторический автоматический результат — [CI run 39741466813](https://github.com/txg005/fsm-app/actions/runs/39741466813) на commit `0c3f0ed0e4e4ba630b4f1bb66e8d530d7808c292`. Все три job завершились успешно; report-gate annotations фиксируют фактически исполненные XML cases, а не только компиляцию APK.

| Среда / источник | Фактический результат | Граница вывода |
| --- | --- | --- |
| CI Backend PostgreSQL | 9 unit + 11 PostgreSQL integration; 0 failures/errors/skips; installDist PASS | Hosted Linux + disposable PostgreSQL; не Docker/Windows production |
| CI Android build | 25 JVM; 0 failures/errors/skips; lint 0 errors/19 warnings; app + test APK PASS | Не гарантия обновления установленного APK и не визуальная приёмка |
| CI Android emulator | **15 instrumentation tests реально исполнены**, 0 failures/errors/skips, API36/google_apis/x86_64, KVM | Room/media/engine, fixtures/mock HTTP; не live backend и не вся API/device-матрица |
| Windows — сообщение пользователя | Оба wrapper `--version`, backend `test installDist`, Android `testDebugUnitTest lintDebug assembleDebug` успешны | Ручное окружение пользователя, не Windows CI |
| Новый UI — сообщение пользователя | Эмулятор, engineer2: фото/GPS, 2 ACK, подтверждённое CLOSED | Один конкретный UI/API сценарий; не landscape/permission/lifecycle matrix |

Workflow/gate сохраняет в имени «14 baseline tests», но допускает дополнительные tests: исходные14 методов сохранены, EXIF regression расширен на8 orientations и добавлен no-EXIF case; actual total15. Android25 JVM =13 контрактных +12 UI-mapping tests. Подробности среды/команд/артефактов — [CI.md](CI.md); bootstrap/Windows — [BUILD-WINDOWS.md](BUILD-WINDOWS.md). CI не запускает environment-specific Netty smoke; его прежний успешный результат приведён ниже отдельно.

**Это не all-acceptance PASS.** На этой предыдущей точке Stage3 ещё не был выполнен; его последующие результаты приведены выше и не приписываются старому run. Короткий сценарий защиты — [DEMO.md](DEMO.md); прохождение сценария также записывается отдельно, а не выводится из наличия инструкции.

## История первого этапа (baseline до CI/UI/EXIF продолжения)

Ниже сохранены первоначальные версии и результаты: выражение «только скомпилированы» описывает **тот baseline**, не актуальный статус21 tests выше.

### Проверенные версии baseline

- Android PR #3: `9a7118cf373936e6ba16736e776238630c02816a`. Все 29 файлов сверены автором с локальными исходниками по Git blob SHA. QA сверил exact Git commit с проверенным снимком: 28/29 совпали, единственное ожидаемое отличие — README с результатами. Критичные исправления проверены через GitHub.
- Backend PR #2: финальный код/отчёт `6da898f6e5d52b62862178888c5c4ba26283bbf4`; multipart runtime fix — `cf0c5c8c7b806a372969c63f4c714f102636983b`.
- Контракт API v1.0, первоначальная заморозка: `88d8f3ed1444e4fade6ac71faa36e541b157eba1`.

### Автоматические проверки baseline

| Область | Фактически выполнено | Результат |
|---|---|---|
| Backend unit | 9 тестов | 0 failures/errors/skips |
| Backend integration | 11 тестов с настоящим PostgreSQL | 0 failures/errors/skips |
| Backend build | test, integrationTest, installDist с принудительным повтором задач | Exit 0 |
| Backend HTTP smoke | Настоящий Netty + PostgreSQL; реальный Ktor multipart, фото, close/replay, restart, auth/scoping/NUL | Exit 0 |
| Android JVM | 13 тестов | 0 failures/errors/skips |
| Android lint | lintDebug | 0 ошибок, 19 предупреждений |
| Android APK | assembleDebug и assembleDebugAndroidTest | Оба APK собраны, Exit 0 |
| Android instrumentation | 14 Room/media/engine tests | Только скомпилированы; НЕ выполнены |

XML-сводки тестов сверены координатором. Полные команды и условия запуска находятся в `android/README.md`, `backend/README.md`, `backend/VERIFICATION.md` и `backend/MULTIPART-INCIDENT.md`. Сборки в sandbox выполнялись последовательно с ограничением памяти и числа Gradle workers. Прерванные/неуспешные ранние запуски не засчитаны как успешные.

### Ручной прогон пользователя на первом этапе

Пользователь запускал backend через Docker Compose на Windows и установленный debug APK в Android-эмуляторе. Следующие результаты сообщены пользователем, а не получены автоматическим инструментальным тестом:

- Успешный запуск сервера, health check, вход engineer1 и получение списка заявок.
- CRUD локального черновика, заполнение и закрытие без сети, сохранность после повторного открытия приложения, отправка после восстановления связи.
- Отправка фотографии и закрытие заявки после server-only multipart fix. На присланном экране: revision 2, CLOSED, UPLOAD_PHOTO ACKED, CLOSE_WORK_ORDER ACKED, фото сохранено локально и upload подтверждён. Точная последовательность отдельных UI-нажатий в момент фонового завершения по скриншоту не устанавливалась.
- Переключение engineer1 -> engineer2 -> engineer1: пользователь подтвердил отсутствие данных первого инженера у второго и сохранность данных при обратном входе.

Эти сообщения подтверждают прохождение указанного демонстрационного сценария в окружении пользователя. Они не заменяют отдельные проверки всех разрешений, landscape, остановок ОС, утечек данных или конкурентных изменений.

## Исправленные дефекты и регрессии

1. Backend: NUL/непарные UTF-16 surrogates в комментарии больше не приводят к постоянной SQL-ошибке под видом retryable 503. До записи возвращается 422 VALIDATION_ERROR / result.comment / INVALID_FORMAT; проверены отсутствие бизнес-эффекта, повтор отклонённого ключа и успешный исправленный close.
2. Android: оба explicit resolve действия получают свежий canonical, проверяют идентичность/назначение/доступность/статус и требуют нового подтверждения при изменившейся версии. Неудачный GET не удаляет локальную работу.
3. Android: durable CONFLICT записывается атомарно до suspend HTTP; предусмотрено восстановление legacy QUEUED + terminal-CONFLICT. Старый shadow не считается свежим.
4. Android: недостоверный success response после dispatch означает UNKNOWN_OUTCOME с повтором того же operationId и frozen bytes, а не неповторяемый FAILED. Ошибки локального файла до отправки отделены.
5. Backend multipart: реальные Ktor 3.1.3 bytes до правки воспроизвели 400. Теперь необязательный одиночный per-part Content-Length принимается только при ASCII decimal, попадании в Long и точном равенстве фактическому числу bytes. Проверки двух частей, MIME, JPEG, hash, размеров, порядка и дубликатов сохранены. Реальная Ktor HTTP/PG-регрессия и Netty smoke прошли.

6. Android Stage3: реальный RED на очереди локальных сохранений устранён минимальным pending-count fix; неизменённый regression и остальные20 instrumentation cases прошли в итоговом merged run выше.

7. Android PR #20: разрешение namespace ресурсов `PermissionController` через публичные API для стабильного поиска `permission_deny_button` на API 36.

QA: все перечисленные блокирующие замечания закрыты в границах целевого review. Это не утверждение об отсутствии любых дефектов.

## Непроверенное и ограничения

- Облачный CI выполнил полный набор тестов (backend 9+17, Android 25 JVM + 21 ordinary + `force-stop` restart + Service E2E + interrupted Service E2E + permission/picker UI) на одном hosted-эмуляторе API 36 (`google_apis`, `x86_64`, KVM), но не на физическом телефоне и не на других версиях API.
- Физический Android-телефон: реальная съёмка камерой, получение реальных спутниковых/сетевых GPS-координат, Keystore на железе, FGS-таймауты (`onTimeout`) и ограничения конкретного производителя (OEM).
- Отдельные сценарии ручной матрицы: отказ `POST_NOTIFICATIONS` с последующей синхронизацией, одновременное переключение аккаунтов при активном Service и `location off` / `approximate` / `GPS timeout`.
- Docker: локальный запуск на Windows подтверждён пользователем; формальные контейнерные/volume durability tests, уничтожение питания, перезапуск хоста и потеря диска не выполнялись.
- Production TLS/reverse proxy, публичное развёртывание, нагрузка и исчерпывающий security/fuzz testing не проверены.
- Room schema v1: upgrade migration не заявляется. После аварии до callback камеры может остаться приватный scratch-файл без автоматического срока очистки.
- Foreground Service не гарантирует бессмертие процесса или отправку после force-stop. Очередь сохраняется, выполнение зависит от разрешённых Android условий запуска.

## Оставшаяся ручная матрица

Ниже — сводка матрицы приёмки после закрытия автоматических проверок `PR #14–20` на API 36/KVM. Для ручных прогонов записывать commit/APK origin, устройство/API, точные шаги, результат и evidence без секретов/точных координат. Подпись APK проверять отдельно; тестовые данные не сбрасывать ради результата.

| Проверка | Что считать успехом | Статус |
| --- | --- | --- |
| Portrait/landscape всех 5 основных экранов, IME/прокрутка | Кнопки/ошибки доступны, сохранённый ввод/выбранная заявка не теряются | CI: проверено на API36 (`LifecycleUiTest`); полная матрица устройств не пройдена |
| Activity recreation с сохранённым draft и при передаче | Сохранённые поля/фото/route согласованы; ACK/CLOSED не выдуман | CI: `LifecycleUiTest` + `ServiceE2ETest` (реальный Service + Ktor/PG16) PASS |
| Реальный process `force-stop`/reopen offline, затем Service retry | UUID/frozen bytes/local media сохранены; итоговое закрытие одно | CI: `ProcessRestartTest` (API36 `am force-stop`) PASS + пользовательский прогон |
| Cancel/Home/возврат, notifications denied, FGS ограничения | Нет false ACK, отмена передачи не отменяет close; продолжение только допустимым ОС способом | CI: прерванный Service cancel/retry (`PR #19`) PASS; отказ `POST_NOTIFICATIONS` и FGS `onTimeout` вручную/отдельно |
| GPS denied/approximate/disabled/timeout + camera/picker cancel | Честный MISSING либо свежий fix, фото/результат не теряются | CI: реальный GPS `DENIED` и Photo Picker cancel (`PR #20`) PASS; `approximate`/`disabled`/`timeout`/камера на реальном железе — вручную |
| Account switch во время pending/Service, auth expiry | Нет чужих данных/отправки, повторный вход тем же пользователем сохраняет очередь | Межаккаунтный user report есть + backend scope/replay тесты PASS; конкурентная матрица в UI не пройдена |
| Физический телефон/OEM background и реальные камера/GPS | Согласованный сценарий на записанной модели/API | Не выполнено |

## Debug APK и повторяемая демонстрация

`applicationId=com.fsm`, baseline versionCode1/versionName1.0; совпадение package/version **не означает** совпадение сертификата. Между средами debug-подпись уже различалась. CI создаёт свои debug artifacts без обещания обновить установленное приложение. До установки сравнить signing certificate/package/version; при несовпадении остановиться, не uninstall/clear data. Сохранять один стабильный локальный debug keystore в приватном профиле того же build-окружения разумно для дальнейших локальных обновлений; не коммитить/публиковать keystore, пароли и private keys, не переносить их в CI artifacts. Инструкция не требует экспорта приватного ключа.

## Продолжение работы

После объединения PR использовать main как общую исходную ветку, а дальнейшие изменения выполнять отдельными feature/fix ветками. Секреты и реальные пользовательские данные в репозиторий не добавлять. Новые проверки записывать отдельно с окружением, командами, фактическим результатом и ограничениями.
