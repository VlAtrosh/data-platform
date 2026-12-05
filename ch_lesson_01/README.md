# Развертывание стенда ClickHouse

Стенд справочника по ClickHouse с базами для МДК.04.01 «Разработка и защита баз данных».

## Выполненные шаги

1. Клонирован репозиторий:
git clone https://github.com/MaximBytecamp/clickhouse-practice.git
cd clickhouse-practice

2. Запуск контейнеров:
docker compose up -d

3. Подключение к серверу ClickHouse под пользователем student:
docker compose exec clickhouse clickhouse-client --user student --password student

4. База данных shop успешно загружена и доступна для запросов. Проверено запросом:
SELECT count() FROM shop.products;
Результат: 21 строка.

5. Базы shop, web и iot созданы. Таблица web.events находится в процессе заполнения (требует дополнительной памяти на этапе seed). При необходимости вернуть базы в исходное состояние можно выполнить:
docker compose run --rm reset

6. Доступ к веб-клиенту:
URL: http://localhost:8123/play
Логин: student
Пароль: student

## Примечание
Для полноценной загрузки таблицы web.events (10 324 592 строки) может потребоваться увеличить лимит оперативной памяти для контейнера ClickHouse (например, добавить mem_limit: 4g в docker-compose.yml).
