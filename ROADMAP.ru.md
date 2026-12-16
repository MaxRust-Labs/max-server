[English](ROADMAP.md) · [Русский](ROADMAP.ru.md) · [Все планы](https://github.com/MaxRust-Labs/.github/blob/main/ROADMAP.ru.md) · [Milestone 0.2.0](https://github.com/MaxRust-Labs/max-server/milestone/1)

# max-server · 0.2.0

Выпустить self-hosted сервер с тестовыми экземплярами без панели.

Ссылки в таблице ведут к задачам GitHub. Номера обозначают плановые версии до выпуска тегов.

| Версия | Работа | Критерии готовности |
|---|---|---|
| [0.1.0](https://github.com/MaxRust-Labs/max-server/issues/1) | Подготовить Axum, Tokio, настройки и журналирование без секретов | Проверить запуск, /health, /ready и ошибку конфигурации |
| [0.1.1](https://github.com/MaxRust-Labs/max-server/issues/2) | Определить ClientBackend, возможности, общие события и ошибки внутри сервера | Сервер сообщает об отсутствии функции у выбранного протокола |
| [0.1.2](https://github.com/MaxRust-Labs/max-server/issues/3) | Реализовать создание, перечисление и удаление экземпляров | Удаление одного экземпляра не затрагивает сессии и события другого |
| [0.1.3](https://github.com/MaxRust-Labs/max-server/issues/4) | Смоделировать Mobile и Web с разными возможностями | Два экземпляра работают офлайн, API явно сообщает о тестовом режиме |
| [0.1.4](https://github.com/MaxRust-Labs/max-server/issues/5) | Описать /v1/version, /v1/instances, состояние и возможности в OpenAPI 3.1 | Проверить /openapi.json, CRUD экземпляров в пределах заявленных операций и отказ без API-ключа |
| [0.1.5](https://github.com/MaxRust-Labs/max-server/issues/6) | Добавить SQLite и миграции конфигурации | Перезапуск сохраняет настройки, удалённые экземпляры не появляются снова |
| [0.1.6](https://github.com/MaxRust-Labs/max-server/issues/7) | Описать WebSocket и подписанные вебхуки с примерами | Проверить тестовые события по схемам. Доставка запланирована на 0.4 и 0.5 |
| [0.1.7](https://github.com/MaxRust-Labs/max-server/issues/8) | Подготовить отдельные адаптеры Mobile и Web за Cargo features | Собрать mobile, web и оба вместе. Каждый одиночный вариант исключает вторую библиотеку |
| [0.1.8](https://github.com/MaxRust-Labs/max-server/issues/9) | Подготовить Dockerfile, Compose и руководство запуска | Чистая установка запускает тестовый сервер через docker compose up и сохраняет данные |
| [0.2.0](https://github.com/MaxRust-Labs/max-server/issues/10) | Выпустить self-hosted сервер с тестовыми экземплярами без панели | Проверить изоляцию, авторизацию и соответствие OpenAPI. Реальные подключения запланировать на 0.3 |

Связанные задачи · [max-rust#5](https://github.com/MaxRust-Labs/max-rust/issues/5) · [max-web#7](https://github.com/MaxRust-Labs/max-web/issues/7) · [max-sdks#2](https://github.com/MaxRust-Labs/max-sdks/issues/2)

## Если MAX изменился

Планируем ежедневно проверять публичные версии Mobile и Web и запускать офлайн-тесты через [MAX Watch](https://github.com/MaxRust-Labs/.github/issues/3). Сервер может измениться без обновления клиента. Перед релизом и после сообщений о сбоях проверяем работу с аккаунтом вручную. Данные аккаунта в CI не передаём.

Каждый подтверждённый сбой закрепляем регрессионным тестом. Срочное исправление получает ближайший свободный номер патча затронутого проекта. Сдвигаем плановые номера в обеих версиях документа и в задачах, переносим исправление в main. Теги не переиспользуем.
