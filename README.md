# Effective Mobile — DevOps Test Assignment

Простое веб-приложение в Docker: Python backend + nginx reverse proxy.

## Как работает схема

```
Пользователь → http://localhost (порт 80)
       ↓
   [ nginx ]  — принимает запрос, проксирует внутрь Docker-сети
       ↓
  [ backend ] — Python HTTP-сервер, отвечает "Hello from Effective Mobile!"
       ↓
   [ nginx ]  — возвращает ответ пользователю
```

- Backend не виден снаружи — порт 8080 не пробрасывается на хост.
- Снаружи открыт только порт 80 (nginx).
- Сервисы связаны через выделенную Docker-сеть `effective-mobile-network`.

## Структура проекта

```
effective_mobile_devops/
├── backend/
│   ├── .dockerignore   # Исключения при сборке образа
│   ├── app.py          # Python HTTP-сервер
│   └── Dockerfile      # Сборка образа backend
├── nginx/
│   └── nginx.conf      # Конфигурация reverse proxy
├── .env.example        # Шаблон переменных окружения
├── .gitignore          # Файлы, исключённые из Git
├── docker-compose.yml  # Оркестрация сервисов
└── README.md           # Документация
```

## Используемые технологии

- **Python 3.12** (slim) — HTTP-сервер (модуль `http.server`)
- **Nginx 1.27** (Alpine) — reverse proxy
- **Docker** и **Docker Compose** — контейнеризация и оркестрация

## Требования

- Docker >= 24.x
- Docker Compose >= 2.x

## Запуск

```bash
# Клонировать репозиторий
git clone https://github.com/Lev-96/effective_mobile_devops.git
cd effective_mobile_devops

# Создать файл переменных окружения из шаблона
cp .env.example .env

# Собрать и запустить
docker compose up --build -d
```

## Проверка

```bash
curl http://localhost
```

Ожидаемый ответ:

```
Hello from Effective Mobile!
```

## Управление

```bash
# Логи
docker compose logs -f

# Остановить
docker compose down

# Пересобрать
docker compose up --build -d
```

## Безопасность

- Backend запускается от непривилегированного пользователя (`appuser`)
- Nginx скрывает версию сервера (`server_tokens off`)
- `.env` файл исключён из Git через `.gitignore`
- Конфигурация nginx смонтирована в режиме read-only (`:ro`)
- Backend порт не публикуется на хост — доступен только внутри Docker-сети
- Nginx передаёт заголовки `Host`, `X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto`
- Healthcheck настроен для обоих сервисов (backend и nginx)
