# Обо мне

Пишу на Python Telegram-ботов и API для записи. Больше всего интересуют сценарии, где бот должен понять, что ответить по базе знаний, а когда передать разговор человеку.

## Кейсы

### [ai-support-platform](cases/ai-support-platform/README.md)

Бот-магазин объединяет ответы по базе знаний, запись на услуги и передачу сложных обращений оператору. Исходный проект развёрнут в Docker на VPS в Yandex Cloud.

Для просмотра кода есть отдельная [демонстрационная реализация](https://github.com/Daniilbyr/ai-support-platform). В ней поиск работает на BM25, а исходящие сообщения проходят через очередь в базе. Это код демо, исходники развёрнутого проекта здесь не опубликованы.

![Локальное демо обработки обращения](https://raw.githubusercontent.com/Daniilbyr/ai-support-platform/main/docs/media/ai-support-demo.gif)

[Запись MP4](https://github.com/Daniilbyr/ai-support-platform/blob/main/docs/media/ai-support-demo.mp4) · [Пример недельного отчёта на тестовых данных](https://github.com/Daniilbyr/ai-support-platform/blob/main/docs/weekly-report-example.md)

В демо прошли 12 автоматических тестов. Замеров по обращениям реального проекта у меня здесь нет, поэтому экономию времени и конверсию не указываю.

### [Telegram Knowledge Assistant](https://github.com/Daniilbyr/telegram-knowledge-assistant)

Отдельный бот с поиском по JSON-базе и подключением к API записи. Поиск считает совпадения слов с весами TF-IDF. Это простой способ посмотреть, какие статьи выбраны, но синонимы без общих слов он может пропустить.

### [Booking Service API](https://github.com/Daniilbyr/booking-service-api)

Небольшой сервис для создания и отмены записей. Активный слот проверяет уникальный индекс базы. После отмены запись остаётся в истории, а слот снова доступен.

FastAPI · SQLAlchemy · PostgreSQL. Для локальных тестов используется SQLite.

### [Telegram Mini App](cases/tma-cabinet-demo/README.md)

- Экран кабинета и настройки на React и TypeScript
- MainButton, BackButton и реакция на тему Telegram
- Локальная имитация Telegram и API для просмотра интерфейса

## Как я работаю

Обсуждаем сценарии и то, что будет считаться готовым результатом. После разработки передаю код, пример конфигурации и инструкцию по запуску. Условия поддержки фиксируем отдельно.

## Известные ограничения демо

В AI Support Platform поиск идёт по словам, поэтому синонимы могут остаться без ответа. В Booking Service API слот задаётся временем начала, длительность услуги не учитывается. Подробнее об ограничениях и запуске написано в README каждого проекта.

[Предложение для бизнеса](offers/inbound-support.md) · [Шаблон кейса](templates/portfolio_readme.md) · [Написать в Telegram](https://t.me/xarpback)
