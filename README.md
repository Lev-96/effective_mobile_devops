# Effective Mobile — DevOps Test Assignment

Простое веб-приложение в Docker: Python backend + nginx reverse proxy.

## Как работает схема

Пользователь → http://localhost (порт 80)
↓
[nginx] — принимает запрос, проксирует внутрь Docker-сети
↓
[backend Python] — отвечает "Hello from Effective Mobile!%"
↓
[nginx] — возвращает ответ пользователю

Backend не виден снаружи — порт 8080 не пробрасывается на хост.
Снаружи открыт только порт 80 (nginx).

## Структура проекта

effective-mobile/
|-- backend/
|   ├── app.py        # Python HTTP-сервер
|   |-- Dockerfile    # Сборка образа backend
|-- nginx/
|   |-- nginx.conf    # Конфигурация reverse proxy
|-- docker-compose.yml
|-- .env              # Переменные окружения
|-- README.md

## Требования

- Docker >= 24.x
- Docker Compose >= 2.x

## Запуск

```browser
## Ссылка на репозиторий
https://github.com/Lev-96/effective_mobile_devops.git

```bash
# Клонировать репозиторий
git clone https://github.com/Lev-96/effective-mobile-devops.git

cd effective-mobile-devops

# Собрать и запустить
docker compose up --build -d
```

## Проверка

```bash
curl http://localhost
```

Ожидаемый ответ:

Hello from Effective Mobile!%

## Управление

```bash
# Логи
docker compose logs -f

# Остановить
docker compose down
```
