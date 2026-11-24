# ДЗ 3. Docker

HTTP-сервис со счётчиком. `GET /` показывает значение, `POST /increment` увеличивает его на 1.

Собрал образ и запустил контейнер с приветствием `test`.

```bash
docker build -t hw3 .
docker run -d --name hw3 -p 18080:8000 -e GREETING=test hw3
curl localhost:18080/
curl -X POST localhost:18080/increment
docker logs hw3
```

Первый запрос вернул `count: 0`, после `POST` стало `1`.

```text
2026-11-24 16:33:28,907 listening port=8000 storage=sqlite
2026-11-24 16:33:34,756 http 172.17.0.1 "GET / HTTP/1.1" 200 -
2026-11-24 16:33:42,943 http 172.17.0.1 "POST /increment HTTP/1.1" 200 -
```

После проверки удалил контейнер командой `docker rm -f hw3`.

Запустил приложение через Compose. База SQLite хранится в томе `sqlite-data`. Порт (`APP_PORT`) и приветствие (`GREETING`) можно поменять в `.env`. Пример настроек лежит в `.env.example`.

```bash
docker compose -f compose.sqlite.yaml up -d
curl -X POST localhost:18080/increment
docker compose -f compose.sqlite.yaml down
docker compose -f compose.sqlite.yaml up -d
curl localhost:18080/
docker compose -f compose.sqlite.yaml down
```

После `POST` счётчик был `2`. Пересоздал контейнер, сделал `GET /` и снова получил `2`.

Подключил Redis по адресу `redis://redis:6379/0`. Включил AOF, данные лежат в томе `redis-data`. Добавил healthcheck для приложения и Redis. Наружу открыт только порт приложения.

```bash
docker compose up -d
curl -X POST localhost:18080/increment
curl -X POST localhost:18080/increment
docker compose down
docker compose up -d
curl localhost:18080/
```

Два `POST` вернули `1` и `2`. После пересоздания контейнеров `GET /` снова вернул `2`.

```bash
docker compose stop redis
curl -i localhost:18080/healthz
curl -i localhost:18080/readyz
curl -i -X POST localhost:18080/increment
```

Пока Redis был выключен, `/healthz` вернул `200`, а `/readyz` и `POST /increment` вернули `503`.

```bash
docker compose start redis
curl localhost:18080/
curl -X POST localhost:18080/increment
```

Запустил только Redis. Приложение подхватило подключение без перезапуска. `GET /` вернул `2`, следующий `POST` — `3`.
