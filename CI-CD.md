# Автоматическое тестирование и публикация

Workflow `.github/workflows/publish.yml` содержит две задачи:

1. `test` запускает `go vet`, тесты Go, сборку и проверку контейнера.
2. `deploy` зависит от успешного `test` и запускается только при push тега `v*`.
   Задача публикует образ в Docker Hub, скачивает его без авторизации по digest
   и проверяет выполнение программы с SQLite.

Изменения в ветках и Pull Request запускают проверки без публикации.
Перед сборкой восстанавливается исходная `tracker.db`, поскольку тесты изменяют её.

## Настройка Docker Hub

В аккаунте Docker Hub `distales` создайте публичный репозиторий `parcel-tracker`.
Добавьте персональный токен Docker Hub с правами Read и Write в GitHub Actions
Secrets репозитория `Distales/go-final-docker` под именем `DOCKER_ACCESS_TOKEN`.
Значение токена не должно попадать в исходный код или журнал действий.
Логин `distales` не является секретом и указан в workflow явно.

## Выпуск версии

Создайте тег на коммите, содержащем workflow, и отправьте его:

```sh
git tag v1.0.0
git push origin v1.0.0
```

На вкладке Actions должны успешно завершиться обе задачи.
Результат публикации — `distales/parcel-tracker:v1.0.0`:

```sh
docker pull distales/parcel-tracker:v1.0.0
docker run --rm distales/parcel-tracker:v1.0.0
```

Это консольное приложение. После регистрации посылок, изменения статуса и
вывода трёх списков оно завершается. Порты и Docker Compose не нужны.
