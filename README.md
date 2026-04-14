# 🐳 Docker-контейнеризация сервиса отслеживания посылок

Dockerfile для консольного приложения на Golang с SQLite.

## 🔧 Что сделано

- Создан Dockerfile с многоступенчатой сборкой
- Настроен образ приложения
- Проверен запуск контейнера

## 🛠️ Стек

- Golang
- SQLite
- Docker

## 🚀 Сборка образа и запуск контейнера

```bash
docker build -t <your-docker-id>/parcel-service:v1 .
docker run --rm <your-docker-id>/parcel-service:v1
```


