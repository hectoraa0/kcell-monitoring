# Kcell Monitoring

Стенд мониторинга nginx для Kcell Winter Camp. Nginx отдаёт статическую страницу и внутреннюю статистику через `stub_status`. Exporter преобразует статистику в метрики. Prometheus собирает их каждые 15 секунд и хранит 7 дней. Grafana автоматически загружает дашборд из файлов проекта.

| Сервис | Адрес |
|---|---|
| Nginx | http://localhost:8080 |
| Nginx Exporter | `nginx-exporter:9113`, внутри Docker-сети |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |

## Локальный запуск

Требуется Docker с Compose. На Windows я запускал команды в Ubuntu через WSL2.

```bash
git clone https://github.com/hectoraa0/kcell-monitoring.git
cd kcell-monitoring
cp .env.example .env
nano .env
docker compose up -d --build --wait
```

В `.env` задай `GRAFANA_ADMIN_PASSWORD`. Логин Grafana — `admin`. Для Prometheus и Grafana используются именованные volumes. Обычный `docker compose down` сохраняет их.

## GitHub Actions

Для nginx, Prometheus и Grafana настроены отдельные workflows. Пуш в `main` запускает workflow только при изменениях в каталоге соответствующего сервиса. Runner проверяет конфигурацию, собирает образ с тегом из восьми символов SHA, обновляет один сервис через `docker compose up --no-deps` и проверяет HTTP-ответ после деплоя.

Для регистрации открой **Settings → Actions → Runners → New self-hosted runner** и выбери Linux x64. Выполни команды скачивания и проверки архива со страницы GitHub, затем выполни следующие команды в папке runner:

```bash
tar xzf actions-runner-linux-x64-*.tar.gz
sudo ./bin/installdependencies.sh
./config.sh --url https://github.com/hectoraa0/kcell-monitoring --token TOKEN_ИЗ_GITHUB
./run.sh
```

Команду `config.sh` с актуальным токеном скопируй со страницы GitHub. Runner должен иметь доступ к Docker и оставаться запущенным во время деплоя. `GRAFANA_ADMIN_PASSWORD` для CI задаётся в **Settings → Secrets and variables → Actions**.

## Проверки

- На `/targets` оба задания имеют статус `UP`.
- В Grafana автоматически появляется `Nginx Overview` с доступностью nginx, запросами в секунду и активными соединениями.
- После `docker compose stop nginx` алерт `NginxDown` переходит в `Firing`. Для восстановления выполни `docker compose start nginx`.
- После `docker compose down` и повторного запуска Prometheus вернул ту же историческую точку `nginx_up`.

## Ограничения и следующие шаги

Стенд работает на одном ноутбуке. Уведомления во внешние каналы и автоматический откат здесь не настроены. Следующим шагом я бы добавил отдельный алерт на недоступность exporter и откат к предыдущему тегу образа при неуспешном smoke-тесте.

## Скриншоты

### Prometheus Targets

![Prometheus Targets](docs/screenshots/03-prometheus-targets.jpeg)

### Алерт NginxDown в состоянии Firing

![Алерт NginxDown в состоянии Firing](docs/screenshots/04-nginxdown-firing.jpeg)

### Дашборд Grafana

![Дашборд Grafana](docs/screenshots/05-grafana-dashboard.jpeg)

### Пайплайн nginx

![Пайплайн nginx](docs/screenshots/07-nginx-pipeline.jpeg)
