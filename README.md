# Край сервера

Один Caddy на портах 80 и 443 и две сети, общие для всех compose на этой машине.

- `edge` — создаётся здесь. Сюда входят только то, что открыто снаружи: вход проекта (`project`) и Grafana (`grafana`).
- `observability` — создаётся в `demo_monitoring`. Prometheus, Loki и Alloy проектов. С хоста эти порты не публикуются.

Postgres, Redis и хранилище файлов остаются в compose проекта. Общий инстанс базы связал бы независимые проекты одной миграцией и одним падением.

## Порядок запуска

```bash
cd demo_infrastructure && docker compose up -d
cd demo_monitoring && docker compose up -d
cd fast_api_test && docker compose up -d --build
cd my-app && docker compose up -d --build
```

Локально сайт — http://localhost/ и http://&lt;ip-ноутбука&gt;/. Grafana — http://monitor.localhost/. С телефона в Wi-Fi имя `monitor.localhost` не резолвится, дашборды открывают на ноутбуке.

На сервере в `.env` задают `PROJECT_SITE=project.devlinks.ru` и `MONITOR_SITE=monitor.devlinks.ru`. A-запись `*` зоны `devlinks.ru` указывает на IP этой машины.

Останавливать этот compose лучше через `docker compose stop`. `docker compose down` пытается удалить сеть `edge`, пока к ней подключены другие проекты. Сеть `observability` так же снимает `down` в `demo_monitoring`.
