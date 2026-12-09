# MindLeak Infra

Локальный стенд MindLeak. Нужен запущенный Docker Desktop. Папки `MindLeak_Infra`, `MindLeak_Backend` и `MindLeak_Frontend` должны лежать рядом.

В `MindLeak_Infra` создай `.env` из шаблона с помощью GNU Make:

```powershell
make env
```

## Запуск

```powershell
docker compose up -d --build
```

Compose поднимет PostgreSQL, Redis и RustFS, применит миграции, создаст бакет и запустит приложение. MindLeak откроется на http://localhost:8080.

**На чистой базе запуск пока остановится на миграции `00002`:** отсутствует таблица `appeal_category`. [ML-015](https://trello.com/c/ZJLnCVeN)

## Статус, логи и остановка

```powershell
docker compose ps -a
docker compose logs --tail 100 migrate create-bucket backend
docker compose down
```

`down` сохраняет данные PostgreSQL и RustFS.
