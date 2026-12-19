# Стек мониторинга (Практическая работа № 14)

Конфигурация Docker Compose для сбора и визуализации метрик VM и Docker-контейнеров (Prometheus, Grafana, Node Exporter, cAdvisor).

## Запуск на сервере
1. Скопировать `compose.yml`, `prometheus.yml`, `datasources.yml` на VM в `~/monitoring/`.
2. Запустить стек: `sudo docker compose up -d`.
3. Открыть SSH-туннель с хоста на порты `9090` и `3000`.
4. Импортировать дашборд из `dashboard.json` в Grafana.
