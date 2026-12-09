# demo_infrastructure

Граничный прокси Caddy на портах 80 и 443 и общие сети для compose на хосте.

- `edge` — создаётся этим compose. В сеть входят только публикуемые сервисы: вход приложения (`project`) и Grafana (`grafana`).
- `observability` — создаётся в `demo_monitoring`. Prometheus, Loki и Alloy сервисов. Порты этих сервисов на хост не публикуются.

Postgres, Redis и файловое хранилище разворачиваются в compose соответствующего приложения.

## Порядок запуска

```bash
cd demo_infrastructure && docker compose up -d
cd demo_monitoring && docker compose up -d
cd fast_api_test && docker compose up -d --build
cd demo-react && docker compose up -d --build
```

В локальной среде интерфейс доступен по http://localhost/. Grafana — по http://monitor.localhost/.

В промышленной среде в `.env` задаются `PROJECT_SITE=project.devlinks.ru` и `MONITOR_SITE=monitor.devlinks.ru`. A-запись `*` зоны `devlinks.ru` указывает на IP хоста.

Для остановки используется `docker compose stop`. Команда `docker compose down` удаляет сеть `edge` при подключённых к ней проектах. Сеть `observability` удаляется командой `down` в `demo_monitoring`.
